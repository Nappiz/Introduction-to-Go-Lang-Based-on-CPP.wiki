# 17. Arsitektur Layer, Middleware, dan Context

File 16 menulis semua kode dalam satu file `main.go`. Itu wajar untuk contoh kecil, tapi begitu proyek tumbuh (tambah fitur, tambah tabel database, tambah aturan bisnis), satu file besar jadi sulit dirawat — sulit dites, sulit dibaca, sulit diubah tanpa merusak bagian lain. File ini membahas cara Go (secara konvensi komunitas, bukan aturan compiler) menata kode backend supaya tetap terurus saat tumbuh.

## 17.1 Kenapa perlu "layer"

Bayangkan `main.go` di file 16 terus ditambah: validasi lebih kompleks, logging, autentikasi, lalu nanti akses database sungguhan (file 18). Kalau semua logika itu ditulis langsung di dalam handler HTTP, beberapa masalah muncul:

1. **Sulit dites tanpa HTTP.** Untuk menguji logika "title tidak boleh kosong", kamu terpaksa harus benar-benar mengirim HTTP request palsu, padahal itu logika murni yang seharusnya bisa dites sebagai function biasa.
2. **Sulit ganti storage.** Kalau nanti pindah dari in-memory ke database, dan logika DB tercampur dengan logika HTTP, kamu harus mengubah banyak tempat sekaligus.
3. **Satu function melakukan terlalu banyak hal** — parsing HTTP, validasi, aturan bisnis, dan akses data semua dalam satu fungsi. Susah dibaca, susah direview.

Solusinya: pisahkan tanggung jawab jadi **layer**. Ini bukan konsep khusus Go — kamu mungkin sudah kenal sebagai "N-tier architecture" atau "clean architecture" dari bahasa lain. Modul ini pakai versi paling umum dipakai proyek Go: **Handler → Service → Repository**.

```
Request HTTP
     |
     v
  Handler        <- terjemahkan HTTP <-> data Go. TIDAK ada logika bisnis.
     |
     v
  Service        <- logika bisnis murni. TIDAK tahu soal HTTP maupun SQL.
     |
     v
 Repository      <- akses data mentah (map, SQL, file, dll). TIDAK ada logika bisnis.
     |
     v
Storage (memori/DB)
```

Aturan intinya: **setiap layer hanya boleh bicara ke layer tepat di bawahnya**. Handler tidak boleh memanggil Repository langsung, harus lewat Service. Ini mencegah "jalan pintas" yang lama-lama membuat semua bagian saling terkait acak (istilahnya *spaghetti code*).

## 17.2 Repository: kontrak lewat interface

Ingat interface dari file 08.5 — satisfaction implisit, tidak perlu keyword `implements`. Ini dipakai penuh di sini:

```go
package task

import "context"

// Repository adalah kontrak akses data untuk Task.
// Layer di atasnya (Service) hanya bergantung pada interface ini,
// tidak tahu (dan tidak peduli) apakah datanya disimpan di memori,
// Postgres, atau storage lain.
type Repository interface {
	Create(ctx context.Context, t Task) (Task, error)
	List(ctx context.Context) ([]Task, error)
	Get(ctx context.Context, id int64) (Task, error)
	Update(ctx context.Context, t Task) (Task, error)
	Delete(ctx context.Context, id int64) error
}
```

Kenapa didefinisikan sebagai `interface`, bukan langsung struct konkret? Karena Service (layer di atasnya) akan bergantung pada **interface** ini, bukan implementasi konkretnya. Ini prinsip **dependency inversion** — layer atas mendefinisikan *apa yang dia butuhkan* (lewat interface), layer bawah menyediakan implementasinya. Konsekuensi praktisnya besar: file 18 nanti akan **menambahkan** implementasi Repository berbasis database sungguhan, dan **tidak satupun baris kode di Service atau Handler perlu diubah** — cukup ganti implementasi mana yang di-"suntik" saat startup (dibahas 17.4).

Implementasi in-memory (masih dipakai sampai file 18):

