# 12. Perangkap C++ ke Go — Checklist Sebelum Contest

File ini kumpulan **semua jebakan** yang sudah dibahas di file-file sebelumnya, dirangkum jadi satu checklist cepat. Baca ini sekali sebelum contest pertamamu di Go, dan buka lagi kalau dapat WA/RE/TLE yang membingungkan.

## 12.1 Penyebab Wrong Answer (WA) yang khas

### 1. Lupa `append` harus di-assign balik
```go
// SALAH
func tambah(s []int, v int) {
	append(s, v) // hasil dibuang, TIDAK ADA EFEK
}

// BENAR
func tambah(s []int, v int) []int {
	return append(s, v)
}
```
Lihat detail: file 05.4, 05.9.

### 2. Aliasing slice tak terduga dari `append`
Kalau `cap` slice masih longgar, `append` **tidak** realokasi, dan slice hasil berbagi underlying array dengan slice asal — modifikasi salah satu terlihat di yang lain secara tidak terduga.
```go
a := make([]int, 3, 5)
b := append(a, 4) // TIDAK realokasi, b berbagi array dengan a!
```
Lihat detail: file 05.4.

### 3. Grid 2D dengan semua baris "kebetulan sama"
```go
// SALAH -- semua baris menunjuk slice yang SAMA
row := make([]int, m)
for i := range grid {
	grid[i] = row
}

// BENAR -- alokasi baru per baris
for i := range grid {
	grid[i] = make([]int, m)
}
```
Lihat detail: file 05.6.

### 4. Lupa reset state antar test case (multi test case per run)
Kalau kamu pakai variabel global/package-level (misal `visited []bool`, `memo map[int]int64`) untuk menghindari alokasi ulang tiap test case, **wajib** reset ke kondisi awal di setiap test case. Sudah diverifikasi: kalau lupa reset, state dari test case sebelumnya "bocor" ke test case berikutnya dan menghasilkan jawaban salah.
```go
for tc := 0; tc < t; tc++ {
	visited = make([]bool, n) // alokasi ulang setiap test case, JANGAN reuse tanpa reset
	// atau: for i := range visited { visited[i] = false }
	solve()
}
```

### 5. Urutan iterasi map yang diandalkan
```go
// SALAH kalau soal butuh urutan tertentu
for k, v := range m {
	fmt.Println(k, v) // urutan RANDOM, beda setiap kali!
}
```
Lihat detail: file 06.8.

### 6. Membaca key map dan salah kira "0 berarti tidak ada"
```go
count := map[string]int{}
if count["x"] == 0 { // ambigu! bisa berarti "tidak ada" ATAU "ada tapi nilainya 0"
	// ...
}
// BENAR: pakai idiom ok
if _, ok := count["x"]; !ok {
	// benar-benar tidak ada
}
```
Lihat detail: file 06.3.

### 7. Integer overflow senyap (sama seperti C++, tapi kadang lupa karena "merasa Go lebih aman")
```go
var x int32 = 100000
var y int32 = 100000
z := x * y // overflow senyap, hasil salah, TIDAK ada warning/error
```
Lihat detail: file 02.5. Solusi: pakai `int` (64-bit di semua judge modern) sebagai default, cast eksplisit ke tipe lebih besar sebelum operasi berisiko.

### 8. Pembagian/modulo negatif dikira floor, padahal truncate
```go
fmt.Println(-7 / 2) // -3, BUKAN -4 (truncate toward zero, bukan floor)
```
Sama seperti C++ modern, tapi kalau kamu terbiasa bahasa lain (Python) yang floor, ini bisa jadi bug. Lihat detail: file 02.9.

## 12.2 Penyebab Runtime Error (RE) yang khas

### 9. Index out of range
```go
arr := []int{1, 2, 3}
fmt.Println(arr[5]) // panic: index out of range [5] with length 3
```
Sudah diverifikasi menghasilkan panic yang jelas (setara RE). Sama seperti C++ dengan bounds-checking aktif, tapi **selalu** terjadi di Go (tidak ada UB "kadang jalan kadang tidak").

### 10. Nil pointer dereference
```go
type Node struct{ Val int }
var n *Node // nil
fmt.Println(n.Val) // panic: invalid memory address or nil pointer dereference
```
Sudah diverifikasi. Setara segfault di C++, tapi selalu konsisten crash-nya (tidak UB).

### 11. Menulis ke nil map
```go
var m map[string]int // nil, belum di-make
m["x"] = 1 // panic: assignment to entry in nil map
```
Lihat detail: file 06.5. Solusi: selalu `make()` sebelum menulis.

### 12. Pembagian integer dengan nol
```go
a, b := 10, 0
fmt.Println(a / b) // panic: integer divide by zero
```
Lihat detail: file 02.10. (Pembagian float dengan nol **tidak** panic, hasilnya `+Inf`/`-Inf`/`NaN`.)

