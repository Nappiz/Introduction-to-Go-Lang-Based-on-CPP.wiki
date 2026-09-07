# 27. Referensi Cepat Backend dan Deployment

File penutup modul backend. Bagian pertama adalah cheat sheet padat untuk dibuka cepat saat kerja (mirip fungsi file 14 untuk modul CP). Bagian kedua membahas langkah dasar supaya kode Go kamu benar-benar siap dijalankan di server sungguhan — sesuatu yang tidak pernah muncul di CP (soal selesai begitu AC), tapi jadi tahap wajib di backend.

## 27.1 Cheat sheet: konsep CP vs backend

| Konsep CP (modul 01-14) | Konsep Backend (modul 15-26) |
|---|---|
| Baca sekali dari stdin, tulis sekali ke stdout | `net/http` — baca/tulis berkali-kali, satu siklus per request (file 16) |
| Program berhenti sendiri setelah selesai | Server hidup terus, berhenti lewat graceful shutdown (file 21.5) |
| Satu alur eksekusi berurutan | Goroutine per request otomatis + goroutine manual untuk concurrency (file 19) |
| `map`/`slice` di memori, hilang begitu program exit | `database/sql` + driver (`pgx` untuk Postgres) untuk data persisten (file 18) |
| Tidak ada shared state antar "proses" | `sync.Mutex`/`RWMutex` melindungi shared state antar goroutine (file 20) |
| Verdict AC/WA/RE/TLE dari judge | `log/slog` terstruktur + `go test` otomatis (file 22, 24) |
| Tidak ada konsep user/login | JWT + `bcrypt` untuk autentikasi, RBAC untuk otorisasi (file 23) |
| Submit ke judge, selesai | Build binary, containerize, deploy, monitor (file 27 ini) |

## 27.2 Cheat sheet: package dan pola concurrency

| Kebutuhan | Pakai |
|---|---|
| Jalankan sesuatu tanpa menunggu | `go func() { ... }()` |
| Tunggu N goroutine selesai | `sync.WaitGroup` (`Add`/`Done`/`Wait`, atau `wg.Go(fn)` sejak Go 1.25) |
| Kirim sinyal/data antar goroutine | `chan T` (unbuffered = rendezvous, buffered = antrian berkapasitas) |
| Tunggu beberapa channel sekaligus | `select { case ... }` |
| Timeout pada operasi | `select` + `time.After(d)`, atau `context.WithTimeout` |
| Batasi jumlah goroutine aktif | Semaphore (`chan struct{}` berkapasitas N) atau worker pool |
| Batalkan pekerjaan yang sedang berjalan | `context.WithCancel`/`WithTimeout`, teruskan `ctx` ke semua operasi turunan |
| Lindungi shared state (baca+tulis campur) | `sync.Mutex` |
| Lindungi shared state (baca >> tulis) | `sync.RWMutex` |
| Inisialisasi tepat sekali | `sync.Once` |
| Counter/flag sederhana tanpa lock eksplisit | `sync/atomic` (`atomic.Int64`, dst) |
| Jalankan N pekerjaan konkuren + kumpulkan error pertama | `golang.org/x/sync/errgroup` |
| Batasi request per waktu | `golang.org/x/time/rate` |
| Cek race condition | `go run -race` / `go test -race` (**selalu**, bukan opsional) |

## 27.3 Cheat sheet: HTTP dan error handling

| Kebutuhan | Pakai |
|---|---|
| Routing dengan method + path param | `mux.HandleFunc("GET /path/{id}", handler)` (Go 1.22+) |
| Ambil path param | `r.PathValue("id")` |
| Decode JSON request | `json.NewDecoder(r.Body).Decode(&v)` |
| Encode JSON response | `json.NewEncoder(w).Encode(v)`, header `Content-Type` **sebelum** `WriteHeader` |
| Middleware | `func(http.Handler) http.Handler`, digabung lewat helper `Chain` |
| Error dengan identitas tetap | `var ErrX = errors.New(...)`, cek dengan `errors.Is` |
| Error dengan data terstruktur | `type XError struct{...}` + `Error() string`, cek dengan `errors.As` |
| Wrap error dengan konteks tambahan | `fmt.Errorf("...: %w", err)` |
| Log terstruktur | `slog.New(slog.NewJSONHandler(...))`, level `Debug`/`Info`/`Warn`/`Error` |
| Hash password | `bcrypt.GenerateFromPassword`/`CompareHashAndPassword` |
| Token sesi | `github.com/golang-jwt/jwt/v5` |