```go
type memoryRepository struct {
	mu     sync.Mutex
	tasks  map[int64]Task
	nextID int64
}

func NewMemoryRepository() Repository {
	return &memoryRepository{
		tasks:  make(map[int64]Task),
		nextID: 1,
	}
}

func (r *memoryRepository) Create(ctx context.Context, t Task) (Task, error) {
	r.mu.Lock()
	defer r.mu.Unlock()

	t.ID = r.nextID
	r.tasks[t.ID] = t
	r.nextID++
	return t, nil
}

func (r *memoryRepository) List(ctx context.Context) ([]Task, error) {
	r.mu.Lock()
	defer r.mu.Unlock()

	result := make([]Task, 0, len(r.tasks))
	for _, t := range r.tasks {
		result = append(result, t)
	}
	return result, nil
}

func (r *memoryRepository) Get(ctx context.Context, id int64) (Task, error) {
	r.mu.Lock()
	defer r.mu.Unlock()

	t, ok := r.tasks[id]
	if !ok {
		return Task{}, ErrNotFound
	}
	return t, nil
}

func (r *memoryRepository) Update(ctx context.Context, t Task) (Task, error) {
	r.mu.Lock()
	defer r.mu.Unlock()

	if _, ok := r.tasks[t.ID]; !ok {
		return Task{}, ErrNotFound
	}
	r.tasks[t.ID] = t
	return t, nil
}

func (r *memoryRepository) Delete(ctx context.Context, id int64) error {
	r.mu.Lock()
	defer r.mu.Unlock()

	if _, ok := r.tasks[id]; !ok {
		return ErrNotFound
	}
	delete(r.tasks, id)
	return nil
}
```

`NewMemoryRepository()` sengaja mengembalikan tipe **interface** `Repository`, bukan `*memoryRepository`. Ini memastikan kode pemanggil (di `main.go`) tidak bisa "mengintip" detail implementasi — dia hanya tahu dia punya sesuatu yang mengimplementasikan `Repository`, titik.

Setiap method menerima `ctx context.Context` sebagai parameter pertama meski implementasi in-memory ini belum memakainya — ini konvensi standar Go untuk semua operasi yang **potensial** butuh dibatalkan/timeout (dibahas 17.5). Repository berbasis database di file 18 akan benar-benar memakai `ctx` ini untuk meneruskan timeout ke query SQL.

## 17.3 Service: logika bisnis murni

```go
package task

import (
	"context"
	"fmt"
	"log/slog"
	"time"
)

type Service struct {
	repo   Repository
	logger *slog.Logger
}

func NewService(repo Repository, logger *slog.Logger) *Service {
	return &Service{repo: repo, logger: logger}
}

func (s *Service) CreateTask(ctx context.Context, title string) (Task, error) {
	if title == "" {
		return Task{}, ErrEmptyTitle
	}

	t := Task{
		Title:     title,
		Done:      false,
		CreatedAt: time.Now(),
	}

	created, err := s.repo.Create(ctx, t)
	if err != nil {
		return Task{}, fmt.Errorf("service: create task: %w", err)
	}

	s.logger.InfoContext(ctx, "task dibuat", "task_id", created.ID)
	return created, nil
}
```

(method `ListTasks`, `GetTask`, `UpdateTask`, `DeleteTask` mengikuti pola yang sama — validasi/aturan bisnis, panggil repository, wrap error, log — lihat kode lengkap di 17.6)

Poin penting:
- `Service` bergantung pada `Repository` (**interface**, dari 17.2), bukan `*memoryRepository` langsung. Constructor `NewService(repo Repository, ...)` menerima **apapun** yang memenuhi interface itu.
- `fmt.Errorf("service: create task: %w", err)` — **error wrapping** (verb `%w`, beda dari `%v`). Ini membungkus error asli dengan konteks tambahan ("terjadi di mana"), tapi tetap membiarkan pemanggil mengecek error aslinya lewat `errors.Is`/`errors.As` (dipakai di 17.4). Dibahas lebih detail di file 22.
- `s.logger.InfoContext(ctx, ...)` — varian `log/slog` yang menerima `context.Context`. Manfaatnya baru kelihatan kalau context sudah membawa data seperti request ID (17.5) — logger bisa (dengan setup lanjutan) otomatis menyisipkan data itu ke log tanpa Service perlu tahu soal HTTP sama sekali.

