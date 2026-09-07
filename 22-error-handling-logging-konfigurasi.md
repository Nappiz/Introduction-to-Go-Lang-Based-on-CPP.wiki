# 22. Error Handling, Logging, dan Konfigurasi

Fitur URL health checker di file 21 melengkapi sisi *fungsional* Task Manager API. File ini merapikan sisi yang sering diabaikan pemula tapi krusial di backend produksi: bagaimana error dilaporkan dengan informasi yang cukup, bagaimana log bisa benar-benar dianalisis (bukan cuma `fmt.Println` yang berantakan), dan bagaimana konfigurasi divalidasi sejak start, bukan meledak di tengah jalan saat sudah dipakai user.

## 22.1 Kenapa ini penting: debugging tanpa "resubmit"

Ingat file 15.1: di CP, kalau salah, kamu lihat verdict WA/RE/TLE, perbaiki, **resubmit**. Siklus feedback-nya cepat dan kamu punya kendali penuh mengulang kapan saja. Di backend, siklusnya sangat berbeda:
- Bug muncul di server **milik orang lain** (production), bukan di laptop kamu.
- Kamu **tidak bisa** "resubmit" — request yang gagal sudah gagal, user sudah terdampak.
- Satu-satunya jejak yang tersisa untuk memahami apa yang terjadi adalah **log** dan **pesan error** yang sempat tercatat.

Konsekuensinya: kualitas error handling dan logging **langsung** menentukan seberapa cepat kamu bisa mendiagnosis masalah production. Log yang asal-asalan (`fmt.Println("error")`) berarti kamu akan menebak-nebak buta saat insiden sungguhan terjadi.

## 22.2 Custom error types — lebih dari sekadar pesan string

Sejak file 04.7 dan 17.3, kamu sudah memakai `errors.New` (pesan statis) dan `fmt.Errorf("...: %w", err)` (wrapping). Itu cukup untuk banyak kasus, tapi kadang pemanggil butuh **data terstruktur** dari error itu, bukan cuma teksnya. Untuk itu, buat **tipe error custom**: struct yang mengimplementasikan interface `error` (ingat: interface `error` cuma butuh satu method, `Error() string` — file 08.5).

```go
type ValidationError struct {
	Field   string
	Message string
}

func (e *ValidationError) Error() string {
	return fmt.Sprintf("validasi gagal pada field %q: %s", e.Field, e.Message)
}

func validateTitle(title string) error {
	if title == "" {
		return &ValidationError{Field: "title", Message: "tidak boleh kosong"}
	}
	if len(title) > 100 {
		return &ValidationError{Field: "title", Message: "maksimum 100 karakter"}
	}
	return nil
}

func createTask(title string) error {
	if err := validateTitle(title); err != nil {
		return fmt.Errorf("createTask: %w", err) // tetap di-wrap seperti biasa
	}
	return nil
}
```

`ValidationError` membawa **dua field** (`Field`, `Message`) yang bisa dibaca ulang oleh pemanggil — beda dari `errors.New("title tidak boleh kosong")` yang begitu jadi string, informasinya "menyatu" dan sulit diproses ulang secara terstruktur (kamu terpaksa parsing string kalau butuh tahu field mana yang bermasalah, sangat rapuh).

### `errors.As` — pengecekan lewat tipe, bukan hanya identitas

File 17.4 sudah memakai `errors.Is` untuk mengecek "apakah error ini **identitasnya** sama dengan `ErrNotFound`" (dibandingkan lewat sentinel error yang sama). Untuk custom error type yang membawa **data**, kamu butuh `errors.As` — "apakah error ini (atau salah satu yang di-wrap-nya) **bertipe** `*ValidationError`? kalau ya, isi variabel ini dengan nilainya":

```go
var ve *ValidationError
if errors.As(err, &ve) {
	fmt.Printf("terdeteksi ValidationError -> Field=%q Message=%q\n", ve.Field, ve.Message)
}
```

