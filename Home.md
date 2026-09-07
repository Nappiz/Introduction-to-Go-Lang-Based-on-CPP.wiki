# Golang: dari Competitive Programming sampai Backend Engineering

Modul ini dibuat khusus untuk kamu yang **sudah terbiasa competitive programming dengan C++** dan ingin menguasai **Go (Golang)** secara menyeluruh — mulai dari sintaks dasar dan CP (file 01-14), lalu berlanjut ke **backend engineering** sungguhan (file 15-27): HTTP server, database, concurrency dengan goroutine/channel, autentikasi, testing, sampai proyek nyata yang siap di-deploy.

Modul ini dijelaskan dengan selalu membandingkan ke C++ (dan, di bagian backend, ke pola arsitektur yang mungkin sudah kamu kenal dari bahasa lain) supaya otakmu tidak perlu di-reset, cukup di-mapping.

## Kenapa modul ini beda dari tutorial Go lainnya

Bagian pertama (file 01-14) sengaja sempit dan tajam: **bagian-bagian Go yang kamu pakai saat solve problem di Codeforces, AtCoder, LeetCode, atau OJ lain** — bukan goroutine/channel (belum relevan di tahap itu), tapi kenapa `fmt.Scan` lambat, kenapa `append` bisa jadi bug, kenapa `int` overflow silent.

Begitu fondasi bahasanya kuat dan kamu sudah bisa CP dengan Go, modul **berlanjut** (bukan berhenti) ke bagian kedua: backend engineering sungguhan. Di sinilah goroutine, channel, `sync.Mutex`, race condition, HTTP server, database, dan autentikasi dibahas mendalam — topik yang **sengaja ditunda**, bukan dihindari, supaya kamu belajar dengan fondasi bahasa yang sudah solid lebih dulu.

Semua contoh kode di modul ini **sudah dijalankan dan diverifikasi** menggunakan Go 1.25 sebelum ditulis di sini (termasuk dengan `-race` untuk semua contoh concurrency). Kalau ada perilaku yang "aneh" atau counter-intuitive, itu memang perilaku asli Go, bukan typo.

## Prasyarat

- Kamu sudah biasa CP dengan C++: paham array, pointer/reference, STL (`vector`, `map`, `set`, `priority_queue`), rekursi, dan algoritma dasar (sorting, searching, graph traversal, DP).
- Belum pernah menulis Go sama sekali — modul ini mulai dari nol untuk sisi bahasanya.
- Go sudah terinstall (dibahas di [01](01-pengantar-dan-setup)) — kalau belum, tidak masalah, langkah instalasi ada di sana.
- Untuk bagian backend (file 15 ke atas): tidak perlu pengalaman backend sebelumnya di bahasa apapun — konsepnya dijelaskan dari nol, hanya mengasumsikan kamu sudah menyelesaikan bagian CP (atau setidaknya nyaman dengan sintaks dasar Go).

## Bagian 1: Competitive Programming (file 01-14)

Modul ini didesain untuk dibaca **berurutan dari atas ke bawah**. Tiap file mengasumsikan kamu sudah paham isi file sebelumnya.