Perhatikan: **tidak ada** satupun import `net/http` di file ini. Itu sengaja — Service adalah logika bisnis murni, seharusnya bisa dipanggil dari HTTP handler, dari command-line tool, dari test, atau dari worker background (file 21) tanpa modifikasi.

## 17.4 Handler: penerjemah HTTP

```go
package task

import (
	"encoding/json"
	"errors"
	"log/slog"
	"net/http"
	"strconv"
)

type Handler struct {
	svc    *Service
	logger *slog.Logger
}

func NewHandler(svc *Service, logger *slog.Logger) *Handler {
	return &Handler{svc: svc, logger: logger}
}

func (h *Handler) Register(mux *http.ServeMux) {
	mux.HandleFunc("GET /tasks", h.list)
	mux.HandleFunc("POST /tasks", h.create)
	mux.HandleFunc("GET /tasks/{id}", h.get)
	mux.HandleFunc("PUT /tasks/{id}", h.update)
	mux.HandleFunc("DELETE /tasks/{id}", h.delete)
}
```

`Register(mux *http.ServeMux)` adalah pola supaya `main.go` tidak perlu tahu detail path apa saja yang didaftarkan — cukup panggil `handler.Register(mux)`. Kalau nanti ada `UserHandler`, `AuthHandler`, dll, `main.go` cukup panggil `Register` masing-masing, tetap rapi.

Bagian paling penting: **pemetaan error ke status HTTP** dilakukan terpusat lewat `errors.Is`:

```go
func mapError(w http.ResponseWriter, err error) {
	switch {
	case errors.Is(err, ErrNotFound):
		writeError(w, http.StatusNotFound, "task tidak ditemukan")
	case errors.Is(err, ErrEmptyTitle):
		writeError(w, http.StatusBadRequest, "title tidak boleh kosong")
	default:
		writeError(w, http.StatusInternalServerError, "terjadi kesalahan internal")
	}
}
```

`errors.Is(err, ErrNotFound)` mengembalikan `true` **walau** `err` sebenarnya adalah hasil `fmt.Errorf("service: get task %d: %w", id, ErrNotFound)` — inilah gunanya verb `%w` di 17.3. Error yang di-wrap berkali-kali lewat beberapa layer tetap bisa "dikenali" identitas aslinya di titik paling atas. Ini jauh lebih robust dibanding, misalnya, membandingkan `err.Error() == "not found"` (perbandingan string, rapuh dan mudah salah kalau pesan error berubah sedikit).

`create` menunjukkan pola lengkap satu handler:

```go
type createTaskRequest struct {
	Title string `json:"title"`
}

func (h *Handler) create(w http.ResponseWriter, r *http.Request) {
	var req createTaskRequest
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
		writeError(w, http.StatusBadRequest, "body JSON tidak valid")
		return
	}

	created, err := h.svc.CreateTask(r.Context(), req.Title)
	if err != nil {
		mapError(w, err)
		return
	}
	writeJSON(w, http.StatusCreated, created)
}
```

Perhatikan `h.svc.CreateTask(r.Context(), req.Title)` — validasi "title tidak boleh kosong" **tidak** dicek di handler ini (beda dari versi file 16). Itu sekarang tanggung jawab Service (`ErrEmptyTitle` di 17.3), dan handler cukup memetakan error itu lewat `mapError`. Handler hanya mengecek hal yang **murni format HTTP/JSON** (body valid atau tidak) — bukan aturan bisnis.

## 17.5 `context.Context` — apa itu dan kenapa penting