Sudah diverifikasi, dengan `err` yang sudah di-wrap dua lapis (`createTask` membungkus error dari `validateTitle`):
```
error message: createTask: validasi gagal pada field "title": tidak boleh kosong
terdeteksi ValidationError -> Field="title" Message="tidak boleh kosong"
errors.As pada error lain: false
```

Persis seperti `errors.Is`, `errors.As` **menembus** semua layer `%w` wrapping untuk menemukan tipe yang cocok — tidak peduli berapa banyak `fmt.Errorf(...: %w", err)` di antara error asli dan titik kamu mengecek. Baris terakhir (`errors.As pada error lain: false`) membuktikan ini **type-safe**: error lain yang bukan `*ValidationError` (di sini, error database biasa) tidak akan pernah "salah kena" cocok.

### Kapan pakai sentinel error (`errors.New` + `errors.Is`) vs custom type (`errors.As`)

| Kebutuhan | Pilihan |
|---|---|
| Cuma perlu tahu **jenis kegagalan** (ketemu/tidak, kosong/tidak) | Sentinel error (`var ErrNotFound = errors.New(...)`), cek dengan `errors.Is` |
| Perlu membawa **data tambahan** yang terstruktur (field mana, nilai apa, kode apa) | Custom error type (`struct` + `Error() string`), cek dengan `errors.As` |

Keduanya **tidak eksklusif** — proyek nyata biasanya memakai kombinasi keduanya sesuai kebutuhan tiap kasus, seperti yang sudah terlihat di `task.ErrNotFound` (sentinel, file 17.1) dan `ValidationError` (custom type) hidup berdampingan.

## 22.3 `log/slog` — logging terstruktur

`log/slog` (**s**tructured **log**, bagian standard library sejak Go 1.21) sudah dipakai sejak file 17.7 tanpa dijelaskan detail. Bedanya dari `fmt.Println`/`log.Println` biasa: setiap entry log punya **struktur** (key-value pairs), bukan cuma teks bebas — ini yang membuatnya bisa **diproses ulang** oleh tool log aggregator (seperti Elasticsearch, Loki, CloudWatch Logs Insights, dll) lewat query, bukan cuma dibaca manusia satu-satu.

### Text vs JSON handler

```go
textLogger := slog.New(slog.NewTextHandler(os.Stdout, nil))
textLogger.Info("format text (default, dipakai sejak file 17)", "user_id", 42, "action", "login")

jsonLogger := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
	Level: slog.LevelDebug,
}))
jsonLogger.Info("format JSON (cocok untuk log aggregator/production)", "user_id", 42, "action", "login")
```

Sudah diverifikasi, output aktual:
```
time=2026-09-07T14:44:11.807+07:00 level=INFO msg="format text (default, dipakai sejak file 17)" user_id=42 action=login
{"time":"2026-09-07T14:44:11.8094407+07:00","level":"INFO","msg":"format JSON (cocok untuk log aggregator/production)","user_id":42,"action":"login"}
```

**Text handler** cocok untuk development lokal (lebih mudah dibaca manusia langsung dari terminal). **JSON handler** cocok untuk production (setiap baris adalah objek JSON valid, langsung bisa diparse otomatis oleh sistem logging apapun). Keduanya menerima key-value pairs **sama persis** — pasangan `"user_id", 42` berarti key `"user_id"` dengan value `42`, dan seterusnya berpasangan. Kalau jumlah argumen key-value ganjil (lupa satu pasangan), `slog` tidak akan crash, tapi akan menyisipkan pasangan `"!BADKEY"` di outputnya sebagai tanda ada yang salah — baik diketahui saat development, sebelum sempat terbawa ke production.

### Level logging dan filtering

```go
defaultLogger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
defaultLogger.Debug("ini TIDAK akan muncul karena level default adalah Info")
defaultLogger.Info("ini AKAN muncul")
```

