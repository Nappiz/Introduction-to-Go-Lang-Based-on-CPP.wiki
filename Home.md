# Golang untuk Competitive Programming (dari C++)

Modul ini dibuat khusus untuk kamu yang **sudah terbiasa competitive programming dengan C++** dan ingin bisa menggunakan **Go (Golang)** untuk mengerjakan soal-soal CP, minimal level **easy** dan **medium**.

Modul ini **tidak** mengajarkan Go dari sudut pandang "software engineering umum" (web server, goroutine untuk concurrency, dsb). Fokusnya sempit dan tajam: **bagian-bagian Go yang kamu pakai saat solve problem di Codeforces, AtCoder, LeetCode, atau OJ lain**, dijelaskan dengan selalu membandingkan ke C++ supaya otakmu yang sudah punya "mental model" C++ tidak perlu di-reset, cukup di-mapping.

## Kenapa modul ini beda dari tutorial Go lainnya

Kebanyakan tutorial Go mengajarkan hal-hal yang tidak relevan untuk CP (goroutine, channel, error handling ala production code, project structure, dsb) dan tidak membahas hal-hal yang justru krusial untuk CP (kenapa `fmt.Scan` lambat, kenapa `append` bisa jadi bug, kenapa `int` overflow silent). Modul ini disusun terbalik: **mulai dari kebutuhan CP, baru masuk ke fitur bahasanya.**

Semua contoh kode di modul ini **sudah dijalankan dan diverifikasi** menggunakan Go 1.25 sebelum ditulis di sini. Kalau ada perilaku yang "aneh" atau counter-intuitive dari sudut pandang C++, itu memang perilaku asli Go, bukan typo.

## Prasyarat

- Kamu sudah biasa CP dengan C++: paham array, pointer/reference, STL (`vector`, `map`, `set`, `priority_queue`), rekursi, dan algoritma dasar (sorting, searching, graph traversal, DP).
- Belum pernah menulis Go sama sekali — modul ini mulai dari nol untuk sisi bahasanya.
- Go sudah terinstall (dibahas di [01](01-pengantar-dan-setup.md)) — kalau belum, tidak masalah, langkah instalasi ada di sana.

## Learning path (urutan baca yang disarankan)

Modul ini didesain untuk dibaca **berurutan dari atas ke bawah**. Tiap file mengasumsikan kamu sudah paham isi file sebelumnya.

| # | File | Isi | Kenapa penting untuk CP |
|---|------|-----|--------------------------|
| 1 | [01-pengantar-dan-setup.md](01-pengantar-dan-setup.md) | Filosofi Go, instalasi, cara run/build, workflow tanpa IDE berat | Supaya kamu bisa langsung eksekusi tiap contoh kode di modul ini |
| 2 | [02-dasar-bahasa-go.md](02-dasar-bahasa-go.md) | Variabel, tipe data, konstanta, operator, konversi tipe, overflow | Fondasi sintaks — mapping langsung dari C++ |
| 3 | [03-struktur-kontrol.md](03-struktur-kontrol.md) | if/else, for (pengganti while & do-while), switch | Go cuma punya satu keyword loop (`for`), harus tahu 4 bentuknya |
| 4 | [04-function-dan-closure.md](04-function-dan-closure.md) | Fungsi, multiple return, variadic, closure, defer/panic/recover, rekursi | Rekursi & DP butuh pemahaman functions yang solid |
| 5 | [05-array-dan-slice.md](05-array-dan-slice.md) | Array vs slice, `append`, aliasing, slice 2D | **Sumber bug nomor 1** kalau pindah dari C++, wajib paham betul |
| 6 | [06-map-dan-set.md](06-map-dan-set.md) | `map` (pengganti `std::map`/`unordered_map`), pola `set` | Perilakunya beda dari `std::map::operator[]`, ada jebakan |
| 7 | [07-string-rune-byte.md](07-string-rune-byte.md) | String immutable, byte vs rune, `strings`, `strconv` | String di Go bukan array of char yang bisa diubah langsung |
| 8 | [08-struct-pointer-interface-generics.md](08-struct-pointer-interface-generics.md) | Struct (pengganti `struct`/`class`), pointer receiver, `any`, generics | Untuk bikin struct data (Edge, Point, dll) dan struktur generik |
| 9 | [09-fast-io.md](09-fast-io.md) | Kenapa `fmt.Scan` lambat, fast I/O, template siap pakai | **Wajib**, kalau tidak — TLE karena I/O bukan karena algoritma |
| 10 | [10-package-standar-untuk-cp.md](10-package-standar-untuk-cp.md) | `sort`, `slices`, `math`, `math/bits`, `math/big`, `container/heap` | Pengganti header C++ (`<algorithm>`, `<cmath>`, dll) |
| 11 | [11-pola-algoritma-competitive-programming.md](11-pola-algoritma-competitive-programming.md) | DSU, BFS/DFS, binary search, two pointer, prefix sum, DP, Dijkstra, modpow, nCr | Template algoritma siap pakai versi Go |
| 12 | [12-perangkap-cpp-ke-go-cheatsheet.md](12-perangkap-cpp-ke-go-cheatsheet.md) | Daftar jebakan umum yang bikin WA/RE/TLE | Baca ini **sebelum** contest pertamamu di Go |
| 13 | [13-latihan-soal-easy-medium.md](13-latihan-soal-easy-medium.md) | 8 soal (4 easy + 4 medium) dengan solusi Go lengkap | Latihan penerapan semua materi di atas |
| 14 | [14-referensi-cepat-cpp-vs-go.md](14-referensi-cepat-cpp-vs-go.md) | Cheat sheet tabel C++ vs Go | Buka ini saat contest sebagai "kamus" cepat |

Plus [template.go](template.go) — starter file siap copy-paste untuk tiap soal baru.

## Cara pakai modul ini

1. Baca urut dari file 01 sampai 12 sambil **benar-benar mengetik ulang dan menjalankan** contoh kodenya. Jangan hanya dibaca — CP itu skill motorik juga, bukan cuma teori.
2. Setelah file 12, kerjakan soal-soal di file 13 **tanpa lihat solusi dulu**. Baru cocokkan.
3. Simpan file 14 (cheat sheet) dan `template.go` untuk dipakai selama contest sungguhan.
4. Kalau di tengah soal kamu lupa syntax tertentu, langsung lompat ke file 14 — tidak perlu baca ulang dari awal.

## Target akhir

Setelah menyelesaikan modul ini, kamu ditargetkan bisa:
- Menulis solusi Go dari nol untuk soal **easy** (implementasi, greedy simpel, array/string manipulation) tanpa harus mencontek syntax.
- Menulis solusi Go untuk soal **medium** (graph BFS/DFS, DP 1D/2D, binary search, two pointer, sorting dengan comparator custom) dengan bantuan cheat sheet.
- Menghindari jebakan-jebakan khas (integer overflow silent, slice aliasing, I/O lambat, map nil panic) yang paling sering membuat programmer C++ frustrasi saat pindah ke Go.
- Tahu ke mana harus mencari kalau butuh fitur yang belum dibahas di modul ini (dokumentasi resmi `pkg.go.dev`).

Selamat belajar. Mulai dari [01-pengantar-dan-setup.md](01-pengantar-dan-setup.md).