Kamu sudah lihat `context.Context` dilewatkan sebagai parameter pertama di hampir semua fungsi sejak 17.2. Ini bukan kebiasaan sembarangan — ini konvensi standar library Go sendiri (banyak fungsi `net/http`, `database/sql` menerima `context.Context` sebagai parameter pertama).

**Apa itu context, secara konsep:** sebuah objek yang **mengalir bersama satu request** dari awal sampai akhir, membawa dua hal utama:
1. **Sinyal pembatalan/timeout** — cara memberi tahu semua pekerjaan yang sedang jalan "berhenti, tidak dibutuhkan lagi" (misalnya karena client sudah putus koneksi, atau sudah lewat batas waktu).
2. **Nilai request-scoped** (opsional) — data yang relevan untuk satu request spesifik, misalnya request ID (lihat middleware 17.7).

### Kenapa ini penting di backend (dan tidak relevan di CP)

Di CP, program berjalan sampai selesai, titik. Tidak ada konsep "batalkan di tengah jalan karena user sudah tidak sabar menunggu". Di backend, ini **sering** terjadi:
- Client menutup koneksi/menyerah menunggu sebelum server selesai memproses (misalnya user menutup tab browser).
- Server ingin membatasi berapa lama satu request boleh menunggu database sebelum dianggap gagal (timeout), supaya satu request lambat tidak menahan resource selamanya.
- Saat *graceful shutdown* (file 21): server ingin memberi tahu semua request yang sedang berjalan "server akan mati, selesaikan secepatnya atau batalkan".

Tanpa context, tidak ada cara standar untuk memberi tahu operasi yang sedang jalan (misalnya query database yang lambat) bahwa hasilnya sudah tidak dibutuhkan lagi.

### Context di `*http.Request`

`net/http` **otomatis** menyediakan context per request lewat `r.Context()`. Context ini otomatis **dibatalkan** kalau koneksi client putus di tengah jalan — kamu tidak perlu setup manual apapun untuk ini, cukup **teruskan** `r.Context()` ke semua pemanggilan Service/Repository (seperti yang sudah dilakukan `h.svc.CreateTask(r.Context(), ...)` di 17.4).

### Membuat context dengan timeout/cancel manual

Untuk kasus di luar HTTP (misalnya kamu ingin membatasi operasi background maksimal 500ms), pakai `context.WithTimeout`:

```go
func slowOperation(ctx context.Context) error {
	select {
	case <-time.After(200 * time.Millisecond):
		fmt.Println("operasi selesai normal")
		return nil
	case <-ctx.Done():
		fmt.Println("operasi dibatalkan:", ctx.Err())
		return ctx.Err()
	}
}

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 50*time.Millisecond)
	defer cancel()
	err := slowOperation(ctx)
	// ...
}
```

`select` di sini "menunggu apa yang terjadi lebih dulu" antara dua channel — pola ini dibahas detail di file 19, tapi intinya sudah kelihatan: operasi butuh 200ms, tapi timeout cuma 50ms, jadi `ctx.Done()` akan menyala lebih dulu. **Sudah diverifikasi jalan** dengan tiga skenario:

```
--- kasus 1: timeout lebih pendek dari operasi (50ms timeout, operasi 200ms) ---
operasi dibatalkan: context deadline exceeded
error: context deadline exceeded | errors.Is DeadlineExceeded: true

--- kasus 2: timeout lebih panjang dari operasi (500ms timeout, operasi 200ms) ---
operasi selesai normal
error: <nil>

--- kasus 3: manual cancel (dibatalkan setelah 30ms dari goroutine lain) ---
operasi dibatalkan: context canceled
error: context canceled | errors.Is Canceled: true
```

Poin dari hasil ini: `ctx.Err()` mengembalikan `context.DeadlineExceeded` kalau context berakhir karena **timeout**, dan `context.Canceled` kalau berakhir karena `cancel()` dipanggil **manual**. Keduanya bisa dibedakan dengan `errors.Is`, berguna untuk logging/handling yang berbeda (misalnya timeout mungkin layak di-retry, cancel manual biasanya tidak).