Sudah diverifikasi: baris `Debug` **benar-benar tidak muncul** di output, hanya baris `Info` yang tercetak. Level default `slog` (kalau `HandlerOptions` tidak diisi, `nil`) adalah `LevelInfo` — artinya `Debug` **disaring habis**, tidak diproses sama sekali (bukan cuma disembunyikan tampilannya). Empat level yang tersedia, berurutan dari paling rendah: `Debug` < `Info` < `Warn` < `Error`. Untuk mengaktifkan `Debug` (misalnya saat development atau debugging masalah spesifik), set eksplisit lewat `HandlerOptions{Level: slog.LevelDebug}` seperti contoh `jsonLogger` di atas.

Pemetaan level yang wajar untuk backend:
| Level | Kapan dipakai |
|---|---|
| `Debug` | Detail teknis yang hanya relevan saat aktif men-debug sesuatu (isi variabel, langkah internal) |
| `Info` | Kejadian normal yang layak dicatat (request masuk, task dibuat, service start) |
| `Warn` | Sesuatu yang tidak ideal tapi **belum** merusak operasi (retry berhasil setelah percobaan pertama gagal, mendekati rate limit) |
| `Error` | Operasi gagal dan butuh perhatian (query database gagal, panic tertangkap seperti file 17.7) |

### Atribut persisten dengan `With`

```go
requestLogger := jsonLogger.With("request_id", "abc-123", "path", "/tasks")
requestLogger.Info("request diterima")
requestLogger.Info("request selesai", "status", 200, "duration_ms", 15)
```

Sudah diverifikasi, kedua log otomatis membawa `request_id` dan `path` **tanpa perlu diulang manual** di setiap panggilan:
```
{"time":"...","level":"INFO","msg":"request diterima","request_id":"abc-123","path":"/tasks"}
{"time":"...","level":"INFO","msg":"request selesai","request_id":"abc-123","path":"/tasks","status":200,"duration_ms":15}
```

`With(...)` mengembalikan logger **baru** (tidak mengubah logger asal) yang otomatis menyisipkan atribut itu ke **semua** log berikutnya lewat logger baru itu. Ini pola yang sangat berguna untuk middleware seperti `Logging` di file 17.7 — request ID (dari `RequestIDFromContext`) bisa disisipkan sekali di awal request, lalu semua log sepanjang pemrosesan request itu otomatis konsisten membawa ID yang sama tanpa perlu diulang manual di setiap titik log.

### Grouping dengan `slog.Group`

```go
jsonLogger.Info("task dibuat",
	slog.Group("task",
		slog.Int64("id", 7),
		slog.String("title", "Belajar slog"),
	),
)
```

Sudah diverifikasi: `{"time":"...","level":"INFO","msg":"task dibuat","task":{"id":7,"title":"Belajar slog"}}` — atribut `id` dan `title` dikelompokkan dalam objek JSON bersarang `"task": {...}`, bukan jadi key sejajar di level atas. Ini berguna kalau kamu punya banyak atribut yang jelas berkaitan (semuanya milik "task" tertentu), menjaga struktur log tetap rapi dan mudah di-query berdasarkan namespace-nya.

## 22.4 Konfigurasi — baca dari environment variable, validasi sejak start

Ingat 12.4/prinsip file 15.1: input dari luar tidak bisa dipercaya. Konfigurasi (dari environment variable, file, dll) **juga** termasuk "input dari luar" — kalau salah/hilang, aplikasi harus **gagal secepat mungkin saat startup** (fail fast) dengan pesan jelas, bukan jalan dengan konfigurasi yang salah dan baru meledak membingungkan saat sudah dipakai user di tengah malam.