| # | File | Isi | Kenapa penting untuk CP |
|---|------|-----|--------------------------|
| 1 | [[01-pengantar-dan-setup]] | Filosofi Go, instalasi, cara run/build, workflow tanpa IDE berat | Supaya kamu bisa langsung eksekusi tiap contoh kode di modul ini |
| 2 | [[02-dasar-bahasa-go]] | Variabel, tipe data, konstanta, operator, konversi tipe, overflow | Fondasi sintaks — mapping langsung dari C++ |
| 3 | [[03-struktur-kontrol]] | if/else, for (pengganti while & do-while), switch | Go cuma punya satu keyword loop (`for`), harus tahu 4 bentuknya |
| 4 | [[04-function-dan-closure]] | Fungsi, multiple return, variadic, closure, defer/panic/recover, rekursi | Rekursi & DP butuh pemahaman functions yang solid |
| 5 | [[05-array-dan-slice]] | Array vs slice, `append`, aliasing, slice 2D | **Sumber bug nomor 1** kalau pindah dari C++, wajib paham betul |
| 6 | [[06-map-dan-set]] | `map` (pengganti `std::map`/`unordered_map`), pola `set` | Perilakunya beda dari `std::map::operator[]`, ada jebakan |
| 7 | [[07-string-rune-byte]] | String immutable, byte vs rune, `strings`, `strconv` | String di Go bukan array of char yang bisa diubah langsung |
| 8 | [[08-struct-pointer-interface-generics]] | Struct (pengganti `struct`/`class`), pointer receiver, `any`, generics | Untuk bikin struct data (Edge, Point, dll) dan struktur generik |
| 9 | [[09-fast-io]] | Kenapa `fmt.Scan` lambat, fast I/O, template siap pakai | **Wajib**, kalau tidak — TLE karena I/O bukan karena algoritma |
| 10 | [[10-package-standar-untuk-cp]] | `sort`, `slices`, `math`, `math/bits`, `math/big`, `container/heap` | Pengganti header C++ (`<algorithm>`, `<cmath>`, dll) |
| 11 | [[11-pola-algoritma-competitive-programming]] | DSU, BFS/DFS, binary search, two pointer, prefix sum, DP, Dijkstra, modpow, nCr | Template algoritma siap pakai versi Go |
| 12 | [[12-perangkap-cpp-ke-go-cheatsheet]] | Daftar jebakan umum yang bikin WA/RE/TLE | Baca ini **sebelum** contest pertamamu di Go |
| 13 | [[13-latihan-soal-easy-medium]] | 8 soal (4 easy + 4 medium) dengan solusi Go lengkap | Latihan penerapan semua materi di atas |
| 14 | [[14-referensi-cepat-cpp-vs-go]] | Cheat sheet tabel C++ vs Go | Buka ini saat contest sebagai "kamus" cepat |