**Selalu** panggil `cancel()` (biasanya lewat `defer cancel()`) setelah membuat context dengan `WithTimeout`/`WithCancel`, **bahkan kalau operasinya sudah selesai normal sebelum timeout**. Tanpa ini, resource internal yang terkait context itu (misalnya timer di belakang `WithTimeout`) tidak dilepas sampai timeout benar-benar tercapai — kebocoran kecil yang terakumulasi kalau terjadi berulang-ulang di server yang hidup lama.

### Aturan `context.Context` yang wajib diikuti

1. **Selalu parameter pertama**, konvensi namanya `ctx`. Jangan taruh di tengah atau simpan sebagai field struct (kecuali kasus sangat khusus).
2. **Jangan taruh value sembarangan** di context (`context.WithValue`) — hanya untuk data request-scoped seperti request ID, bukan untuk "malas mengoper parameter". Kalau suatu data dibutuhkan fungsi, taruh sebagai parameter biasa.
3. **Teruskan, jangan buat context baru dari `context.Background()`** di tengah alur request kalau tersedia context yang sudah mengalir dari HTTP handler — supaya sinyal cancel/timeout dari atas tetap "menular" ke bawah.
4. Context **tidak punya method untuk membatalkan dari dalam** — pembatalan hanya bisa dari fungsi `cancel` yang dikembalikan `WithCancel`/`WithTimeout`, yang biasanya dipegang oleh pemanggil (bersifat satu arah, dari luar ke dalam).

## 17.6 Menyusun ulang jadi package `internal/task`

Gabungkan Task, Repository, Service, dan Handler jadi satu package `task` (bukan `main`), diletakkan di `internal/task/` (ingat aturan `internal/` dari file 15.6). Isi filenya:

**`internal/task/task.go`** — tipe data dan error dasar:

```go
package task

import (
	"errors"
	"time"
)

type Task struct {
	ID        int64     `json:"id"`
	Title     string    `json:"title"`
	Done      bool      `json:"done"`
	CreatedAt time.Time `json:"created_at"`
}

var ErrNotFound = errors.New("task: not found")
var ErrEmptyTitle = errors.New("task: title tidak boleh kosong")
```

**`internal/task/repository.go`** — interface + implementasi in-memory (kode lengkap di 17.2).

**`internal/task/service.go`** — logika bisnis (kode lengkap di 17.3, plus method `ListTasks`/`GetTask`/`UpdateTask`/`DeleteTask` dengan pola serupa):

```go
func (s *Service) ListTasks(ctx context.Context) ([]Task, error) {
	tasks, err := s.repo.List(ctx)
	if err != nil {
		return nil, fmt.Errorf("service: list tasks: %w", err)
	}
	return tasks, nil
}

func (s *Service) GetTask(ctx context.Context, id int64) (Task, error) {
	t, err := s.repo.Get(ctx, id)
	if err != nil {
		return Task{}, fmt.Errorf("service: get task %d: %w", id, err)
	}
	return t, nil
}

func (s *Service) UpdateTask(ctx context.Context, id int64, title string, done bool) (Task, error) {
	if title == "" {
		return Task{}, ErrEmptyTitle
	}

	existing, err := s.repo.Get(ctx, id)
	if err != nil {
		return Task{}, fmt.Errorf("service: update task %d: %w", id, err)
	}

	existing.Title = title
	existing.Done = done

	updated, err := s.repo.Update(ctx, existing)
	if err != nil {
		return Task{}, fmt.Errorf("service: update task %d: %w", id, err)
	}

	s.logger.InfoContext(ctx, "task diupdate", "task_id", updated.ID)
	return updated, nil
}

func (s *Service) DeleteTask(ctx context.Context, id int64) error {
	if err := s.repo.Delete(ctx, id); err != nil {
		return fmt.Errorf("service: delete task %d: %w", id, err)
	}
	s.logger.InfoContext(ctx, "task dihapus", "task_id", id)
	return nil
}
```

**`internal/task/handler.go`** — penerjemah HTTP (kode lengkap di 17.4, plus `get`/`update`/`delete` dengan pola serupa mengikuti `create`).

