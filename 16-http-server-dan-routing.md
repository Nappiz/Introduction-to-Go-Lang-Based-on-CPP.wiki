# 16. HTTP Server dan Routing

File ini titik mulai proyek **Task Manager API** yang akan dibangun sepanjang modul backend (lihat 15.5). Fokus file ini: bagaimana Go menerima request HTTP, bagaimana routing bekerja, dan bagaimana request/response JSON ditangani — semuanya pakai `net/http` dari standard library, tanpa framework eksternal.

## 16.1 Model mental: apa itu HTTP server

Kalau di CP program kamu membaca dari `os.Stdin` dan menulis ke `os.Stdout` sekali lalu selesai, HTTP server itu program yang:

1. **Menyala terus** dan mendengarkan (listen) di suatu port (misalnya `:8080`).
2. Untuk **setiap** koneksi masuk, membaca sebuah **request** (method, path, header, body).
3. Menjalankan logika yang sesuai, lalu menulis sebuah **response** (status code, header, body) balik ke client.
4. Kembali menunggu request berikutnya — **tanpa exit**.

Poin krusial: request-request itu **bisa datang bersamaan** dari banyak client berbeda. Ini beda total dari CP yang cuma memproses satu input berurutan. `net/http` di Go sudah menangani ini secara otomatis di level dasar — setiap request masuk dijalankan di **goroutine tersendiri** (goroutine dibahas detail mulai file 19). Untuk sekarang, cukup tahu: kode handler yang kamu tulis di file ini **harus aman dipanggil secara bersamaan**, itu sebabnya nanti kamu akan lihat `sync.Mutex` dipakai di `TaskStore` walau belum dijelaskan detail (penjelasan lengkap ada di file 20).

## 16.2 Server paling minimal

```go
package main

import (
	"fmt"
	"log"
	"net/http"
)

func main() {
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintln(w, "Hello, Backend!")
	})

	log.Println("listening on :8080")
	if err := http.ListenAndServe(":8080", nil); err != nil {
		log.Fatal(err)
	}
}
```

Bagian-bagiannya:
- `http.HandleFunc(pattern, handler)` — mendaftarkan fungsi `handler` untuk dipanggil setiap ada request yang cocok dengan `pattern`. Ini mendaftar ke **`DefaultServeMux`** (router bawaan global di package `net/http`).
- `handler` selalu bertipe `func(w http.ResponseWriter, r *http.Request)`:
  - `r *http.Request` — representasi request masuk (method, URL, header, body, dll).
  - `w http.ResponseWriter` — tempat kamu **menulis** response. Berbeda dari `r`, ini bukan struct data yang kamu baca, tapi interface yang kamu tulis ke dalamnya (mirip `io.Writer` — kalau familiar dari file 07/09, `fmt.Fprintln(w, ...)` bekerja persis sama seperti `fmt.Fprintln(writer, ...)` yang kamu pakai untuk `bufio.Writer`).
- `http.ListenAndServe(addr, handler)` — memulai server, blocking (tidak return) selama server hidup normal. Kalau `handler` argumen kedua adalah `nil`, artinya pakai `DefaultServeMux`.
- Fungsi ini **hanya return kalau ada error** (misalnya port sudah dipakai proses lain) — makanya langsung dibungkus `log.Fatal`.

**Catatan penting kalau kamu coba jalankan sendiri:** jalankan dengan `go run .`, lalu buka browser atau `curl http://localhost:8080/`. Program ini akan terus jalan (blocking) sampai kamu hentikan manual (Ctrl+C di terminal) — ini **berbeda** dari kebiasaan CP di mana program selalu berhenti sendiri setelah selesai memproses input.

## 16.3 Kenapa `http.HandleFunc` global sebaiknya dihindari untuk proyek nyata

Contoh 16.2 memakai `http.HandleFunc` yang otomatis daftar ke `DefaultServeMux`, sebuah **variabel global**. Ini praktis untuk contoh kecil, tapi punya masalah untuk proyek nyata:
- Semua bagian program (termasuk package lain yang kamu import) bisa mendaftar handler ke mux yang sama, membuatnya mudah tercampur/collision tanpa sengaja.
- Sulit dites secara terisolasi (dibahas lagi di file 24).

