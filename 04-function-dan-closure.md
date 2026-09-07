# 4. Function, Closure, Defer, dan Rekursi

## 4.1 Deklarasi fungsi dasar

```go
func tambah(a int, b int) int {
	return a + b
}

// kalau tipe parameter berurutan sama, bisa disingkat:
func tambah2(a, b int) int {
	return a + b
}
```

Padanan C++:
```cpp
int tambah(int a, int b) {
    return a + b;
}
```

Perbedaan sintaks utama: tipe return **di akhir**, bukan di depan seperti C++. Nama parameter juga ditulis **sebelum** tipenya (`a int`, bukan `int a`).

## 4.2 Multiple return values — pengganti pointer/reference parameter

Ini salah satu fitur Go yang paling berguna untuk CP dan **tidak punya padanan langsung** di C++. Di C++, kalau kamu perlu return lebih dari satu nilai, biasanya pakai `pair<int,int>`, `tuple<...>`, atau output parameter lewat reference/pointer:

```cpp
pair<int,int> divmod(int a, int b) {
    return {a / b, a % b};
}
// atau
void divmod(int a, int b, int &q, int &r) {
    q = a / b; r = a % b;
}
```

Di Go, ini native di level bahasa:

```go
func divmod(a, b int) (int, int) {
	return a / b, a % b
}

q, r := divmod(17, 5)
fmt.Println(q, r) // 3 2
```

Kalau kamu hanya butuh salah satu nilai, buang yang lain dengan **blank identifier** `_`:

```go
q2, _ := divmod(9, 3)
```

Ini sangat sering dipakai bersama fungsi yang return `(value, error)` atau `(value, ok)`, dibahas lebih lanjut di file 06.

## 4.3 Named return values dan naked return

Kamu bisa memberi nama pada return value di signature fungsi. Variabel itu otomatis terdeklarasi dengan zero value di awal fungsi, dan `return` tanpa argumen ("naked return") akan mengembalikan nilai variabel tersebut saat itu:

```go
func divmodNamed(a, b int) (q, r int) {
	q = a / b
	r = a % b
	return // otomatis return q, r
}
```

Named return sangat berguna dikombinasikan dengan `defer` untuk memodifikasi return value setelah `panic`/`recover` (lihat 4.6). Untuk fungsi CP biasa, `return q, r` eksplisit sudah lebih dari cukup dan lebih mudah dibaca — named return paling berguna untuk kasus khusus itu.

## 4.4 Variadic function — pengganti `...` C-style atau overload manual

```go
func sum(nums ...int) int {
	total := 0
	for _, n := range nums {
		total += n
	}
	return total
}

sum(1, 2, 3)      // 6
sum()             // 0, boleh kosong

arr := []int{4, 5, 6}
sum(arr...)       // 15, "spread" slice jadi argumen variadic dengan ...
```

Di dalam fungsi, `nums` bertipe `[]int` biasa. `...` di sisi caller (`arr...`) dipakai untuk "membongkar" slice yang sudah ada menjadi argumen variadic — konsepnya mirip `std::apply` atau spread operator, tapi lebih sederhana.

`fmt.Println(a, b, c)` yang sering kamu pakai sebenarnya juga fungsi variadic (`func Println(a ...any)`), makanya bisa menerima jumlah argumen berapa saja.

## 4.5 Closure — function value yang "mengingat" variabel di sekitarnya

Function di Go adalah **first-class value** — bisa disimpan di variabel, dilewatkan sebagai parameter, dan di-return dari fungsi lain. Kalau sebuah fungsi anonim didefinisikan di dalam fungsi lain, ia otomatis menjadi closure yang "menangkap" (capture) variabel dari scope luar.

```go
func makeCounter() func() int {
	count := 0
	return func() int {
		count++
		return count
	}
}

c1 := makeCounter()
c2 := makeCounter()
fmt.Println(c1(), c1(), c1()) // 1 2 3
fmt.Println(c2())             // 1 -- state independen dari c1
```

Ini setara dengan lambda C++ yang capture by reference:
```cpp
auto makeCounter = []() {
    int count = 0;
    return [count]() mutable { // capture by value + mutable, atau capture by reference [&count]
        count++;
        return count;
    };
};
```