## 17.7 Middleware

Middleware adalah kode yang "membungkus" handler untuk menjalankan logika **sebelum dan/atau sesudah** handler asli — tanpa handler asli perlu tahu apapun soal itu. Dipakai untuk hal yang dibutuhkan **semua** (atau banyak) route: logging, autentikasi (file 23), recovery dari panic, dll.

Bentuk dasar middleware di Go (tanpa framework, murni `net/http`):

```go
func SomeMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		// ... kerjakan sesuatu SEBELUM next dipanggil ...
		next.ServeHTTP(w, r)
		// ... kerjakan sesuatu SESUDAH next selesai ...
	})
}
```

Ini polanya "fungsi yang menerima handler, mengembalikan handler baru" — mirip *decorator pattern* kalau kamu familiar istilah itu dari OOP.

### Request ID middleware

```go
package middleware

import (
	"context"
	"net/http"

	"github.com/google/uuid"
)

// ctxKey adalah tipe privat khusus untuk key context milik package ini.
// Ini pola WAJIB untuk context key -- memakai string polos sebagai key
// berisiko collision dengan key dari package lain yang juga menaruh value
// bertipe string dengan nama sama. Tipe privat membuat key ini mustahil
// ditiru dari luar package.
type ctxKey int

const requestIDKey ctxKey = iota

func WithRequestID(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		reqID := uuid.NewString()
		w.Header().Set("X-Request-ID", reqID)

		ctx := context.WithValue(r.Context(), requestIDKey, reqID)
		next.ServeHTTP(w, r.WithContext(ctx))
	})
}

func RequestIDFromContext(ctx context.Context) string {
	id, ok := ctx.Value(requestIDKey).(string)
	if !ok {
		return ""
	}
	return id
}
```

(`uuid.NewString()` dari package `github.com/google/uuid` — dependency eksternal kecil dan sangat umum dipakai untuk generate ID acak; tambahkan dengan `go get github.com/google/uuid`)

Ini contoh nyata dari aturan #2 di 17.5 — request ID **layak** ditaruh di context karena memang data request-scoped, bukan parameter bisnis biasa. `r.WithContext(ctx)` membuat **copy baru** dari request dengan context yang sudah disisipi nilai baru (request asli `r` tidak diubah — konsisten dengan filosofi immutability yang sering muncul di stdlib Go).

### Logging middleware

```go
func Logging(logger *slog.Logger) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			start := time.Now()
			sw := &statusRecorder{ResponseWriter: w, status: http.StatusOK}

			next.ServeHTTP(sw, r)

			logger.InfoContext(r.Context(), "request selesai",
				"method", r.Method,
				"path", r.URL.Path,
				"status", sw.status,
				"duration_ms", time.Since(start).Milliseconds(),
				"request_id", RequestIDFromContext(r.Context()),
			)
		})
	}
}

type statusRecorder struct {
	http.ResponseWriter
	status int
}

func (r *statusRecorder) WriteHeader(status int) {
	r.status = status
	r.ResponseWriter.WriteHeader(status)
}
```

`Logging` sedikit berbeda bentuk — dia `func(*slog.Logger) func(http.Handler) http.Handler`, artinya butuh dipanggil dulu dengan logger (`Logging(logger)`) untuk menghasilkan middleware sesungguhnya. Pola ini dipakai kalau middleware butuh **konfigurasi/dependency** (di sini, `logger`) yang tidak tersedia di signature middleware standar.

`statusRecorder` adalah trik penting: `http.ResponseWriter` **tidak punya** cara bawaan untuk "membaca balik" status code yang sudah di-set. Solusinya, bungkus (*embed*, ingat struct embedding file 08) `http.ResponseWriter` asli di dalam struct baru yang **mencatat** status code setiap kali `WriteHeader` dipanggil, sambil tetap meneruskan panggilan aslinya. Ini pola dekorator: `statusRecorder` "adalah" `http.ResponseWriter` (lewat embedding, otomatis mewarisi semua method-nya) tapi menambah kemampuan mencatat.

