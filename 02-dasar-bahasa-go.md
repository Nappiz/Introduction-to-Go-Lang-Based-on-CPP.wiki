# 2. Dasar Bahasa Go

## 2.1 Anatomi program Go

```go
package main

import (
	"fmt"
)

func main() {
	fmt.Println("Halo")
}
```

Bandingkan dengan C++:

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "Halo" << endl;
}
```

| Bagian | C++ | Go |
|--------|-----|-----|
| Deklarasi file/module | `#include <iostream>` | `import "fmt"` |
| Entry point | `int main()` | `func main()` |
| Return value main | wajib `int` (boleh implisit 0) | tidak ada return value |
| Output | `cout <<` | `fmt.Println(...)` |

`package main` **wajib** di baris paling atas — ini menandai file ini adalah program yang bisa dieksekusi (bukan library yang di-import file lain). Setiap file `.go` yang kamu buat untuk soal CP akan selalu diawali `package main` dan punya `func main()`.

`import` mirip `#include`, tapi tidak menyalin isi file — Go mengambil simbol-simbol publik dari package tersebut. Kalau kamu import tapi tidak dipakai sama sekali, **compile error**, bukan cuma warning:

```
./main.go:5:2: "fmt" imported and not used
```

## 2.2 Deklarasi variabel

Ada beberapa cara mendeklarasikan variabel di Go. Untuk CP, yang paling sering kamu pakai adalah **short declaration** (`:=`).

```go
var a int = 5       // deklarasi lengkap dengan tipe
var b = 10           // tipe di-infer dari nilai (jadi int)
var c, d int = 1, 2  // multi-deklarasi dengan tipe sama
e, f := 3, 4         // SHORT DECLARATION -- paling umum dipakai di CP
var g, h = "x", 3.5  // multi-deklarasi, tipe di-infer masing-masing
```

**`:=` vs `=`:** `:=` mendeklarasikan variabel baru sekaligus assign nilai (mirip `auto` di C++ tapi dengan sintaks assignment). `=` hanya assign ke variabel yang **sudah** dideklarasikan sebelumnya.

```go
x := 5   // deklarasi + assign
x = 10   // assign ulang (x sudah ada)
// x := 10 // ini juga boleh KALAU minimal satu variabel di kiri baru, lihat multi-return di file 04
```

Padanan di C++:
```cpp
int a = 5;
auto b = 10;
int c = 1, d = 2;
auto e = 3, f = 4; // auto multi-declare kurang umum di C++
```

### Swap tanpa variabel sementara

Go punya multiple assignment yang sangat nyaman untuk swap:

```go
x, y := 1, 2
x, y = y, x // swap langsung, tidak perlu std::swap atau temp
fmt.Println(x, y) // 2 1
```

Ini setara `std::swap(x, y)` atau `swap(x, y)` di C++, tapi tanpa perlu include tambahan.

## 2.3 Zero value — Go tidak punya "garbage/uninitialized value"

Ini **beda penting** dari C++. Di C++, variabel lokal yang dideklarasikan tanpa inisialisasi punya nilai sampah (undefined), yang kadang jadi sumber bug tersembunyi. Di Go, **setiap variabel otomatis diinisialisasi ke "zero value" tipe-nya**:

```go
var i int       // 0
var f float64   // 0.0
var s string    // "" (string kosong, bukan nil/crash)
var b bool      // false
var sl []int    // nil (slice kosong, tapi aman dipakai untuk len(), range)
var m map[string]int // nil (map kosong untuk dibaca, TAPI panic kalau ditulis -- dibahas di file 06)
```

Tidak ada konsep "uninitialized variable warning" di Go karena memang tidak mungkin ada variabel yang benar-benar tidak terinisialisasi. Ini menghilangkan satu kelas bug yang sering muncul di C++ competitive programming (lupa inisialisasi array/variabel sebelum loop test case berikutnya).

## 2.4 Tipe data dasar

| Tipe Go | Ukuran | Padanan C++ | Range |
|---------|--------|-------------|-------|
| `int8` | 8 bit | `int8_t` / `signed char` | -128 ~ 127 |
| `uint8` / `byte` | 8 bit | `uint8_t` / `unsigned char` | 0 ~ 255 |
| `int16` | 16 bit | `int16_t` / `short` | -32768 ~ 32767 |
| `int32` / `rune` | 32 bit | `int32_t` / `int` | -2147483648 ~ 2147483647 |
| `int64` | 64 bit | `int64_t` / `long long` | -9223372036854775808 ~ 9223372036854775807 |
| `int` | 32 atau 64 bit (tergantung platform) | `int` (ambigu juga di C++) | Di semua judge modern (amd64) = 64 bit, sama seperti `int64` |
| `float32` | 32 bit | `float` | ~7 digit signifikan |
| `float64` | 64 bit | `double` | ~15-17 digit signifikan |
| `bool` | 1 bit secara logis | `bool` | `true` / `false` |
| `string` | - | `std::string` (tapi immutable, dibahas file 07) | UTF-8 encoded |