Untuk CP, closure paling sering dipakai untuk:
1. **Rekursi lambda lokal** (dibahas 4.7) — fungsi rekursif yang didefinisikan di dalam `main()` atau fungsi solve, tanpa perlu dideklarasikan sebagai fungsi top-level terpisah.
2. **Fungsi pembanding custom** untuk `sort.Slice` (dibahas file 10).
3. **Memoization** — closure yang capture map memo tanpa perlu passing sebagai parameter.

### Function sebagai parameter (higher-order function)

```go
func applyTwice(f func(int) int, x int) int {
	return f(f(x))
}

double := func(x int) int { return x * 2 }
fmt.Println(applyTwice(double, 3)) // 3 -> 6 -> 12
```

Padanan C++: `function<int(int)>` dari `<functional>`, atau template dengan parameter fungsi generik.

### Immediately-invoked function (IIFE)

```go
result := func(a, b int) int { return a + b }(3, 4)
fmt.Println(result) // 7
```

## 4.6 `defer` — pengganti destructor / RAII untuk cleanup

`defer` menjadwalkan sebuah pemanggilan fungsi untuk dieksekusi **tepat sebelum fungsi saat ini return**, apapun jalur keluarnya (baik lewat `return` normal maupun `panic`).

```go
func testDeferOrder() {
	fmt.Println("start")
	for i := 1; i <= 3; i++ {
		defer fmt.Println("deferred:", i)
	}
	fmt.Println("end of function body")
}
```

Output:
```
start
end of function body
deferred: 3
deferred: 2
deferred: 1
```

**Urutan eksekusi `defer` adalah LIFO (stack)** — yang terakhir didaftarkan, yang pertama dijalankan. Ini penting diingat, terutama kalau kamu men-`defer` beberapa cleanup yang saling bergantung urutannya.

Untuk CP, kegunaan `defer` yang paling relevan adalah **pasangan dengan `bufio.Writer`**, memastikan buffer output selalu ter-flush sebelum program keluar:

```go
w := bufio.NewWriter(os.Stdout)
defer w.Flush() // dijamin jalan sebelum main() selesai
```

Ini dibahas detail di file 09 (Fast I/O).

## 4.7 `panic` dan `recover` — bukan pengganti exception biasa

Go **tidak punya** `try/catch` seperti C++. Sebagai gantinya:
- **Error biasa** (yang diharapkan bisa terjadi, misal parsing gagal) ditangani lewat return value bertipe `error` — dibahas contohnya di beberapa file selanjutnya.
- **`panic`** dipakai untuk kondisi yang **tidak seharusnya terjadi** kalau program benar (mirip fatal runtime error): index out of range, nil pointer dereference, div by zero, assertion gagal, dsb. Ini setara dengan Runtime Error (RE) di online judge kalau tidak ditangkap.
- **`recover`** menangkap `panic` yang sedang berlangsung, **hanya bisa dipanggil di dalam fungsi yang di-`defer`**.

```go
func testDeferRunsOnPanic() {
	defer fmt.Println("ini SELALU jalan, bahkan setelah panic di atas")
	defer func() {
		if r := recover(); r != nil {
			fmt.Println("recovered from:", r)
		}
	}()
	panic("something went wrong")
}
```

Output:
```
recovered from: something went wrong
ini SELALU jalan, bahkan setelah panic di atas
```

Perhatikan urutannya: defer kedua yang didaftarkan (`recover`) jalan duluan karena LIFO, dan setelah recover menangkap panic, defer pertama (`Println`) tetap jalan normal — program tidak crash.

### Pola CP: fungsi yang aman dari panic

```go
func safeDivide(a, b int) (result int, err error) {
	defer func() {
		if r := recover(); r != nil {
			err = fmt.Errorf("recovered: %v", r)
		}
	}()
	result = a / b
	return
}

res, err := safeDivide(10, 0)
fmt.Println(res, err) // 0 recovered: runtime error: integer divide by zero
```

Ini contoh bagus kenapa **named return** berguna: closure di dalam `defer` bisa memodifikasi `err` (variabel named return) setelah `recover()`, dan nilai itu ikut ter-return.

**Untuk CP sehari-hari**, kamu jarang butuh `recover()` — biasanya kalau program panic, itu artinya ada bug (index salah, dsb) dan kamu memang **mau** tahu lewat Runtime Error, bukan menyembunyikannya. `recover()` lebih berguna kalau kamu sengaja membuat validasi/testing sendiri.

## 4.8 Rekursi

Rekursi di Go bekerja sama seperti C++ secara konsep, tapi ada perbedaan penting soal manajemen stack.

