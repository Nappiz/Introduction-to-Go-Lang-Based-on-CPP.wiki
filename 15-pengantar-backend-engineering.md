# 15. Pengantar Backend Engineering dengan Go

Kamu sudah menyelesaikan (atau setidaknya sudah baca) file 01-14: paham sintaks dasar Go, struktur kontrol, function, closure, slice, map, string, struct/pointer/interface/generics, fast I/O, package standar, pola algoritma, dan sudah latihan soal easy-medium. Itu artinya kamu **sudah bisa berpikir dalam Go**, bukan cuma menerjemahkan C++ kata per kata.

Mulai file ini, arah modul berbelok. Bukan lagi "bagaimana solve soal secepat mungkin dalam waktu terbatas", tapi "bagaimana membangun sistem yang melayani banyak orang, berjalan terus-menerus, dan tidak boleh jatuh begitu saja". Ini dunia **backend engineering**, dan Go punya tempat khusus di sana — bukan kebetulan, karena Go memang awalnya dirancang Google untuk masalah backend/infrastructure skala besar; kompetisi programming cuma "efek samping" dari bahasa yang ringkas dan cepat.

## 15.1 Dari competitive programming ke backend — pergeseran mindset

Sebelum masuk kode, penting menyamakan model mental dulu. Beberapa asumsi yang otomatis benar di CP **tidak berlaku lagi** di backend:

| Aspek | Competitive Programming | Backend Engineering |
|-------|--------------------------|----------------------|
| Umur program | Hidup beberapa detik, jalan sekali, lalu exit | Hidup terus-menerus (bisa berbulan-bulan tanpa restart) |
| Sumber input | Sudah didefinisikan soal, formatnya pasti valid | Dari user/client di luar, **harus dianggap tidak bisa dipercaya** |
| Concurrency | Umumnya tidak relevan, 1 "thread" logika sudah cukup | **Wajib** — banyak request datang bersamaan, harus dilayani tanpa saling mengganggu |
| State | Di memori, hilang begitu program exit, tidak masalah | Harus persisten (database), harus bertahan lintas restart/crash |
| Ukuran "benar" | Binary — Accepted atau tidak, dicek judge otomatis | Bertingkat — bug bisa lolos review dan baru ketahuan di production |
| Fokus optimasi | Big-O dan constant factor, deadline strict per soal | Latency (p50/p95/p99), throughput, biaya resource jangka panjang |
| Error handling | Asumsikan input sesuai batasan soal | Wajib antisipasi semua jalur gagal: network timeout, DB down, input jahat/salah format |
| Kolaborasi | Solo per kontestan | Kerja tim — kode dibaca, direview, dan diubah orang lain terus-menerus |

Poin yang paling menentukan arah modul ini adalah baris **concurrency**. Bagian CP (file 01-14) sengaja tidak membahas goroutine/channel karena memang tidak relevan untuk soal CP biasa — itu bukan kelalaian, itu keputusan sadar supaya fokus belajar sintaks dasar tidak terpecah. Di backend, kebalikannya: begitu server kamu menerima lebih dari satu request bersamaan (yang terjadi sejak detik pertama server itu online), goroutine dan channel jadi alat yang **selalu** kamu pegang, bukan fitur eksotis.

## 15.2 Kenapa Go untuk backend — trade-off yang jujur

Sama seperti file 01 jujur soal trade-off Go untuk CP, bagian ini jujur soal trade-off Go untuk backend.