**Rekomendasi untuk CP: selalu pakai `int` untuk bilangan bulat**, karena di semua online judge (Codeforces, AtCoder, dll) berjalan di platform 64-bit, jadi `int` Go = 64-bit, setara `long long` C++. Ini beda dari kebiasaan C++ di mana `int` cuma 32-bit dan kamu harus sadar kapan perlu `long long`. Di Go, cukup pakai `int` di mana pun kecuali kamu punya alasan spesifik (misalnya struct besar yang butuh hemat memori, baru pakai `int32`).

Verifikasi ukuran `int` di platform kamu:
```go
import "unsafe"
var x int
fmt.Println(unsafe.Sizeof(x)) // 8 (bytes) di semua online judge modern
```

## 2.5 Integer overflow — SAMA BAHAYANYA dengan C++

Ini salah satu miskonsepsi yang membuat orang berpikir Go "lebih aman" — **tidak untuk overflow integer**. Go **tidak** melakukan pengecekan overflow di runtime untuk operasi aritmatika biasa. Perilakunya identik dengan C++: wraparound diam-diam.

```go
var a int64 = math.MaxInt64  // 9223372036854775807
a++
fmt.Println(a) // -9223372036854775808 (wraparound, TIDAK panic!)

var x int32 = 100000
var y int32 = 100000
z := x * y // overflow, karena 10^10 > int32 max (~2.1*10^9)
fmt.Println(z) // 1410065408 (SALAH, senyap, tidak ada error)
```

Solusinya sama seperti di C++: **cast ke tipe yang lebih besar sebelum operasi yang berisiko overflow**, jangan setelahnya.

```go
var x64 int64 = int64(x) * int64(y) // benar
```

**Aturan CP yang sama seperti di C++:** kalau soal menyebutkan angka sampai $10^9$ dan ada perkalian, selalu pikirkan apakah hasil kali bisa melebihi kapasitas `int32` (~$2.1 \times 10^9$). Karena default `int` di Go sudah 64-bit, risiko ini lebih kecil dibanding C++ (di mana kamu harus ingat pakai `long long`), tapi tetap bisa terjadi kalau soal butuh `big.Int` (angka di luar $9.2\times10^{18}$) — dibahas di file 10.

## 2.6 Konversi tipe — HARUS eksplisit, tidak ada implicit conversion

Ini beda besar dari C++. C++ punya banyak implicit conversion (int ke float, int ke bool, dll) yang kadang nyaman kadang jadi sumber bug. **Go melarang hampir semua implicit conversion antara tipe numerik berbeda.**

```go
var i int = 5
var f float64 = 3.2

// result := i + f // COMPILE ERROR: mismatched types int and float64

result := float64(i) + f // harus cast manual
fmt.Println(result) // 8.2
```

Bahkan antara `int32` dan `int64` pun harus cast eksplisit:
```go
var i32 int32 = 100
var i64 int64 = int64(i32) // wajib, tidak ada auto-widening seperti di C++
```

**Tidak ada implicit int-to-bool juga:**
```go
x := 5
// if x { }  // COMPILE ERROR: non-boolean condition in if statement
if x != 0 {  // harus eksplisit
    // ...
}
```

Ini artinya kebiasaan C++ seperti `if (n)` untuk cek non-zero, atau `if (!v.empty())` yang biasanya jadi `if (arr[i])`, **tidak bisa langsung diterjemahkan**. Harus selalu tulis kondisi boolean penuh: `if n != 0`, `if len(arr) > 0`, dst.

Sintaks konversi: `TipeTujuan(ekspresi)`, mirip `static_cast<Tipe>(ekspresi)` di C++ tapi lebih ringkas:

```go
n := 65
c := byte(n)      // 65 -> 'A' (byte)
f := float64(n)   // 65 -> 65.0
s := string(rune(n)) // 65 -> "A" (perhatikan: string(n) langsung DIPERINGATKAN vet karena ambigu, gunakan string(rune(n)))
```

## 2.7 Konstanta dan `iota`

`const` di Go mirip `const`/`constexpr` di C++:

```go
const Pi = 3.14159
const MaxN = 200000
```

Yang unik dari Go adalah **untyped constant** — angka literal tanpa tipe eksplisit bisa "mengalir" ke tipe apapun yang cocok saat dipakai:

```go
const Pi = 3.14159 // tidak terikat ke float32 atau float64
var f32 float32 = Pi // otomatis jadi float32
var f64 float64 = Pi // otomatis jadi float64
```

### `iota` — pengganti enum manual C++

`iota` adalah counter otomatis yang increment tiap baris dalam blok `const`. Ini pengganti `enum` C++:

```go
const (
	Red = iota // 0
	Green      // 1
	Blue       // 2
)
```

Padanan C++:
```cpp
enum Color { Red, Green, Blue }; // 0, 1, 2
```

`iota` juga bisa dipakai untuk bit flags atau ukuran, karena mendukung ekspresi:

```go
const (
	KB = 1 << (10 * (iota + 1)) // 1<<10 = 1024
	MB                          // 1<<20 = 1048576
	GB                          // 1<<30 = 1073741824
)
```

Untuk CP, `iota` paling sering dipakai untuk memberi nama pada "state" (misal state DP, warna graph coloring, arah gerakan), sebagai pengganti angka magic yang sulit dibaca.

## 2.8 Operator

Hampir semua operator familiar dari C++:

| Kategori | Operator | Catatan |
|----------|----------|---------|
| Aritmatika | `+ - * / %` | Sama seperti C++ |
| Perbandingan | `== != < > <= >=` | Sama |
| Logika | `&& \|\| !` | Sama (bukan `and`/`or`/`not`) |
| Bitwise | `& \| ^ &^ << >>` | `&^` ("AND NOT" / bit clear) **tidak ada di C++**, dijelaskan di bawah |
| Assignment | `= += -= *= /= %= &= \|= ^= <<= >>=` | Sama |
| Increment/decrement | `++ --` | **HANYA sebagai statement**, bukan expression (lihat catatan di bawah) |
| Ternary | **tidak ada** | Harus pakai if/else, dijelaskan file 03 |

### `&^` (AND NOT / bit clear) — operator baru yang tidak ada di C++

```go
a, b := 12, 10 // 1100, 1010
fmt.Println(a &^ b) // 0100 = 4 -> "matikan bit di a yang menyala di b"
```

Ini setara `a & (~b)` di C++, tapi Go menyediakannya sebagai operator tersendiri.

### `++`/`--` HANYA statement, bukan expression

Perbedaan besar dari C++: di Go, `x++` dan `x--` **adalah statement berdiri sendiri**, tidak bisa dipakai di dalam ekspresi.

```go
x := 5
x++      // OK, statement sendiri
// y := x++       // COMPILE ERROR -- tidak ada prefix ++ atau ++ sebagai ekspresi
// arr[i++] = 5   // COMPILE ERROR -- pola ini SAMA SEKALI tidak bisa dipakai di Go
```

Ini kebiasaan C++ yang **paling sering menjebak** karena idiom seperti `arr[i++]`, `while (n--)`, atau `return x++` sangat umum di kode CP C++, tapi **tidak ada padanan langsung di Go**. Kamu harus pecah menjadi dua statement:

```go
// Ganti while(n--) { ... } jadi:
for n > 0 {
	n--
	// ...
}
```

Detail lebih lengkap soal loop ada di file 03.

## 2.9 Pembagian dan modulo bilangan bulat

Sama seperti C++ (C++11 ke atas), pembagian integer di Go **truncate menuju nol** (bukan floor), dan tanda hasil `%` mengikuti tanda pembilang (dividend):

```go
fmt.Println(-7 / 2)  // -3 (truncate toward zero, sama seperti C++)
fmt.Println(-7 % 2)  // -1 (tanda mengikuti dividend, sama seperti C++)
fmt.Println(7 / -2)  // -3
fmt.Println(7 % -2)  // 1
```

Kabar baiknya: **perilaku ini identik dengan C++11+**, jadi tidak ada yang perlu diubah dari mental model kamu soal pembagian negatif. Yang perlu diwaspadai (sama seperti di C++) adalah kalau soal butuh floor division/modulo matematis yang selalu non-negatif (misal untuk hashing atau modular arithmetic), kamu tetap harus menormalkan manual:

```go
func floorMod(a, m int) int {
	return ((a % m) + m) % m
}
```

## 2.10 Pembagian dengan nol

```go
a, b := 10, 0
fmt.Println(a / b) // PANIC runtime: "integer divide by zero" -- program langsung crash (RE)
```

Sama seperti C++ (UB yang biasanya crash juga), pembagian integer dengan nol di Go **selalu panic** (setara Runtime Error di judge). Untuk float, beda ceritanya:

```go
x, y := 10.0, 0.0
fmt.Println(x / y)   // +Inf, TIDAK panic
fmt.Println(-x / y)  // -Inf
fmt.Println(0.0 / y) // NaN
```

Ini konsisten dengan standar floating point IEEE 754, sama seperti C++.

## 2.11 Ringkasan mapping cepat C++ → Go

| C++ | Go |
|-----|-----|
| `int` / `long long` | `int` (selalu 64-bit di judge modern) |
| `auto x = 5;` | `x := 5` |
| `const int N = 5;` | `const N = 5` |
| `enum {A, B, C};` | `const (A = iota; B; C)` |
| `static_cast<double>(x)` | `float64(x)` |
| `if (x)` (cek non-zero) | `if x != 0` (wajib eksplisit) |
| `swap(a, b)` | `a, b = b, a` |
| `x++` sebagai ekspresi | tidak ada, harus statement terpisah |

Lanjut ke [03-struktur-kontrol.md](03-struktur-kontrol.md) untuk if/else, loop, dan switch.