Sudah diverifikasi jalan, contoh output log sungguhan (format `log/slog` default, dibahas lebih lanjut di file 22):

```
time=2026-09-07T12:53:21.072+07:00 level=INFO msg="task dibuat" task_id=1
time=2026-09-07T12:53:21.073+07:00 level=INFO msg="request selesai" method=POST path=/tasks status=201 duration_ms=0 request_id=4980bb67-e0dc-4492-8e81-4138b05a3da4
```

### Recovery middleware — jangan biarkan satu panic menjatuhkan server

```go
func Recover(logger *slog.Logger) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			defer func() {
				if rec := recover(); rec != nil {
					logger.ErrorContext(r.Context(), "panic tertangkap", "panic", rec)
					w.Header().Set("Content-Type", "application/json")
					w.WriteHeader(http.StatusInternalServerError)
					_, _ = w.Write([]byte(`{"error":"terjadi kesalahan internal"}`))
				}
			}()
			next.ServeHTTP(w, r)
		})
	}
}
```

Ingat `panic`/`recover` dari file 04.7 — di CP, panic biasanya berarti "program tamat, itu bug, harus diperbaiki lalu resubmit". Di backend, **satu** bug yang menyebabkan panic (misalnya nil pointer dereference yang lolos dari satu handler tertentu) **tidak boleh** menjatuhkan seluruh server dan memutus **semua** request lain yang sedang berjalan bersamaan. `Recover` menangkap panic **per request**, mengembalikan HTTP 500 ke client yang kena, dan membiarkan request lain tetap berjalan normal.

Sudah diverifikasi dengan sengaja memicu nil pointer dereference di sebuah handler uji: response yang diterima client tetap rapi (`500`, body `{"error":"terjadi kesalahan internal"}`), log mencatat `level=ERROR msg="panic tertangkap" panic="runtime error: invalid memory address or nil pointer dereference"`, dan **server tetap hidup** — request berikutnya ke endpoint lain (`GET /tasks`) tetap dilayani normal dengan status 200.

**Catatan penting:** `Recover` **tidak** menggantikan disiplin `if err != nil` yang sudah kamu pelajari sejak file 04. Ini jaring pengaman untuk bug yang **tidak terduga** (defensive last resort), bukan cara "normal" menangani kegagalan yang memang bisa diprediksi (itu tetap harus lewat `error` biasa seperti `ErrNotFound`/`ErrEmptyTitle`).

### Menggabungkan middleware (chaining)

```go
func Chain(h http.Handler, mws ...func(http.Handler) http.Handler) http.Handler {
	for i := len(mws) - 1; i >= 0; i-- {
		h = mws[i](h)
	}
	return h
}
```

Dipakai:

```go
wrapped := middleware.Chain(mux,
	middleware.WithRequestID,
	middleware.Logging(logger),
	middleware.Recover(logger),
)
```

Loop mundur (`i := len(mws)-1; i >= 0; i--`) ini bikin urutan eksekusi **sesuai urutan penulisan argumen**: `WithRequestID` jalan paling luar (paling pertama saat request masuk), lalu `Logging`, lalu `Recover` paling dalam (paling dekat ke handler asli). Kalau dibalik urutan pembungkusannya, `Recover` yang paling dalam justru bisa menangkap panic paling awal — sengaja diletakkan begitu supaya panic dari middleware lain (bukan cuma dari handler) pun ikut tertangani. Untuk kasus umum, urutan yang aman: request ID paling luar, logging di tengah, recover paling dekat handler.

## 17.8 `main.go` — merangkai semuanya (wiring)

