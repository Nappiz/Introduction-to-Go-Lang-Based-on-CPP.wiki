# 1. Pengantar dan Setup

## 1.1 Kenapa Go untuk Competitive Programming?

Sebelum mulai, jujur dulu soal trade-off-nya. Ini bukan iklan.

**Kelebihan Go dibanding C++ untuk CP:**
- Sintaks lebih sederhana, lebih sedikit "sihir" seperti template metaprogramming atau UB (undefined behavior) yang bikin pusing.
- Compile time cepat, error message umumnya lebih jelas.
- Ada garbage collector, jadi urusan memori tidak perlu dipikirkan sama sekali.
- Built-in `map`, `slice`, string handling yang cukup nyaman.
- Ada generics (sejak Go 1.18), jadi bisa buat struct data generik.

**Kekurangan Go dibanding C++ untuk CP (harus kamu terima):**
- **Tidak ada STL selengkap C++.** Tidak ada `priority_queue` siap pakai (harus implement `container/heap` sendiri), tidak ada `set`/`multiset` terurut otomatis (harus pakai `map` atau sort manual), tidak ada `pair` bawaan yang nyaman.
- **Verbose untuk hal kecil.** Bikin min-heap yang di C++ cukup `priority_queue<int, vector<int>, greater<int>> pq;`, di Go butuh implement 5 method interface `heap.Interface`.
- Tidak ada operator overloading, tidak ada ternary `?:`.
- Sedikit lebih lambat dari C++ untuk beberapa operasi (tapi cukup cepat untuk hampir semua soal easy-medium, dan banyak sekali soal hard, asal I/O-nya benar).

**Kesimpulan jujur:** Go bisa dipakai untuk CP dengan nyaman di level easy-medium, dan tetap kompetitif di level hard **asal kamu tahu pola-pola yang tepat** (itulah isi modul ini). Yang membuat orang C++ frustrasi pindah ke Go biasanya bukan karena Go "kurang bertenaga", tapi karena mereka refleks mencari fitur C++ yang tidak ada padanan langsungnya di Go, padahal ada cara lain yang sama efektifnya.

## 1.2 Mindset shift dari C++ ke Go

Beberapa hal yang perlu langsung kamu terima supaya tidak frustrasi:

1. **Tidak ada header file terpisah.** Semua dalam satu file `.go`, cukup `import` package yang dibutuhkan.
2. **Tidak ada preprocessor macro** (`#define`, template `basic.cpp`/`Nafiz.cpp` kamu penuh macro seperti `#define pb push_back` — di Go ini tidak ada, dan memang tidak dibutuhkan karena sintaksnya sudah pendek).
3. **Variabel yang dideklarasikan tapi tidak dipakai = compile error.** Ini strict, beda dari C++ yang cuma warning.
4. **Import yang tidak dipakai = compile error juga.** Go sangat tidak toleran terhadap kode "kotor".
5. **Semicolon (`;`) tidak perlu ditulis manual** — compiler Go otomatis menyisipkannya di akhir baris. Konsekuensinya: kurung kurawal `{` **harus** di baris yang sama dengan `if`/`for`/`func`, tidak boleh pindah baris.
6. **Tidak ada exception seperti C++ (`try/catch`).** Error ditangani dengan return value bertipe `error`, dan `panic`/`recover` dipakai untuk kasus fatal (mirip runtime error, bukan pengganti exception biasa).

Poin 5 ini sering menjebak pemula, jadi contoh konkretnya:

```go
// SALAH - akan compile error
func main()
{
    fmt.Println("hi")
}

// BENAR
func main() {
    fmt.Println("hi")
}
```

Kalau kamu biasa gaya Allman brace di C++ (kurung kurawal di baris baru), harus dibiasakan ulang: di Go selalu K&R style (kurung kurawal nempel di baris yang sama).

## 1.3 Instalasi Go

### Cek apakah sudah terinstall

Buka PowerShell dan jalankan:

```powershell
go version
```

Kalau muncul versi seperti `go version go1.25.5 windows/amd64`, Go sudah terinstall dan kamu bisa lompat ke bagian 1.5.

### Kalau belum terinstall