## 27.4 Checklist sebelum kode backend dianggap "siap"

Checklist ini pelengkap checklist modul CP (file 12.5) — sebagian besar poin di sana (soal `append`, slice aliasing, dll) **tetap berlaku**, ditambah poin khusus backend:

- [ ] Apakah semua akses ke shared state (map, struct, counter) dilindungi `sync.Mutex`/`RWMutex` atau `sync/atomic`?
- [ ] Apakah `go test -race ./...` (bukan `go test` polos) dijalankan dan bersih?
- [ ] Apakah setiap goroutine yang dibuat punya jalan keluar yang pasti tercapai (tidak berpotensi leak, file 19.8)?
- [ ] Apakah `context.Context` diteruskan (bukan dibuat baru dari `Background()`) di sepanjang jalur pemrosesan satu request?
- [ ] Apakah semua query database pakai parameter placeholder (`?`/`$1`), bukan string concatenation manual (celah SQL injection)?
- [ ] Apakah `rows.Close()` selalu dipanggil (lewat `defer`) setelah `db.Query`?
- [ ] Apakah konfigurasi (secret, connection string) dibaca dari environment variable, **tidak** hardcoded di kode?
- [ ] Apakah ada validasi input di setiap endpoint yang menerima data dari client?
- [ ] Apakah server punya graceful shutdown (`srv.Shutdown`) dan health check endpoint?
- [ ] Apakah password di-hash (`bcrypt`), tidak pernah disimpan/di-log dalam bentuk asli?
- [ ] Apakah pesan error yang dikirim ke client **tidak** membocorkan detail internal (stack trace, query SQL mentah, dll) — cukup pesan umum, detail lengkap masuk log server saja?

## 27.5 Build binary untuk deployment

Ingat file 15.4: Go compile ke **satu binary statis**, tanpa runtime terpisah. Ini keuntungan besar untuk deployment.

```powershell
go build -o taskapi ./cmd/api
```

Untuk binary produksi, dua flag tambahan yang umum dipakai:

```powershell
$env:CGO_ENABLED="0"
go build -ldflags="-s -w" -o taskapi ./cmd/api
```

- `CGO_ENABLED=0` — matikan cgo, memastikan binary **benar-benar statis** (tidak bergantung pada library C sistem seperti `glibc`). Ini penting terutama kalau target deployment adalah container minimal (27.6) yang tidak punya library sistem sama sekali.
- `-ldflags="-s -w"` — buang informasi debug simbol (`-s`) dan tabel DWARF (`-w`) dari binary, mengecilkan ukurannya. Trade-off: stack trace saat panic jadi kurang detail (tidak ada nama file/baris) — biasanya diterima untuk binary produksi, tapi hindari untuk binary yang masih sering di-debug lokal.

Sudah diverifikasi: build capstone project (file 25) dengan kedua flag ini menghasilkan binary **~10.7 MB** — cukup kecil untuk didistribusikan sebagai container image minimal.

### Cross-compilation — build untuk OS/arch lain

Salah satu kemudahan besar Go: compile untuk platform **lain** tanpa perlu mesin/VM platform itu, cukup ubah environment variable:

```powershell
$env:GOOS="linux"
$env:GOARCH="amd64"
go build -o taskapi-linux ./cmd/api
```

Ini sangat relevan karena kebanyakan server produksi (termasuk hampir semua container/cloud) menjalankan Linux, meski development kamu di Windows (seperti environment modul ini) atau macOS. `go env GOOS GOARCH` menunjukkan target default (mengikuti OS/arch mesin kamu saat ini); mengubah kedua variabel ini **sementara** (khusus command itu) mengarahkan `go build` untuk platform lain.