```go
package main

import (
	"log/slog"
	"net/http"
	"os"

	"taskapi/internal/middleware"
	"taskapi/internal/task"
)

func main() {
	logger := slog.New(slog.NewTextHandler(os.Stdout, nil))

	repo := task.NewMemoryRepository()
	svc := task.NewService(repo, logger)
	handler := task.NewHandler(svc, logger)

	mux := http.NewServeMux()
	handler.Register(mux)

	wrapped := middleware.Chain(mux,
		middleware.WithRequestID,
		middleware.Logging(logger),
		middleware.Recover(logger),
	)

	logger.Info("listening", "addr", ":8080")
	if err := http.ListenAndServe(":8080", wrapped); err != nil {
		logger.Error("server berhenti", "error", err)
		os.Exit(1)
	}
}
```

Ini yang disebut **dependency injection** ala Go: tidak ada container/framework DI otomatis (seperti Spring di Java) — cukup **buat instance secara eksplisit, urut dari layer paling bawah ke atas**, lalu lewatkan sebagai argumen constructor (`NewService(repo, logger)`, `NewHandler(svc, logger)`). Terlihat sangat manual dibanding framework DI di bahasa lain, tapi ini justru disengaja: alur dependency selalu bisa dibaca linear dari atas ke bawah di satu tempat (`main.go`), tidak ada "keajaiban" tersembunyi yang butuh reflection atau anotasi untuk dipahami.

Perhatikan juga `main.go` sekarang **sangat pendek** — cuma wiring, tidak ada logika bisnis maupun detail HTTP. Ini disengaja (sudah disebut di file 15.6): `cmd/api/main.go` seharusnya selalu tetap minim.

## 17.9 Struktur folder akhir

```
taskapi/
├── go.mod
├── cmd/
│   └── api/
│       └── main.go
└── internal/
    ├── task/
    │   ├── task.go
    │   ├── repository.go
    │   ├── service.go
    │   └── handler.go
    └── middleware/
        └── middleware.go
```

Jalankan dengan `go run ./cmd/api`, sama seperti disebut di file 15.6.

## 17.10 Perbandingan mental model untuk yang familiar C++ competitive programming

| Konsep | Analoginya |
|---|---|
| Interface `Repository` | Mirip *abstract base class* di C++ (`virtual` method tanpa implementasi) — tapi satisfaction implisit, tanpa `: public Repository` |
| Dependency injection manual | Mirip menyusun objek dari "bawah ke atas" secara eksplisit di `main()` — tidak ada yang baru secara konsep, cuma nama pola |
| Middleware chaining | Mirip menyusun beberapa *wrapper function* — kalau pernah lihat decorator pattern di OOP, ini persis itu |
| `context.Context` | Tidak ada analogi langsung di CP — paling dekat adalah "flag global `should_stop`" yang di-cek di banyak tempat, tapi jauh lebih terstruktur |

## 17.11 Ringkasan

- Pisahkan kode jadi **Handler** (HTTP <-> data), **Service** (logika bisnis), **Repository** (akses data) — masing-masing hanya bicara ke layer tepat di bawahnya.
- Repository didefinisikan sebagai **interface** supaya implementasinya bisa diganti (in-memory sekarang, database nanti di file 18) tanpa mengubah Service/Handler.
- Error di-**wrap** dengan `fmt.Errorf("...: %w", err)` di sepanjang layer, lalu dipetakan ke HTTP status di **satu tempat** (`mapError` di Handler) memakai `errors.Is`.
- `context.Context` mengalir dari HTTP request ke semua pemanggilan di bawahnya, membawa sinyal cancel/timeout dan (opsional) data request-scoped seperti request ID. Selalu parameter pertama, selalu diteruskan, jangan disimpan sebagai field struct.
- Middleware membungkus handler untuk logika lintas-route (logging, request ID, recovery dari panic) tanpa mengotori kode handler asli.
- Wiring (menyusun dependency) dilakukan eksplisit di `main.go`, urut dari bawah (Repository) ke atas (Handler) — tidak ada framework DI, dan ini disengaja demi keterbacaan.

File berikutnya mengganti `memoryRepository` dengan implementasi berbasis database sungguhan — inilah saat `context.Context` yang sudah disiapkan di file ini benar-benar dipakai untuk meneruskan timeout ke query SQL. Lanjut ke [[18-database-dan-persistence]].