Solusi: buat `ServeMux` sendiri secara eksplisit.

```go
mux := http.NewServeMux()
mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
	fmt.Fprintln(w, "Hello, Backend!")
})

log.Println("listening on :8080")
if err := http.ListenAndServe(":8080", mux); err != nil {
	log.Fatal(err)
}
```

Mulai sekarang, modul ini **selalu** memakai `http.NewServeMux()` eksplisit, tidak pernah `DefaultServeMux`.

## 16.4 Routing: method dan path pattern (Go 1.22+)

Sebelum Go 1.22, `ServeMux` bawaan cukup terbatas: tidak bisa membedakan method HTTP (`GET` vs `POST` ke path yang sama harus dicek manual di dalam handler), dan tidak ada cara native menangkap parameter path (`/tasks/123`). Banyak orang karena itu memakai router eksternal seperti `chi` atau `gorilla/mux`.

Sejak **Go 1.22**, `ServeMux` diperkuat secara signifikan ([proposal "enhanced ServeMux routing"](https://github.com/golang/go/issues/61410)): pattern sekarang bisa mengandung **method** dan **wildcard path**.

```go
mux := http.NewServeMux()
mux.HandleFunc("GET /tasks", h.list)
mux.HandleFunc("POST /tasks", h.create)
mux.HandleFunc("GET /tasks/{id}", h.get)
mux.HandleFunc("PUT /tasks/{id}", h.update)
mux.HandleFunc("DELETE /tasks/{id}", h.delete)
```

Aturan pattern (dari [dokumentasi resmi `net/http`](https://pkg.go.dev/net/http#ServeMux) dan [pembahasan detail perubahannya](https://eli.thegreenplace.net/2023/better-http-server-routing-in-go-122)):
- Format umum: `[METHOD ][HOST]/[PATH]`. Bagian method opsional (kalau tidak ditulis, cocok untuk semua method); host juga opsional.
- `{name}` menangkap **satu segmen** path. Ambil nilainya di handler dengan `r.PathValue("name")`.
- `{name...}` (dengan tiga titik) menangkap **sisa path** dari titik itu, termasuk `/` di dalamnya — dipakai untuk path yang panjangnya bervariasi (misalnya serve file: `/static/{path...}`).
- Pattern yang lebih **spesifik** menang dibanding yang lebih umum, tidak peduli urutan pendaftaran. Contoh: `/tasks/{id}` dan `/tasks/summary` bisa didaftarkan dalam urutan apapun, `/tasks/summary` (literal, lebih spesifik) akan selalu menang untuk path itu dibanding `/tasks/{id}` (wildcard).
- Pattern yang **sama persis** didaftarkan dua kali akan **panic** saat register (bukan error yang harus dicek, langsung crash saat startup — ini disengaja supaya bug ketahuan sedini mungkin, bukan menyelinap ke production).

Ini artinya untuk API CRUD berukuran sedang, kamu **tidak perlu** router eksternal — stdlib sudah cukup. (Router eksternal seperti `chi` tetap valid pilihan untuk kebutuhan lanjutan seperti middleware chaining yang lebih ekspresif atau grouping route bersarang, tapi bukan kebutuhan wajib.)

### Mengambil path parameter

```go
func (h *TaskHandler) get(w http.ResponseWriter, r *http.Request) {
	id, err := strconv.ParseInt(r.PathValue("id"), 10, 64)
	if err != nil {
		writeError(w, http.StatusBadRequest, "id harus berupa angka")
		return
	}
	// ...
}
```

`r.PathValue("id")` selalu mengembalikan `string` (mentah dari URL) — kamu tetap bertanggung jawab mengonversi dan memvalidasi sendiri, sama seperti prinsip "input dari luar tidak bisa dipercaya" dari file 15.1.

## 16.5 Anatomi request dan response

### Membaca dari request

Beberapa bagian `*http.Request` yang paling sering dipakai:

| Field/Method | Isi |
|---|---|
| `r.Method` | String method, misal `"GET"`, `"POST"` (biasanya tidak perlu dicek manual lagi kalau sudah pakai pattern `"GET /path"`) |
| `r.URL.Path` | Path URL, misal `/tasks/1` |
| `r.URL.Query()` | `url.Values` (mirip `map[string][]string`) untuk query string, misal `?page=2` |
| `r.Header.Get("Content-Type")` | Ambil satu header |
| `r.Body` | `io.ReadCloser` — body request, dibaca sekali (streaming, bukan `[]byte` langsung) |
| `r.PathValue("nama")` | Ambil wildcard path (Go 1.22+) |

### Menulis ke response

`http.ResponseWriter` punya tiga method inti:
- `w.Header().Set(key, value)` — set header. **Harus** dipanggil **sebelum** `WriteHeader`/`Write`, karena begitu body mulai ditulis, header sudah "terkirim" dan tidak bisa diubah lagi.
- `w.WriteHeader(statusCode)` — kirim status code. Kalau tidak dipanggil manual, otomatis jadi `200 OK` begitu kamu mulai `Write`.
- `w.Write([]byte)` — tulis body. Bisa dipanggil berkali-kali (streaming).

Urutan ini **wajib**: Header dulu, lalu WriteHeader, lalu Write. Kebalik urutannya adalah bug yang umum untuk pemula (menulis body dulu baru set header — header yang di-set setelah itu tidak akan berefek, meskipun Go tidak selalu memberi error yang jelas soal ini).

## 16.6 JSON: encode dan decode

Package `encoding/json` adalah pengganti serialisasi manual yang biasa kamu tulis di CP untuk parsing input.

### Struct tag untuk kontrol nama field JSON

```go
type Task struct {
	ID        int64     `json:"id"`
	Title     string    `json:"title"`
	Done      bool      `json:"done"`
	CreatedAt time.Time `json:"created_at"`
}
```

String dalam backtick setelah tipe field (`` `json:"id"` ``) adalah **struct tag** — metadata yang dibaca lewat reflection oleh `encoding/json` untuk menentukan nama key JSON. Tanpa tag, `encoding/json` memakai nama field Go apa adanya (jadi `ID`, `Title`, dst — huruf besar, kurang lazim untuk konvensi JSON yang biasanya `camelCase` atau `snake_case`).

Aturan penting: field yang di-encode/decode `encoding/json` **harus exported** (huruf awal kapital) — field `private` (huruf kecil) akan **dilewati begitu saja**, tanpa error. Ini konsisten dengan aturan visibility Go yang sudah dibahas di file 08 (exported vs unexported), tapi konsekuensinya di sini sering menjebak pemula: struct dengan field huruf kecil akan menghasilkan JSON `{}` kosong tanpa peringatan apapun.

### Decode: JSON masuk jadi struct Go

```go
type createTaskRequest struct {
	Title string `json:"title"`
}

func (h *TaskHandler) create(w http.ResponseWriter, r *http.Request) {
	var req createTaskRequest
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
		writeError(w, http.StatusBadRequest, "body JSON tidak valid")
		return
	}
	if req.Title == "" {
		writeError(w, http.StatusBadRequest, "title wajib diisi")
		return
	}
	// ...
}
```

`json.NewDecoder(r.Body).Decode(&req)` membaca langsung dari stream `r.Body` (lebih efisien dibanding `io.ReadAll` lalu `json.Unmarshal` untuk body besar, karena tidak perlu menyimpan seluruh body di memori dulu). Selalu pakai **pointer** (`&req`) — sama seperti alasan `fmt.Fscan(reader, &x)` di file 09, `Decode` perlu menulis ke variabel kamu, bukan menerima copy-nya.

Perhatikan dua validasi terpisah di atas: `err != nil` mengecek apakah **JSON-nya valid secara sintaks**, sementara `req.Title == ""` mengecek **aturan bisnis** (title tidak boleh kosong). JSON `{}` (object kosong) itu **valid** secara sintaks JSON — `Title` akan otomatis terisi zero value `""` (ingat file 02: Go tidak punya "uninitialized garbage", semua otomatis zero value) — makanya validasi bisnis harus dicek terpisah, tidak akan tertangkap oleh `err != nil`.

### Encode: struct Go jadi JSON response

```go
func writeJSON(w http.ResponseWriter, status int, v any) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(status)
	if err := json.NewEncoder(w).Encode(v); err != nil {
		log.Printf("writeJSON: gagal encode response: %v", err)
	}
}
```

Helper ini dipakai di semua handler supaya konsisten. Parameter `v any` (ingat `any` dari file 08.5 — alias untuk `interface{}`) menerima struct apapun untuk di-encode. `json.NewEncoder(w).Encode(v)` menulis JSON langsung ke `w` (streaming, sama alasannya seperti Decoder).

Kenapa error di sini cuma **di-log**, bukan dikirim balik sebagai response error? Karena di titik ini `w.WriteHeader(status)` **sudah dipanggil** — response sudah mulai terkirim ke client. Sudah terlambat untuk mengganti status code atau menulis body error yang berbeda. Ini konsekuensi dari model streaming `http.ResponseWriter`: begitu bagian awal response terkirim, tidak ada jalan mundur.

## 16.7 Struktur lengkap: Task Manager API v1 (in-memory)

Menggabungkan semua di atas, ini versi pertama Task Manager API — penyimpanan masih di memori (map + mutex), belum database sungguhan (itu topik file 18).

```go
package main

import (
	"encoding/json"
	"errors"
	"log"
	"net/http"
	"strconv"
	"sync"
	"time"
)

type Task struct {
	ID        int64     `json:"id"`
	Title     string    `json:"title"`
	Done      bool      `json:"done"`
	CreatedAt time.Time `json:"created_at"`
}

var ErrNotFound = errors.New("task not found")

type TaskStore struct {
	mu     sync.Mutex
	tasks  map[int64]Task
	nextID int64
}

func NewTaskStore() *TaskStore {
	return &TaskStore{
		tasks:  make(map[int64]Task),
		nextID: 1,
	}
}

func (s *TaskStore) Create(title string) Task {
	s.mu.Lock()
	defer s.mu.Unlock()

	t := Task{
		ID:        s.nextID,
		Title:     title,
		Done:      false,
		CreatedAt: time.Now(),
	}
	s.tasks[t.ID] = t
	s.nextID++
	return t
}

func (s *TaskStore) List() []Task {
	s.mu.Lock()
	defer s.mu.Unlock()

	result := make([]Task, 0, len(s.tasks))
	for _, t := range s.tasks {
		result = append(result, t)
	}
	return result
}

func (s *TaskStore) Get(id int64) (Task, error) {
	s.mu.Lock()
	defer s.mu.Unlock()

	t, ok := s.tasks[id]
	if !ok {
		return Task{}, ErrNotFound
	}
	return t, nil
}

func (s *TaskStore) Update(id int64, title string, done bool) (Task, error) {
	s.mu.Lock()
	defer s.mu.Unlock()

	t, ok := s.tasks[id]
	if !ok {
		return Task{}, ErrNotFound
	}
	t.Title = title
	t.Done = done
	s.tasks[id] = t
	return t, nil
}

func (s *TaskStore) Delete(id int64) error {
	s.mu.Lock()
	defer s.mu.Unlock()

	if _, ok := s.tasks[id]; !ok {
		return ErrNotFound
	}
	delete(s.tasks, id)
	return nil
}

type TaskHandler struct {
	store *TaskStore
}

func writeJSON(w http.ResponseWriter, status int, v any) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(status)
	if err := json.NewEncoder(w).Encode(v); err != nil {
		log.Printf("writeJSON: gagal encode response: %v", err)
	}
}

type errorResponse struct {
	Error string `json:"error"`
}

func writeError(w http.ResponseWriter, status int, msg string) {
	writeJSON(w, status, errorResponse{Error: msg})
}

func (h *TaskHandler) list(w http.ResponseWriter, r *http.Request) {
	writeJSON(w, http.StatusOK, h.store.List())
}

type createTaskRequest struct {
	Title string `json:"title"`
}

func (h *TaskHandler) create(w http.ResponseWriter, r *http.Request) {
	var req createTaskRequest
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
		writeError(w, http.StatusBadRequest, "body JSON tidak valid")
		return
	}
	if req.Title == "" {
		writeError(w, http.StatusBadRequest, "title wajib diisi")
		return
	}

	task := h.store.Create(req.Title)
	writeJSON(w, http.StatusCreated, task)
}

func (h *TaskHandler) get(w http.ResponseWriter, r *http.Request) {
	id, err := strconv.ParseInt(r.PathValue("id"), 10, 64)
	if err != nil {
		writeError(w, http.StatusBadRequest, "id harus berupa angka")
		return
	}

	task, err := h.store.Get(id)
	if err != nil {
		writeError(w, http.StatusNotFound, err.Error())
		return
	}
	writeJSON(w, http.StatusOK, task)
}

type updateTaskRequest struct {
	Title string `json:"title"`
	Done  bool   `json:"done"`
}

func (h *TaskHandler) update(w http.ResponseWriter, r *http.Request) {
	id, err := strconv.ParseInt(r.PathValue("id"), 10, 64)
	if err != nil {
		writeError(w, http.StatusBadRequest, "id harus berupa angka")
		return
	}

	var req updateTaskRequest
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
		writeError(w, http.StatusBadRequest, "body JSON tidak valid")
		return
	}

	task, err := h.store.Update(id, req.Title, req.Done)
	if err != nil {
		writeError(w, http.StatusNotFound, err.Error())
		return
	}
	writeJSON(w, http.StatusOK, task)
}

func (h *TaskHandler) delete(w http.ResponseWriter, r *http.Request) {
	id, err := strconv.ParseInt(r.PathValue("id"), 10, 64)
	if err != nil {
		writeError(w, http.StatusBadRequest, "id harus berupa angka")
		return
	}

	if err := h.store.Delete(id); err != nil {
		writeError(w, http.StatusNotFound, err.Error())
		return
	}
	w.WriteHeader(http.StatusNoContent)
}

func main() {
	store := NewTaskStore()
	h := &TaskHandler{store: store}

	mux := http.NewServeMux()
	mux.HandleFunc("GET /tasks", h.list)
	mux.HandleFunc("POST /tasks", h.create)
	mux.HandleFunc("GET /tasks/{id}", h.get)
	mux.HandleFunc("PUT /tasks/{id}", h.update)
	mux.HandleFunc("DELETE /tasks/{id}", h.delete)

	log.Println("listening on :8080")
	if err := http.ListenAndServe(":8080", mux); err != nil {
		log.Fatal(err)
	}
}
```

Beberapa keputusan desain yang perlu diperhatikan:
- `TaskStore` punya `sync.Mutex` (`mu`) yang di-`Lock()`/`Unlock()` di **setiap** method, termasuk `List` (yang cuma membaca). Ini karena map di Go **bukan** aman diakses konkuren (menulis dan membaca map dari goroutine berbeda tanpa sinkronisasi adalah race condition — dibahas mendalam di file 20). Pola `defer s.mu.Unlock()` tepat setelah `Lock()` memastikan mutex selalu terlepas, bahkan kalau ada `return` di tengah fungsi.
- `TaskHandler` menyimpan **pointer** ke `TaskStore` (`store *TaskStore`), bukan value. Kalau ini value (`TaskStore` tanpa pointer), setiap request akan bekerja di atas **copy** store yang berbeda-beda (termasuk copy mutex-nya sendiri — yang secara teknis juga salah dipakai, `sync.Mutex` tidak boleh di-copy setelah dipakai) dan perubahan tidak akan konsisten antar request.
- Error sentinel `ErrNotFound` (pola dari file 04.7, dipakai lagi di sini) memungkinkan handler membedakan "tidak ketemu" (jadi HTTP 404) dari error lain di masa depan (kalau nanti ada, misalnya, error koneksi database di file 18, itu akan jadi HTTP 500).

## 16.8 Menjalankan dan menguji manual

Simpan sebagai `main.go` dalam folder module (lihat 15.6 untuk setup `go.mod`), lalu:

```powershell
go run .
```

Untuk mengetes tanpa menulis client terpisah, PowerShell punya `Invoke-RestMethod` (mirip `curl` tapi native PowerShell):

```powershell
# Create
Invoke-RestMethod -Uri "http://localhost:8080/tasks" -Method Post -Body '{"title":"Belajar Go backend"}' -ContentType "application/json"

# List
Invoke-RestMethod -Uri "http://localhost:8080/tasks" -Method Get

# Get by id
Invoke-RestMethod -Uri "http://localhost:8080/tasks/1" -Method Get

# Update
Invoke-RestMethod -Uri "http://localhost:8080/tasks/1" -Method Put -Body '{"title":"Belajar Go backend","done":true}' -ContentType "application/json"

# Delete
Invoke-WebRequest -Uri "http://localhost:8080/tasks/1" -Method Delete -UseBasicParsing
```

Semua endpoint di atas **sudah dijalankan dan diverifikasi** end-to-end (lewat `Invoke-RestMethod`/`Invoke-WebRequest`) sebelum ditulis di sini. Hasil aktualnya:

| Request | Status | Body response |
|---|---|---|
| `POST /tasks` `{"title":"Belajar Go backend"}` | `201 Created` | `{"id":1,"title":"Belajar Go backend","done":false,"created_at":"..."}` |
| `GET /tasks` | `200 OK` | Array berisi task yang sudah dibuat |
| `GET /tasks/1` | `200 OK` | Task dengan id 1 |
| `PUT /tasks/1` `{"title":"...","done":true}` | `200 OK` | Task ter-update, `done:true` |
| `DELETE /tasks/1` | `204 No Content` | (body kosong) |
| `GET /tasks/1` (setelah delete) | `404 Not Found` | `{"error":"task not found"}` |
| `POST /tasks` `{}` (tanpa title) | `400 Bad Request` | `{"error":"title wajib diisi"}` |
| `GET /tasks/abc` (id bukan angka) | `400 Bad Request` | `{"error":"id harus berupa angka"}` |
| `POST /tasks` dengan body bukan JSON valid | `400 Bad Request` | `{"error":"body JSON tidak valid"}` |
| `PUT /tasks/999` (id tidak ada) | `404 Not Found` | `{"error":"task not found"}` |

## 16.9 Perbandingan konsep untuk yang familiar C++ competitive programming

| Konsep CP (C++/Go) | Konsep Backend (Go) |
|---|---|
| Baca sekali dari `os.Stdin`/`cin` | Baca berkali-kali, satu kali per request, dari `r.Body` |
| Tulis sekali ke `os.Stdout`/`cout` | Tulis berkali-kali, satu kali per request, ke `http.ResponseWriter` |
| Program keluar setelah selesai | Program (server) tidak pernah keluar sendiri, harus dihentikan manual/sinyal OS |
| Satu "kasus uji" diproses berurutan | Banyak request diproses **bersamaan**, satu goroutine per request |
| Format input pasti sesuai batasan soal | Format input (JSON) harus **selalu dicek valid**, tidak ada garansi |
| `fmt.Fscan`/`fmt.Fprintln` ke `bufio` | `json.Decoder`/`json.Encoder` ke `http.ResponseWriter`/`r.Body` |

## 16.10 Ringkasan

- `http.NewServeMux()` + `mux.HandleFunc("METHOD /path", handler)` adalah pola routing standar sejak Go 1.22, cukup untuk kebanyakan REST API tanpa router eksternal.
- `{name}` menangkap satu segmen path, `{name...}` menangkap sisa path; ambil dengan `r.PathValue`.
- `encoding/json` bekerja lewat struct tag (`` `json:"..."` ``) dan **hanya** memproses field exported.
- Urutan menulis response wajib: set header dulu, baru `WriteHeader`, baru `Write` (atau `Encode` yang melakukan `Write` di baliknya).
- Shared state (seperti `TaskStore`) harus dilindungi `sync.Mutex` karena request diproses konkuren — detail lengkap soal ini ada di file 20, tapi patternya sudah harus dipakai sejak sekarang.

File berikutnya merapikan struktur ini — memisahkan handler/service/repository jadi layer terpisah, menambahkan middleware, dan mengenalkan `context.Context` yang mengalir di sepanjang lifecycle satu request. Lanjut ke [[17-arsitektur-layer-middleware-context]].