Plus [template.go](https://github.com/Nappiz/Introduction-to-Go-Lang-Based-on-CPP/blob/main/template.go) — starter file siap copy-paste untuk tiap soal baru.

### Cara pakai bagian ini

1. Baca urut dari file 01 sampai 12 sambil **benar-benar mengetik ulang dan menjalankan** contoh kodenya. Jangan hanya dibaca — CP itu skill motorik juga, bukan cuma teori.
2. Setelah file 12, kerjakan soal-soal di file 13 **tanpa lihat solusi dulu**. Baru cocokkan.
3. Simpan file 14 (cheat sheet) dan template untuk dipakai selama contest sungguhan.
4. Kalau di tengah soal kamu lupa syntax tertentu, langsung lompat ke file 14 — tidak perlu baca ulang dari awal.

### Target akhir Bagian 1

Setelah menyelesaikan file 01-14, kamu ditargetkan bisa:
- Menulis solusi Go dari nol untuk soal **easy** (implementasi, greedy simpel, array/string manipulation) tanpa harus mencontek syntax.
- Menulis solusi Go untuk soal **medium** (graph BFS/DFS, DP 1D/2D, binary search, two pointer, sorting dengan comparator custom) dengan bantuan cheat sheet.
- Menghindari jebakan-jebakan khas (integer overflow silent, slice aliasing, I/O lambat, map nil panic) yang paling sering membuat programmer C++ frustrasi saat pindah ke Go.

## Bagian 2: Backend Engineering (file 15-27)

Setelah bisa bahasanya dan bisa CP dengan Go, bagian ini membawa kamu ke domain yang jauh lebih luas: membangun servis backend nyata. Fokusnya bukan lagi "solve soal secepat mungkin", tapi "bangun sistem yang melayani banyak request bersamaan, menyimpan data secara persisten, aman, dan bisa dijalankan terus-menerus". Concurrency (goroutine, channel, race condition) jadi materi inti di sini — topik yang sengaja dilewati di Bagian 1.

Seluruh bagian ini membangun **satu proyek yang sama** secara bertahap: Task Manager API, lengkap dengan fitur yang butuh concurrency secara alami (pengecekan link secara konkuren).

| # | File | Isi | Kenapa penting untuk backend |
|---|------|-----|-------------------------------|
| 15 | [[15-pengantar-backend-engineering]] | Mindset shift dari CP ke backend, ekosistem Go, peta modul | Menyamakan model mental sebelum masuk implementasi |
| 16 | [[16-http-server-dan-routing]] | `net/http`, `ServeMux` (Go 1.22+), JSON encode/decode | Fondasi mutlak semua backend web |
| 17 | [[17-arsitektur-layer-middleware-context]] | Handler/Service/Repository, middleware, dependency injection, `context.Context` | Supaya kode tidak jadi satu file raksasa tak terawat |
| 18 | [[18-database-dan-persistence]] | `database/sql`, `pgx`, transaksi, migration, connection pool, N+1 | Data harus persisten — inti hampir semua backend |
| 19 | [[19-goroutine-dan-channel]] | Goroutine, channel, `select` — dasar semua concurrency di Go | **Materi inti** yang sengaja tidak dibahas di Bagian 1 |
| 20 | [[20-sync-primitives-dan-race-condition]] | `sync.Mutex`/`RWMutex`/`Once`, `atomic`, race condition, `-race` | Shared state + concurrency = sumber bug paling berbahaya |
| 21 | [[21-pola-concurrency-backend]] | Worker pool, pipeline, fan-in, graceful shutdown, rate limiting | Pola concurrency yang dipakai di backend produksi |
| 22 | [[22-error-handling-logging-konfigurasi]] | Custom error type, `log/slog`, konfigurasi tervalidasi | Observability dan robustness |
| 23 | [[23-autentikasi-dan-otorisasi]] | `bcrypt`, JWT, middleware auth, RBAC | Hampir semua backend butuh ini |
| 24 | [[24-testing-di-go]] | Unit test, table-driven test, `httptest`, mocking, `-race` di test | Backend butuh test otomatis, bukan "submit ke judge" |
| 25 | [[25-proyek-capstone-backend]] | Task Manager API lengkap, semua materi digabung, termasuk cerita 2 bug nyata yang ditemukan & diperbaiki | Latihan integrasi menyeluruh |
| 26 | [[26-latihan-soal-backend-dan-concurrency]] | 8 soal backend & concurrency (deadlock, race condition, rate limiter, dll) dengan solusi | Latihan penerapan, termasuk memperbaiki bug concurrency |
| 27 | [[27-referensi-cepat-backend-dan-deployment]] | Cheat sheet backend, build binary, Docker dasar, health check | Persiapan sebelum kode dijalankan orang lain |

### Target akhir Bagian 2

Setelah menyelesaikan file 15-27, kamu ditargetkan bisa:
- Membangun REST API dari nol dengan Go standard library: routing, JSON, validasi, database.
- Mendesain kode backend berlapis (handler/service/repository), bukan satu file besar.
- Menulis kode concurrent yang **benar** — paham goroutine, channel, `sync`, dan bagaimana mendeteksi race condition lewat race detector sebelum jadi bug produksi.
- Menerapkan pola concurrency backend: worker pool, pipeline, graceful shutdown, rate limiting.
- Mengamankan API dengan autentikasi (`bcrypt` + JWT) dan middleware otorisasi.
- Menulis test otomatis, termasuk yang memverifikasi tidak ada race condition.
- Tahu langkah dasar supaya servis Go kamu siap dijalankan di server/container sungguhan.

## Target akhir keseluruhan modul

Tahu ke mana harus mencari kalau butuh fitur yang belum dibahas di modul ini (dokumentasi resmi `pkg.go.dev`), dan punya fondasi untuk terus belajar topik lanjutan (gRPC, message queue, observability, dsb — disebutkan di penutup file 27).

Selamat belajar. Mulai dari [[01-pengantar-dan-setup]] kalau kamu benar-benar baru di Go, atau langsung ke [[15-pengantar-backend-engineering]] kalau kamu sudah menguasai bagian CP dan siap lanjut ke backend.