```go
type Config struct {
	Port            int
	DatabaseURL     string
	ShutdownTimeout time.Duration
	Debug           bool
}

func Load() (Config, error) {
	cfg := Config{
		Port:            8080,
		ShutdownTimeout: 5 * time.Second,
		Debug:           false,
	}

	if v := os.Getenv("PORT"); v != "" {
		port, err := strconv.Atoi(v)
		if err != nil {
			return Config{}, fmt.Errorf("config: PORT tidak valid: %w", err)
		}
		cfg.Port = port
	}

	cfg.DatabaseURL = os.Getenv("DATABASE_URL")

	if v := os.Getenv("DEBUG"); v != "" {
		debug, err := strconv.ParseBool(v)
		if err != nil {
			return Config{}, fmt.Errorf("config: DEBUG tidak valid: %w", err)
		}
		cfg.Debug = debug
	}

	if err := cfg.validate(); err != nil {
		return Config{}, err
	}
	return cfg, nil
}

func (c Config) validate() error {
	if c.Port < 1 || c.Port > 65535 {
		return fmt.Errorf("config: PORT harus 1-65535, dapat %d", c.Port)
	}
	if c.DatabaseURL == "" {
		return fmt.Errorf("config: DATABASE_URL wajib diisi")
	}
	return nil
}
```

Pola pentingnya: **default yang wajar** diisi dulu (`Port: 8080`, dst), **baru** dioverride kalau environment variable-nya benar-benar diset (`os.Getenv` mengembalikan string kosong kalau tidak diset — dicek dengan `v != ""`), lalu semuanya **divalidasi** sebelum dikembalikan.

Sudah diverifikasi 4 skenario:
```
--- kasus 1: DATABASE_URL tidak diset (harus gagal validasi) ---
error: config: DATABASE_URL wajib diisi
--- kasus 2: PORT tidak valid (harus gagal parse) ---
error: config: PORT tidak valid: strconv.Atoi: parsing "not-a-number": invalid syntax
--- kasus 3: semua valid ---
config: {Port:9090 DatabaseURL:postgres://localhost/taskapi ShutdownTimeout:5s Debug:true} | error: <nil>
--- kasus 4: pakai default (PORT/DEBUG tidak diset) ---
config: {Port:8080 DatabaseURL:postgres://localhost/taskapi ShutdownTimeout:5s Debug:false} | error: <nil>
```

Di `main.go`, pola pemakaiannya:

```go
func main() {
	cfg, err := config.Load()
	if err != nil {
		// logger belum tentu siap sepenuhnya di titik ini (tergantung urutan setup),
		// jadi log.Fatal (dari package "log" bawaan) tetap valid untuk error startup sepagi ini
		log.Fatal("gagal memuat konfigurasi:", err)
	}
	// ... lanjutkan setup dengan cfg yang sudah pasti valid ...
}
```

`log.Fatal` (bukan `slog`) sengaja dipakai khusus untuk **kegagalan startup sebelum semua dependency siap** — ini satu-satunya tempat di seluruh proyek yang masih pakai `log` standar polos, karena pada titik ini logger `slog` yang terkonfigurasi mungkin belum tentu selesai disiapkan (apalagi kalau konfigurasi logger itu sendiri bagian dari `Config` yang gagal dimuat).

Untuk proyek yang konfigurasinya lebih kompleks (banyak field bersarang, validasi lebih rumit), library `go-playground/validator` populer dipakai untuk validasi berbasis struct tag (mirip `json:"..."` tapi untuk aturan validasi, misal `` `validate:"required,min=1,max=65535"` ``) — di luar cakupan detail modul ini, tapi baik diketahui sebagai opsi kalau validasi manual seperti di atas mulai terasa berulang-ulang untuk struct config yang besar.

## 22.5 Menyatukan ke Task Manager API

Menggabungkan semua materi file 15-22, `main.go` versi terbaru:

```go
func main() {
	cfg, err := config.Load()
	if err != nil {
		log.Fatal("gagal memuat konfigurasi:", err)
	}

	level := slog.LevelInfo
	if cfg.Debug {
		level = slog.LevelDebug
	}
	logger := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{Level: level}))

	pool, err := pgxpool.New(context.Background(), cfg.DatabaseURL)
	if err != nil {
		logger.Error("gagal konek database", "error", err)
		os.Exit(1)
	}
	defer pool.Close()

	repo := task.NewPostgresRepository(pool)
	svc := task.NewService(repo, logger)
	handler := task.NewHandler(svc, logger)

	mux := http.NewServeMux()
	handler.Register(mux)

	wrapped := middleware.Chain(mux,
		middleware.WithRequestID,
		middleware.Logging(logger),
		middleware.Recover(logger),
	)

	srv := &http.Server{
		Addr:    fmt.Sprintf(":%d", cfg.Port),
		Handler: wrapped,
	}

	serverErr := make(chan error, 1)
	go func() { serverErr <- srv.ListenAndServe() }()

	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()

	select {
	case err := <-serverErr:
		if err != nil && !errors.Is(err, http.ErrServerClosed) {
			logger.Error("server berhenti tidak normal", "error", err)
			os.Exit(1)
		}
	case <-ctx.Done():
		logger.Info("sinyal shutdown diterima")
		shutdownCtx, cancel := context.WithTimeout(context.Background(), cfg.ShutdownTimeout)
		defer cancel()
		if err := srv.Shutdown(shutdownCtx); err != nil {
			logger.Error("graceful shutdown gagal", "error", err)
		}
	}

	logger.Info("server berhenti")
}
```

Setiap bagian `main.go` ini sekarang punya rujukan jelas: `config.Load()` (22.4), `slog` dengan level dinamis dari config (22.3), `pgxpool` (file 18.7), layer Handler/Service/Repository (file 17), middleware chain (file 17.7), dan graceful shutdown (file 21.5) — semuanya merupakan potongan yang sudah **masing-masing** diverifikasi terpisah di file-filenya sendiri, di sini cuma disatukan sebagai wiring akhir.

## 22.6 Perbandingan mental model untuk yang familiar C++ competitive programming

| Konsep CP | Konsep Backend |
|---|---|
| `assert()` untuk cek asumsi saat development | Validasi konfigurasi/input yang **selalu** aktif, bahkan di production — bukan cuma dev |
| Debug print manual (`cerr << x`) lalu dihapus sebelum submit | `slog.Debug(...)` yang **tetap ada** di kode, tinggal diaktifkan via level tanpa ubah kode |
| Verdict WA/RE/TLE dari judge | Log terstruktur + error message adalah satu-satunya "verdict" yang kamu punya di production |
| Baca kode sendiri untuk debug (kamu satu-satunya "user") | Log harus bisa dipahami orang lain di tim, dan oleh dirimu sendiri berbulan-bulan kemudian |

## 22.7 Ringkasan

- Custom error type (struct + `Error() string`) membawa data terstruktur; dicek dengan `errors.As`. Sentinel error (`errors.New` + `errors.Is`) cukup untuk kasus identitas sederhana. Keduanya saling melengkapi.
- `log/slog` menghasilkan log terstruktur (key-value), bukan teks bebas — `TextHandler` untuk development, `JSONHandler` untuk production/log aggregator.
- Level (`Debug`/`Info`/`Warn`/`Error`) menyaring log berdasarkan kepentingan; default `Info`, `Debug` harus diaktifkan eksplisit.
- `logger.With(...)` menyisipkan atribut persisten (seperti request ID) ke semua log berikutnya dari logger turunannya, tanpa perlu diulang manual.
- Konfigurasi dibaca dari environment variable dengan default yang wajar, lalu **divalidasi sebelum dipakai** — gagal cepat saat startup lebih baik daripada gagal membingungkan saat sudah dipakai user.

File berikutnya menambahkan lapisan yang belum ada sama sekali di proyek ini: autentikasi. Sampai sekarang, siapapun bisa mengakses semua endpoint Task Manager API — itu akan diperbaiki dengan hashing password dan JWT. Lanjut ke [[23-autentikasi-dan-otorisasi]].