**Kelebihan Go untuk backend:**
- **Model concurrency goroutine + channel** ringan dan mudah dipahami dibanding thread OS mentah (yang berat, satu thread OS bisa makan ~1 MB stack) atau model `async/await` yang di banyak bahasa lain "mewarnai" seluruh call stack fungsi (function jadi harus `async` semua sampai ke atas). Goroutine dimulai dengan stack sekecil ~2 KB dan bisa tumbuh — kamu bisa punya puluhan ribu goroutine hidup bersamaan tanpa masalah berarti.
- **Compile ke satu binary statis.** Tidak perlu runtime terpisah (beda dari JVM/Node/Python yang butuh runtime terinstall di server). Deploy jadi sesederhana copy satu file binary (dibahas lebih lanjut di file 27).
- **Standard library sudah sangat lengkap untuk backend**: `net/http` untuk web server, `database/sql` untuk database, `encoding/json` untuk JSON, `log/slog` untuk logging terstruktur — semuanya bawaan, tidak perlu dependency eksternal untuk mulai.
- **Garbage collector dengan pause time yang sangat rendah**, dirancang khusus untuk servis yang butuh latency rendah dan konsisten (bukan throughput maksimal seperti GC beberapa bahasa lain).
- **Startup time cepat** dan penggunaan memori rendah per instance, cocok untuk lingkungan container/Kubernetes di mana banyak instance kecil dijalankan.
- Faktanya, Go dipakai secara luas untuk infrastruktur backend: Docker dan Kubernetes ditulis dalam Go, dan perusahaan seperti Cloudflare menyebut Go menangani lebih dari 20% infrastruktur edge mereka ([Netguru, "19 major companies that use Golang in production"](https://www.netguru.com/blog/companies-that-use-golang)). Riset JetBrains 2025 mencatat sekitar 75% kasus pakai Go adalah untuk servis API/RPC ([Codewave, mengutip JetBrains Research 2025](https://codewave.com/feeds/blog/golang-web-development-company)).

**Kekurangan Go untuk backend (harus kamu terima):**
- **Ekosistem framework web tidak "penuh baterai"** seperti Rails/Django/Spring/Laravel. Filosofi komunitas Go cenderung "compose dari stdlib + library kecil", bukan satu framework raksasa yang mengatur semuanya. Ini bagus untuk kontrol dan performa, tapi artinya kamu (atau modul ini) harus merakit sendiri hal-hal yang di framework lain sudah "included".
- **Tidak ada ORM matang setara** Entity Framework (.NET) atau Hibernate (Java). Ada `gorm`, `sqlx`, `ent`, dsb, tapi budaya Go condong ke arah menulis SQL secara lebih eksplisit (dibahas di file 18).
- **Generics** (sejak Go 1.18) masih relatif baru dipakai luas — banyak library populer dan pola desain lama ditulis sebelum era generics dan belum sepenuhnya "generics-native".
- **Tidak ada exception** — konsisten dengan yang sudah kamu pelajari di modul CP (file 04.7), tapi di backend, disiplin cek `error` di **setiap** pemanggilan fungsi yang bisa gagal jadi jauh lebih kritis (bukan lagi cuma soal gaya, tapi soal mencegah bug produksi).

**Kesimpulan jujur:** Go adalah pilihan yang sangat solid untuk backend, terutama untuk servis API/RPC, sistem terdistribusi, dan tools infrastruktur — domain yang justru paling sering kamu temui sebagai backend engineer. Yang membuat orang frustrasi biasanya karena mengharapkan Go "menyediakan semuanya" seperti framework besar di bahasa lain, padahal filosofinya memang merakit dari komponen kecil yang eksplisit.

## 15.3 Apa yang tetap kepakai dari modul CP (dan apa yang baru)

Kabar baiknya: **kamu tidak mulai dari nol**. Backend engineering di Go tidak mengganti bahasa — dia menambah *domain* baru di atas bahasa yang sama persis. Semua ini dari modul CP tetap dipakai 1:1, tidak berubah:

- Sintaks dasar, tipe data, operator (file 02)
- Struktur kontrol — `if`, `for`, `switch` (file 03)
- Function, multiple return, variadic, closure, `defer`/`panic`/`recover` (file 04) — `defer` bahkan jadi **lebih** penting di backend (menutup koneksi DB, unlock mutex, dsb)
- Array, slice, mekanisme `append` dan aliasing (file 05)
- Map (file 06) — dipakai terus untuk cache in-memory, lookup table, dsb
- String, rune, byte (file 07) — parsing request, validasi input
- Struct, pointer receiver, interface, generics (file 08) — jadi tulang punggung desain layer backend (dibahas file 17)
- Package standar seperti `sort`, `strconv`, `time` (file 10)

Modul ini **mengasumsikan** kamu sudah nyaman dengan semua itu. Kalau di tengah jalan ketemu istilah yang lupa (misalnya "kenapa pointer receiver dipakai di sini"), lompat balik ke file terkait — modul ini tidak akan mengulang dasar-dasar tersebut dari nol.

Yang **benar-benar baru** dan jadi fokus modul ini:

| Topik baru | Kenapa tidak muncul di modul CP |
|------------|-----------------------------------|
| HTTP server, routing, JSON request/response | CP tidak pernah butuh menerima request dari network |
| Arsitektur layer, middleware, `context.Context` | CP tidak punya konsep "banyak lapisan kode" atau "request lifecycle" |
| Database (`database/sql`, transaksi, migration) | CP tidak butuh state yang persisten antar eksekusi |
| **Goroutine, channel, `select`** | CP tidak punya "banyak client bersamaan" yang butuh dilayani konkuren |
| **`sync.Mutex`, race condition, `-race`** | CP tidak punya shared state yang diakses banyak "worker" sekaligus |
| Pola concurrency (worker pool, pipeline, graceful shutdown) | Ini pola yang hanya muncul kalau program hidup lama dan melayani banyak request |
| Logging terstruktur, konfigurasi, validasi | CP tidak butuh observability — kalau salah, tinggal lihat WA di judge |
| Autentikasi (password hashing, JWT) | CP tidak punya konsep "user login" |
| Testing (`testing`, `httptest`, mocking) | CP "test"-nya cukup submit ke judge; backend butuh test yang jalan lokal & otomatis |
| Deployment dasar (build binary, container, health check) | CP tidak pernah di-deploy, backend harus jalan di server orang lain |

## 15.4 Ekosistem Go untuk backend — peta package

Supaya tidak bingung saat nanti browsing tutorial lain (yang mungkin pakai pilihan berbeda), berikut peta kebutuhan backend umum dan opsinya di Go:

| Kebutuhan | Standard library | Populer di luar stdlib | Pilihan modul ini |
|-----------|-------------------|--------------------------|---------------------|
| HTTP server & routing | `net/http` (+ `ServeMux` sejak Go 1.22 sudah mendukung method & path wildcard) | `chi`, `gin`, `echo`, `fiber` | **stdlib** (`net/http`) |
| Encoding data | `encoding/json` | `jsoniter` (lebih cepat, API mirip) | **stdlib** |
| Akses database | `database/sql` (interface generik) | `pgx` (driver native Postgres, lebih cepat), `gorm`/`sqlx`/`ent` (ORM/helper) | **stdlib `database/sql` + driver `pgx`** |
| Logging terstruktur | `log/slog` (sejak Go 1.21) | `zap`, `zerolog` (lebih cepat lagi, tapi `slog` sudah cukup untuk hampir semua kasus) | **stdlib** (`log/slog`) |
| Konfigurasi | `os.Getenv`, `flag` | `viper` | **stdlib** |
| Validasi struct | manual | `go-playground/validator` | manual (biar paham cara kerjanya) + disebut alternatifnya |
| Testing | `testing`, `net/http/httptest` | `testify` (assertion lebih ringkas) | **stdlib** |
| Concurrency helper | `sync`, `context`, `golang.org/x/sync/errgroup` | — | **stdlib** + `errgroup` (quasi-stdlib, dirawat tim Go) |

Modul ini sengaja konsisten memakai **standard library sebagai tulang punggung**, dengan alasan:
1. Supaya kamu paham fundamental-nya dulu — begitu paham cara kerja `net/http` polos, belajar `gin`/`echo` jadi cuma soal API baru, bukan konsep baru.
2. `net/http` sejak Go 1.22 sudah jauh lebih mampu dari sebelumnya (method routing dan path wildcard seperti `GET /users/{id}` bawaan, tanpa perlu router eksternal — lihat [proposal enhanced ServeMux routing](https://github.com/golang/go/issues/61410) dan [penjelasan detailnya](https://eli.thegreenplace.net/2023/better-http-server-routing-in-go-122)), jadi untuk API berukuran sedang-kecil, stdlib **cukup** — framework eksternal tetap valid pilihan untuk kebutuhan lanjutan, dan akan disebut sebagai catatan di file terkait.
3. Untuk driver database, `pgx` disebut secara eksplisit karena `lib/pq` (driver Postgres populer lama) sudah dalam status maintenance mode dan pemeliharanya sendiri merekomendasikan pindah ke `pgx` ([diskusi migrasi CockroachDB](https://github.com/cockroachdb/docs/issues/7185), [catatan GitLab](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/49135)).

Framework/library di luar stdlib akan **disebutkan** sebagai referensi di setiap file yang relevan (supaya kamu tidak asing kalau bertemu di kode orang lain), tapi implementasi utama tetap pakai stdlib.

## 15.5 Proyek yang dibangun sepanjang modul ini

Modul ini tidak mengajarkan konsep secara lepas-lepas — setiap file menambah lapisan baru ke **satu proyek yang sama**, sebuah **Task Manager API**: servis backend untuk mengelola daftar tugas (task) milik banyak pengguna, lengkap dengan fitur yang butuh concurrency secara alami (pengecekan link/URL yang dilampirkan ke suatu task, dijalankan konkuren untuk banyak task sekaligus).

Progres pembangunannya:

| File | Yang ditambahkan ke proyek |
|------|------------------------------|
| 16 | Server HTTP pertama, endpoint CRUD task (disimpan di memori dulu) |
| 17 | Dirombak jadi berlapis (handler/service/repository), middleware, `context.Context` |
| 18 | Penyimpanan memori diganti database sungguhan (SQL, transaksi, migration) |
| 19-21 | Ditambah fitur **URL health checker**: setiap task boleh punya link, dan sistem mengecek status link-link itu **secara konkuren** (goroutine, channel, worker pool, rate limiting, graceful shutdown) |
| 22 | Logging terstruktur dan konfigurasi dirapikan di seluruh proyek |
| 23 | Ditambah autentikasi — user harus login, tiap user hanya bisa lihat/ubah task miliknya |
| 24 | Ditulis test untuk tiap layer |
| 25 | Semua digabung jadi satu proyek utuh, siap jalan end-to-end |

Dengan pola ini, saat sampai di file 25 kamu tidak cuma punya "kumpulan contoh terpisah" — kamu sudah **membangun** satu servis backend nyata dari nol, potongan demi potongan, dan paham *kenapa* tiap potongan itu ada.

## 15.6 Dari single file ke Go module

Di modul CP, kamu tidak pernah butuh `go.mod` (file 01.5) — satu file `.go` sudah cukup karena online judge memperlakukan submission sebagai file tunggal. Backend berbeda: proyek akan punya banyak file, banyak folder, dan kadang dependency dari luar (misalnya driver database). Untuk itu Go butuh **module**.

Bikin module baru:

```powershell
mkdir taskapi
cd taskapi
go mod init taskapi
```

Ini menghasilkan file `go.mod`:

```
module taskapi

go 1.25
```

- `module taskapi` — nama module (kalau nanti akan di-push ke GitHub, biasanya diisi path repo, misal `github.com/namamu/taskapi` — tapi untuk belajar lokal, nama sederhana seperti `taskapi` sudah valid).
- `go 1.25` — versi minimum Go yang dibutuhkan, otomatis diisi sesuai versi Go yang kamu pakai saat `go mod init`.

Struktur folder yang dipakai konsisten sepanjang modul ini (konvensi umum komunitas Go, bukan aturan compiler):

```
taskapi/
├── go.mod
├── cmd/
│   └── api/
│       └── main.go        <- entry point, isinya sedikit (setup & wiring saja)
└── internal/
    └── ...                <- kode aplikasi sesungguhnya
```

- `cmd/api/main.go` — titik masuk program. Isinya sengaja diminimalkan: baca konfigurasi, siapkan dependency (koneksi DB, dll), lalu jalankan server.
- `internal/` — folder khusus: Go **mencegah** package apapun di dalam `internal/` diimpor dari luar module ini. Ini cara Go menegakkan encapsulation di level project — cocok untuk kode aplikasi yang tidak dimaksudkan jadi library publik.

Menjalankan program dengan struktur ini:

```powershell
go run ./cmd/api
```

(bukan lagi `go run main.go` seperti di CP — sekarang kamu jalankan lewat **path package**, bukan nama file, karena satu package bisa terdiri dari beberapa file).

Detail lengkap struktur ini, termasuk isi `internal/` dipecah jadi apa, dibahas mulai file 17.

## 15.7 Prasyarat sebelum lanjut

Sebelum masuk file 16, pastikan kamu nyaman dengan (kalau ragu, review filenya sebentar):
- Struct, pointer receiver vs value receiver, dan interface (file 08.1-08.5) — dasar dari desain layer backend.
- `defer` dan kapan dieksekusi (file 04.6) — dipakai terus untuk cleanup (`Close()`, `Unlock()`, dll).
- Multiple return value dan idiom `if err != nil` (file 04.2) — pola inti error handling Go yang akan dipakai di **hampir setiap baris** kode backend.
- Slice dan map (file 05, 06) — struktur data utama untuk representasi data di memori sebelum masuk file 18.

## 15.8 Learning path file 16-27

| # | File | Isi | Kenapa penting untuk backend |
|---|------|-----|-------------------------------|
| 16 | [[16-http-server-dan-routing]] | `net/http`, `ServeMux`, JSON encode/decode, request/response | Fondasi mutlak — semua backend web mulai dari sini |
| 17 | [[17-arsitektur-layer-middleware-context]] | Layered architecture, middleware, dependency injection, `context.Context` | Supaya kode tidak jadi satu file raksasa yang tidak terawat |
| 18 | [[18-database-dan-persistence]] | `database/sql`, `pgx`, transaksi, migration, connection pool, masalah N+1 | Data harus persisten — inti dari hampir semua backend |
| 19 | [[19-goroutine-dan-channel]] | Goroutine, channel, `select`, mental model dari sequential ke concurrent | **Materi inti** — dasar semua concurrency di Go |
| 20 | [[20-sync-primitives-dan-race-condition]] | `sync.Mutex`/`RWMutex`/`WaitGroup`/`Once`, `atomic`, race condition, `-race` | Wajib, karena shared state + concurrency = sumber bug paling berbahaya |
| 21 | [[21-pola-concurrency-backend]] | Worker pool, fan-in/fan-out, pipeline, context cancellation, graceful shutdown, rate limiting | Pola concurrency yang benar-benar dipakai di backend produksi |
| 22 | [[22-error-handling-logging-konfigurasi]] | Error wrapping, `log/slog`, konfigurasi, validasi input | Observability dan robustness |
| 23 | [[23-autentikasi-dan-otorisasi]] | Hashing password (`bcrypt`), JWT, middleware auth, otorisasi dasar | Hampir semua backend butuh ini |
| 24 | [[24-testing-di-go]] | Unit test, table-driven test, `httptest`, mocking lewat interface, test dengan `-race` | Backend butuh test otomatis, bukan "submit ke judge" |
| 25 | [[25-proyek-capstone-backend]] | Proyek Task Manager API lengkap, semua materi digabung | Latihan integrasi menyeluruh |
| 26 | [[26-latihan-soal-backend-dan-concurrency]] | 8 soal backend & concurrency dengan solusi Go lengkap | Latihan penerapan, termasuk deadlock/race yang harus diperbaiki |
| 27 | [[27-referensi-cepat-backend-dan-deployment]] | Cheat sheet backend, build binary, Docker dasar, graceful shutdown, health check | Kamu kerja adalah persiapan sebelum kode kamu benar-benar dijalankan orang lain |

## 15.9 Target akhir modul backend

Setelah menyelesaikan modul ini (15-27), kamu ditargetkan bisa:
- Membangun REST API dari nol dengan Go standard library: routing, JSON, validasi, database, tanpa bergantung pada framework.
- Mendesain kode backend yang terstruktur dalam layer (handler/service/repository), bukan satu file besar tak terorganisir.
- Menulis kode concurrent yang **benar** — paham kapan butuh goroutine, bagaimana berkomunikasi lewat channel, bagaimana melindungi shared state dengan `sync`, dan bagaimana mendeteksi race condition sebelum jadi bug produksi.
- Menerapkan pola concurrency backend yang umum: worker pool untuk batasi paralelisme, pipeline untuk memproses data bertahap, graceful shutdown supaya tidak memutus request yang sedang berjalan, dan rate limiting untuk melindungi resource.
- Mengamankan API dengan autentikasi dasar (hashing password, JWT) dan middleware otorisasi.
- Menulis test otomatis untuk kode backend, termasuk test yang memverifikasi tidak ada race condition.
- Tahu langkah dasar supaya servis Go kamu siap dijalankan di server/container sungguhan.

Modul ini akan tetap dengan gaya yang sama seperti modul CP: **semua contoh kode dijalankan dan diverifikasi** sebelum ditulis di sini (untuk bagian yang butuh database sungguhan, akan disebutkan eksplisit alat apa yang dipakai untuk verifikasi, misalnya SQLite sebagai pengganti Postgres saat menjalankan demo lokal tanpa server database eksternal).

Selamat lanjut ke fase baru. Mulai dari [[16-http-server-dan-routing]].