## 27.6 Containerization dengan Docker — konsep dasar

**Kenapa container relevan untuk backend Go:** container membungkus aplikasi + hal-hal yang dia butuhkan (di kasus Go, karena binary sudah statis, **hampir tidak butuh apapun**) jadi satu unit yang bisa dijalankan konsisten di mesin manapun — laptop kamu, server staging, server produksi, semuanya menjalankan **image** yang identik, menghilangkan kelas bug "jalan di laptop saya, tidak jalan di server".

**Catatan status verifikasi:** contoh `Dockerfile` di bagian ini **belum bisa dieksekusi langsung** di lingkungan penulisan modul ini (Docker daemon tidak aktif saat modul ini ditulis), jadi tidak ada klaim "sudah diverifikasi jalan" untuk build image sungguhan. Sintaks di bawah mengikuti pola multi-stage build yang jadi standar komunitas Go ([dokumentasi resmi Docker soal multi-stage builds](https://docs.docker.com/build/building/multi-stage); [contoh penerapan untuk Go](https://dev.to/young_gao/docker-multi-stage-builds-for-go-from-1gb-to-12mb-production-images-2p1h)) — build binary Go polos (tanpa Docker) yang jadi dasarnya **sudah** diverifikasi (27.5). Kalau kamu punya Docker terinstall dan aktif, jalankan `docker build` untuk memverifikasi sendiri sebelum dipakai serius.

```dockerfile
# Stage 1: build -- pakai image Go lengkap (berat, tapi cuma dipakai saat build)
FROM golang:1.25 AS builder

WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o taskapi ./cmd/api

# Stage 2: run -- image AKHIR, cuma isi binary hasil build, TIDAK ada Go toolchain
FROM scratch

COPY --from=builder /app/taskapi /taskapi

EXPOSE 8080
ENTRYPOINT ["/taskapi"]
```

Konsep **multi-stage build**: `FROM golang:1.25 AS builder` menyiapkan environment lengkap untuk **compile** (compiler, dependency cache, dll — beberapa ratus MB), tapi `FROM scratch` di stage kedua memulai dari image **benar-benar kosong** (`scratch` secara literal berarti tidak ada apapun — bukan Linux minimal, tapi nol byte), dan `COPY --from=builder` cuma menyalin **binary hasil compile** dari stage pertama. Hasil akhirnya: image produksi yang isinya **cuma** binary Go kamu (~10 MB, sesuai ukuran yang sudah diverifikasi di 27.5), tanpa OS, shell, atau tool apapun — ukuran total imagenya bisa di bawah 15 MB dibanding image `golang:1.25` penuh yang bisa lebih dari 800MB ([dev.to, perbandingan ukuran image Go multi-stage](https://dev.to/young_gao/docker-multi-stage-builds-for-go-from-1gb-to-12mb-production-images-2p1h)).

**Trade-off `FROM scratch`:** image ini **tidak punya** shell (tidak bisa `docker exec -it ... sh` untuk debug interaktif), tidak punya sertifikat CA (bermasalah kalau aplikasi kamu perlu memanggil HTTPS eksternal — perlu `COPY --from=builder /etc/ssl/certs/ca-certificates.crt ...` tambahan), dan tidak punya `tzdata` (bermasalah kalau butuh timezone selain UTC). Alternatif yang sedikit lebih permisif tapi tetap minimal adalah base image **distroless** (`gcr.io/distroless/static`) yang sudah menyertakan sertifikat CA dan beberapa hal dasar lain tanpa shell/package manager penuh.

## 27.7 Health check endpoint

Sudah muncul di capstone (file 25.3): `GET /healthz`. Ini bukan sekadar formalitas — orchestrator (Kubernetes, Docker Swarm, load balancer cloud) memakainya untuk tahu **kapan** sebuah instance aplikasi siap menerima traffic, dan **kapan** harus dianggap tidak sehat dan diganti/direstart.

```go
mux.HandleFunc("GET /healthz", func(w http.ResponseWriter, r *http.Request) {
	w.WriteHeader(http.StatusOK)
	w.Write([]byte(`{"status":"ok"}`))
})
```

Untuk aplikasi dengan dependency eksternal (database, dll), health check yang lebih berguna memeriksa **konektivitas** dependency itu, bukan cuma "apakah proses Go masih hidup":

```go
mux.HandleFunc("GET /healthz", func(w http.ResponseWriter, r *http.Request) {
	ctx, cancel := context.WithTimeout(r.Context(), 2*time.Second)
	defer cancel()

	if err := db.PingContext(ctx); err != nil {
		w.WriteHeader(http.StatusServiceUnavailable)
		w.Write([]byte(`{"status":"error","detail":"database unreachable"}`))
		return
	}
	w.WriteHeader(http.StatusOK)
	w.Write([]byte(`{"status":"ok"}`))
})
```

Beberapa sistem membedakan dua jenis health check: **liveness** ("apakah proses ini masih berjalan dan responsif sama sekali?" — kalau gagal, orchestrator akan **restart** instance-nya) dan **readiness** ("apakah instance ini siap menerima traffic **sekarang**?" — kalau gagal, orchestrator akan **berhenti mengirim traffic baru** ke instance ini tanpa langsung restart, misalnya karena masih startup atau dependency sementara tidak tersedia). Untuk aplikasi sederhana, satu endpoint `/healthz` yang memeriksa keduanya sudah cukup; sistem yang lebih besar kadang memisahkan `/healthz/live` dan `/healthz/ready`.

## 27.8 Ringkasan langkah dari kode ke produksi

1. **Tulis kode** mengikuti struktur layer (file 17), dengan test (file 24) dan `-race` bersih (file 20).
2. **Konfigurasi lewat environment variable** (file 22.4), tidak ada secret hardcoded.
3. **Build binary statis** dengan `CGO_ENABLED=0` dan flag `-ldflags="-s -w"` untuk ukuran optimal (27.5).
4. **Containerize** dengan multi-stage `Dockerfile` (27.6) kalau target deployment berbasis container.
5. **Sediakan health check endpoint** yang memeriksa dependency kritikal, bukan cuma proses hidup (27.7).
6. **Pastikan graceful shutdown** (file 21.5) supaya rolling deployment/restart tidak memutus request yang sedang berjalan.
7. **Logging terstruktur** (file 22.3) ke stdout/stderr — biarkan platform deployment (container orchestrator, cloud provider) yang mengumpulkan dan meneruskan log ke sistem observability, jangan menulis log ke file lokal di dalam container (hilang begitu container diganti).

## 27.9 Ke mana lagi setelah modul ini

Modul ini (file 01-27) membawa kamu dari nol pengetahuan Go, lewat competitive programming, sampai bisa membangun dan (secara konsep) men-deploy backend REST API dengan concurrency yang benar. Topik lanjutan yang **sengaja tidak dibahas** karena di luar cakupan "fondasi", tapi baik diketahui sebagai arah belajar selanjutnya:

- **gRPC** dan Protocol Buffers — alternatif REST untuk komunikasi antar servis internal, sangat umum di arsitektur microservices berbasis Go.
- **Message queue** (Kafka, RabbitMQ, NATS) — komunikasi asinkron antar servis, melengkapi pola concurrency in-process yang sudah dibahas file 19-21.
- **Observability lanjutan**: metrics (Prometheus), distributed tracing (OpenTelemetry) — melengkapi logging dasar dari file 22.
- **ORM/query builder** (`ent`, `sqlc`, `gorm`) — alternatif menulis SQL manual dari file 18, masing-masing dengan trade-off sendiri.
- **Framework web** (`chi`, `gin`, `echo`) — kalau kebutuhan routing/middleware sudah melampaui apa yang nyaman ditangani stdlib `net/http`.
- **Testing lanjutan**: fuzzing (`go test -fuzz`), integration test dengan container sungguhan (`testcontainers-go`).

Selamat sudah menyelesaikan modul ini dari competitive programming sampai backend engineering. Kembali ke [[Home]] untuk melihat peta lengkap modul, atau ke [[15-pengantar-backend-engineering]] kalau ingin mengulang dari awal bagian backend.