```go
func factorial(n int) int {
	if n <= 1 {
		return 1
	}
	return n * factorial(n-1)
}
```

### Rekursi dengan memoization (pola DP top-down khas CP)

```go
func fibMemo(n int, memo map[int]int64) int64 {
	if n <= 1 {
		return int64(n)
	}
	if v, ok := memo[n]; ok {
		return v
	}
	res := fibMemo(n-1, memo) + fibMemo(n-2, memo)
	memo[n] = res
	return res
}

memo := make(map[int]int64)
fmt.Println(fibMemo(60, memo)) // 1548008755920
```

Pola `if v, ok := memo[n]; ok { return v }` ini **idiom standar** Go untuk "cek cache, kalau ada langsung return" — akan sering kamu tulis ulang untuk soal-soal DP.

### Rekursi lokal (closure rekursif) di dalam fungsi lain

Karena Go tidak bisa membuat closure yang memanggil dirinya sendiri secara langsung (variabel belum terdefinisi saat dipakai di badan closure), pola standarnya adalah **deklarasikan variabel function dulu, baru assign**:

```go
func solve() {
	var dfs func(node int, visited []bool)
	dfs = func(node int, visited []bool) {
		visited[node] = true
		// ... proses ...
	}
	dfs(0, make([]bool, n))
}
```

Ini pola yang **sangat sering** kamu pakai di CP Go, terutama untuk DFS/backtracking yang ditulis langsung di dalam `main()` atau fungsi `solve()`, tanpa perlu membuat fungsi top-level terpisah untuk setiap test case.

### Batas kedalaman rekursi — beda besar dari C++

Di C++, ukuran stack biasanya **fixed** (default beberapa MB, kadang dikonfigurasi ulang di online judge), dan rekursi terlalu dalam (misalnya DFS di graph dengan $10^6$ node berbentuk rantai) akan menyebabkan **stack overflow / Segmentation Fault** yang sulit ditebak batasnya.

Go **berbeda**: setiap goroutine (termasuk `main()`) memulai dengan stack kecil, tapi **stack ini bisa bertumbuh secara dinamis** saat dibutuhkan, sampai batas default (1 GB di sistem 64-bit, menurut [dokumentasi `runtime/debug.SetMaxStack`](https://pkg.go.dev/runtime/debug#SetMaxStack)). Ini artinya rekursi yang sangat dalam **jauh lebih toleran** di Go dibanding C++ default.

Sudah diuji langsung: rekursi sederhana (satu parameter int, tanpa alokasi berat per level) sampai kedalaman **10 juta** berhasil jalan normal tanpa crash. Rekursi sampai kedalaman puluhan juta (dites sampai 50 juta) baru menyebabkan `fatal error: stack overflow` karena menembus limit 1 GB.

**Kesimpulan praktis:** untuk kebanyakan soal CP (DFS di graph/tree dengan $N \le 10^5$ atau $10^6$), rekursi di Go **aman** dari sisi kedalaman stack, bahkan lebih aman dibanding C++ default. Tapi tetap perhatikan:
- Kalau tiap level rekursi mengalokasikan struktur data besar (misal slice besar sebagai local variable), itu bisa membuat stack tumbuh lebih cepat dan lebih boros — pertimbangkan ubah ke iteratif atau alokasi di luar rekursi kalau $N$ sangat besar.
- Kalau butuh, batas stack bisa dinaikkan manual lewat `debug.SetMaxStack(bytes)`, tapi ini jarang dibutuhkan untuk soal easy-medium.

## 4.9 Ringkasan mapping cepat C++ → Go

| C++ | Go |
|-----|-----|
| `pair<int,int> f()` atau output parameter `&` | `func f() (int, int)` — multiple return native |
| `int f(int a, int b, ...)` varargs/overload | `func f(nums ...int)` |
| lambda `[capture](args){...}` | `func(args) { ... }`, auto-capture by reference |
| `function<int(int)>` | `func(int) int` sebagai tipe |
| RAII / destructor untuk cleanup | `defer` |
| `try { } catch(...) { }` | `error` return value (kasus normal), `panic`/`recover` (kasus fatal) |
| Rekursi terbatas ukuran stack fixed | Rekursi dengan stack yang bertumbuh dinamis (jauh lebih toleran) |

Lanjut ke [05-array-dan-slice.md](05-array-dan-slice.md) — bagian **paling penting** untuk dipahami betul sebelum menulis solusi CP apapun di Go.