## 12.3 Penyebab Time Limit Exceeded (TLE) yang khas

### 13. Pakai `fmt.Scan`/`fmt.Println` polos untuk I/O besar
Sudah diverifikasi selisihnya sampai **7x** (input) dan **50x** (output) dibanding versi yang benar. Lihat detail lengkap: file 09.

### 14. Lupa `Flush()` pada `bufio.Writer`
Bukan TLE, tapi gejalanya mirip membingungkan: output hilang/tidak lengkap karena masih tersimpan di buffer saat program selesai. Selalu `defer writer.Flush()`. Lihat file 09.3.

### 15. String concatenation dengan `+=` di loop besar
```go
s := ""
for i := 0; i < n; i++ {
	s += "x" // O(n) per operasi karena string immutable -> O(n^2) total
}
```
Solusi: `strings.Builder`. Lihat file 07.6.

### 16. `bufio.Scanner` gagal senyap untuk baris/token yang sangat panjang
Default buffer 64 KB. Kalau soal punya baris sangat panjang (misal array besar dalam satu baris), `Scan()` mengembalikan `false` **tanpa panic** — bug ini sering tidak disadari karena tidak ada error yang jelas. Solusi: selalu set `scanner.Buffer(make([]byte, 1024*1024), 1024*1024)`. Lihat file 09.5.

## 12.4 Penyebab Compile Error yang khas (dan solusinya)

### 17. Import atau variabel yang tidak dipakai
```
./main.go:5:2: "strings" imported and not used
./main.go:9:2: declared and not used: x
```
Solusi: hapus import/variabel yang tidak dipakai, atau gunakan `_` untuk membuang sengaja.

### 18. Kurung kurawal di baris baru (Allman style)
```go
func main()
{ // COMPILE ERROR: unexpected semicolon or newline before {
```
Solusi: selalu K&R style, `{` di baris yang sama. Lihat file 01.2.

### 19. Implicit type conversion yang diharapkan tapi tidak ada
```go
var i int = 5
var f float64 = 3.2
result := i + f // COMPILE ERROR: mismatched types int and float64
```
Solusi: cast eksplisit, `float64(i) + f`. Lihat file 02.6.

### 20. `if x { ... }` mengharap `x` di-treat sebagai boolean (seperti C++ `if(n)`)
```go
x := 5
if x { ... } // COMPILE ERROR: non-boolean condition in if statement
```
Solusi: selalu tulis kondisi eksplisit, `if x != 0`. Lihat file 02.6.

### 21. `arr[i++]` atau pola lain yang mengandalkan `++`/`--` sebagai ekspresi
```go
arr[i++] = 5 // COMPILE ERROR: unexpected ++
```
Solusi: pecah jadi dua statement. Lihat file 02.8.

### 22. Membandingkan slice langsung dengan `==`
```go
a := []int{1, 2, 3}
b := []int{1, 2, 3}
fmt.Println(a == b) // COMPILE ERROR: slice can only be compared to nil
```
Solusi: pakai `slices.Equal(a, b)` (dari package `slices`, file 10.2), atau bandingkan elemen satu-satu manual. Slice hanya bisa dibandingkan dengan `nil` menggunakan `==`, tidak dengan slice lain.

### 23. Range loop variable dipakai tapi salah expect fresh copy per-iterasi (Go < 1.22)
Sejak **Go 1.22**, setiap iterasi loop punya variabel loop sendiri (tidak ada lagi classic closure bug). Kalau kamu baca kode Go lama atau tutorial lama yang bilang "harus buat variabel lokal di dalam loop untuk closure", itu **sudah tidak relevan** lagi mulai Go 1.22 — dan baik Codeforces (Go 1.22.2) maupun AtCoder (Go 1.25.1) sudah di versi ini atau lebih baru. Tapi tetap baik tahu perbedaannya kalau menemukan kode lama.

## 12.5 Checklist final sebelum submit

Sebelum menekan submit, tanya diri sendiri:
- [ ] Apakah semua `append` di-assign balik ke variabel yang tepat?
- [ ] Apakah ada slice yang saya asumsikan independen tapi sebenarnya alias (dari append/slicing)?
- [ ] Apakah grid 2D saya alokasikan per baris dengan benar?
- [ ] Apakah state (visited, memo, dll) di-reset dengan benar antar test case?
- [ ] Apakah saya pakai `int` (bukan `int32`) untuk menghindari overflow yang tidak perlu?
- [ ] Apakah saya pakai `bufio` untuk I/O, bukan `fmt.Scan`/`fmt.Println` polos?
- [ ] Apakah saya `defer writer.Flush()`?
- [ ] Apakah saya cek array/slice index sebelum akses, terutama di edge case ($n=0$, dll)?
- [ ] Apakah map yang saya tulis sudah pasti di-`make()` dulu?

Lanjut ke [13-latihan-soal-easy-medium.md](13-latihan-soal-easy-medium.md) untuk mempraktikkan semua ini.