1. Download installer dari situs resmi: [https://go.dev/dl/](https://go.dev/dl/)
2. Pilih installer `.msi` untuk Windows, jalankan, next-next-finish (default settings sudah cukup baik).
3. **Tutup dan buka ulang terminal/PowerShell** supaya PATH ter-update.
4. Verifikasi lagi dengan `go version`.

## 1.4 Versi Go yang dipakai judge online

Ini penting karena beberapa fitur bahasa (misalnya generics, atau perilaku loop variable) berubah antar versi. Berikut versi yang dipakai per Oktober 2025 (cek ulang saat kamu membaca ini, karena judge kadang upgrade):

| Judge | Versi Go |
|-------|----------|
| Codeforces | Go 1.22.2 (per pembaruan compiler 2024-04-22) |
| AtCoder | Go 1.25.1 (judge baru per Oktober 2025); Go 1.18 (gccgo) juga tersedia sebagai opsi lama |

Sumber: [Codeforces Command Lines](https://codeforces.com/blog/entry/121114), [AtCoder language list Oktober 2025](https://atcoder.jp/posts/1593).

Modul ini ditulis dan diverifikasi dengan Go 1.25, tapi semua materi kompatibel dengan Go 1.22+ kecuali disebutkan lain (ada satu detail soal perilaku loop variable di file 03 yang berubah sejak Go 1.22 — akan dijelaskan di sana).

## 1.5 Menjalankan kode Go — workflow untuk CP

Berbeda dari C++ yang biasanya kamu compile manual (`g++ -O2 -o a.exe a.cpp`) lalu jalankan (`./a.exe`), Go punya command yang lebih ringkas.

### Cara 1: `go run` — untuk development/testing cepat

```powershell
go run main.go
```

Ini akan compile **dan** langsung menjalankan, tanpa meninggalkan file `.exe` di folder. Ini yang paling sering kamu pakai saat menulis dan menguji solusi.

### Cara 2: `go build` — untuk submit atau testing performa

```powershell
go build -o main.exe main.go
.\main.exe
```

Ini menghasilkan file executable (`main.exe`) yang bisa dijalankan berulang kali tanpa compile ulang. Kalau kamu mau mengukur waktu eksekusi murni (tanpa overhead compile), pakai cara ini.

**Catatan penting untuk online judge:** Saat submit ke Codeforces/AtCoder/dll, kamu tidak perlu run `go build` manual — judge otomatis compile dan run source code kamu. Kedua command di atas hanya untuk testing lokal.

### Menguji dengan input dari file (mirip kebiasaan `freopen` di C++)

Kalau kamu biasa pakai:
```cpp
freopen("input.txt", "r", stdin);
```

Di Go, kamu **tidak perlu** menulis kode khusus untuk itu — program tetap membaca dari `os.Stdin` seperti biasa. Hanya saja, caranya mengarahkan file ke stdin **beda antara PowerShell dan shell lain**, dan ini sering menjebak:

```powershell
# SALAH di PowerShell -- operator '<' tidak didukung, akan error "RedirectionNotSupported"
go run main.go < input.txt

# BENAR di PowerShell -- pakai Get-Content lalu pipe
Get-Content input.txt | go run main.go
```

Kalau kamu kebetulan pakai bash/WSL/Linux/macOS, `<` memang berfungsi normal seperti di C++ (`go run main.go < input.txt`). Tapi karena environment kamu Windows PowerShell, biasakan pakai bentuk `Get-Content input.txt | go run main.go`.

### Tanpa `go.mod` — bolehkah?

Untuk latihan CP sehari-hari, kamu **tidak perlu** membuat `go.mod` atau `go mod init`. Selama kamu hanya pakai package standar (`fmt`, `bufio`, `sort`, dll — bukan library eksternal), `go run namafile.go` dan `go build namafile.go` langsung bekerja tanpa setup project apapun. Ini penting karena online judge juga memperlakukan submission kamu sebagai single file, bukan project Go module.

## 1.6 Struktur file minimal

File Go paling minimal yang valid:

```go
package main

func main() {
}
```

- `package main` **wajib** ada di baris pertama (setelah komentar) — ini menandakan file ini bisa di-compile jadi executable (bukan library).
- `func main()` adalah entry point, sama seperti `int main()` di C++.
- Tidak ada `return 0;` di akhir — Go otomatis exit dengan status 0 kalau `main()` selesai tanpa panic.

Coba jalankan file kosong ini untuk memastikan Go kamu berjalan baik:

```powershell
go run main.go
```

Tidak ada output — itu wajar, karena `main()` kosong. Kalau tidak ada error, setup kamu sudah benar.

## 1.7 Hello World dan verifikasi cepat

Buat file `hello.go`:

```go
package main

import "fmt"

func main() {
	fmt.Println("Hello, Competitive Programming!")
}
```

Jalankan:

```powershell
go run hello.go
```

Output yang diharapkan:
```
Hello, Competitive Programming!
```

Kalau ini berhasil, environment kamu sudah siap. Lanjut ke [02-dasar-bahasa-go.md](02-dasar-bahasa-go.md) untuk mulai belajar sintaks dasarnya.

## 1.8 Editor / IDE

Kamu tidak wajib pakai IDE berat. Untuk CP, cukup:
- Text editor apapun (VS Code, Kiro, Notepad++, dll) + terminal untuk `go run`.
- Kalau pakai VS Code/Kiro, install extension resmi **"Go"** dari tim Go (by `golang.go`) untuk syntax highlighting, auto-format (`gofmt`), dan auto-complete dasar.
- `gofmt` (built-in, otomatis jalan kalau extension terinstall) akan merapikan indentasi/spasi kode kamu otomatis saat save — jangan kaget kalau format kode berubah sedikit, itu normal dan direkomendasikan diikuti (komunitas Go sangat strict soal format konsisten).

Lanjut ke [02-dasar-bahasa-go.md](02-dasar-bahasa-go.md).
