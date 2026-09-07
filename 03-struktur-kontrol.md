# 3. Struktur Kontrol

## 3.1 `if` / `else`

Mirip C++, tapi dengan dua aturan wajib:
1. **Tidak butuh kurung `()`** di sekitar kondisi (boleh ditulis, tapi tidak idiomatis dan `gofmt` akan menghapusnya).
2. **Kurung kurawal `{}` wajib**, bahkan untuk body satu baris.

```go
x := 5

if x > 0 {
	fmt.Println("positif")
} else if x < 0 {
	fmt.Println("negatif")
} else {
	fmt.Println("nol")
}
```

Bandingkan C++:
```cpp
if (x > 0) cout << "positif"; // boleh tanpa {} kalau cuma 1 statement
else if (x < 0) cout << "negatif";
else cout << "nol";
```

Di Go, versi tanpa `{}` **tidak valid**, akan langsung compile error.

### `if` dengan statement inisialisasi

Go punya bentuk khusus: kamu bisa mendeklarasikan variabel yang scope-nya hanya berlaku di dalam blok `if`/`else`:

```go
if v := compute(); v > 10 {
	fmt.Println("v besar:", v)
} else {
	fmt.Println("v kecil:", v) // v masih bisa diakses di else
}
// v TIDAK bisa diakses di sini, sudah keluar scope
```

Pola ini sangat umum dipakai bersama fungsi yang return `(value, ok)` atau `(value, error)`:

```go
if v, ok := someMap[key]; ok {
	fmt.Println("ketemu:", v)
}
```

Dijelaskan lebih detail soal pola `ok` ini di file 06 (map).

## 3.2 Tidak ada operator ternary `?:`

Ini yang paling sering dicari orang C++ dan tidak ketemu. Go **sengaja** tidak menyediakan ternary. Gantinya, pakai `if/else` biasa:

```cpp
// C++
int maxVal = (a > b) ? a : b;
```

```go
// Go -- tidak ada cara satu baris, harus if/else
maxVal := a
if b > a {
	maxVal = b
}
```

Kalau butuh sering, bisa buat helper function (dan sejak Go 1.21 sebenarnya sudah ada builtin `max`/`min`):

```go
maxVal := max(a, b) // builtin sejak Go 1.21, generic untuk semua tipe ordered
minVal := min(a, b)
```

Ini menghilangkan sebagian besar kebutuhan ternary untuk kasus min/max sederhana. Untuk kasus ternary yang lebih kompleks, tetap harus if/else atau bikin function kecil.

## 3.3 `for` — satu-satunya keyword loop di Go

Go tidak punya `while` atau `do-while` sebagai keyword terpisah. **Semuanya pakai `for`**, dengan 4 bentuk:

### Bentuk 1: Classic C-style for (identik C++)

```go
sum := 0
for i := 0; i < 5; i++ {
	sum += i
}
fmt.Println(sum) // 10
```

### Bentuk 2: Pengganti `while`

```go
n := 5
sum := 0
for n > 0 { // hanya kondisi, tanpa init dan increment
	sum += n
	n--
}
fmt.Println(sum) // 15
```

Padanan C++:
```cpp
int n = 5, sum = 0;
while (n > 0) {
    sum += n;
    n--;
}
```

### Bentuk 3: Pengganti `while(true)` / infinite loop

```go
i := 0
for { // tanpa kondisi sama sekali
	if i >= 3 {
		break
	}
	i++
}
```

Padanan C++: `while (true) { if (i >= 3) break; i++; }` atau `for (;;)`.

### Bentuk 4: `range` — pengganti range-based for C++11

```go
arr := []int{10, 20, 30}

for i, v := range arr {
	fmt.Println(i, v) // index dan value
}

for i := range arr {
	fmt.Println(i) // hanya index
}

for _, v := range arr {
	fmt.Println(v) // hanya value, index dibuang pakai blank identifier _
}
```

Padanan C++:
```cpp
for (int i = 0; i < arr.size(); i++) cout << i << arr[i];
for (auto& v : arr) cout << v; // mirip "for _, v := range arr"
```

**Penting:** kalau kamu deklarasikan variabel loop tapi tidak dipakai (misalnya lupa pakai `_`), Go akan **compile error** "declared and not used". Jadi selalu pakai `_` untuk bagian yang tidak dibutuhkan.

### Bonus: `range` atas integer (Go 1.22+)

Sejak Go 1.22, kamu bisa langsung `range` atas angka, sebagai shortcut classic for:

```go
sum := 0
for i := range 5 { // i = 0,1,2,3,4
	sum += i
}
```

Codeforces pakai Go 1.22.2 dan AtCoder pakai Go 1.25.1 (per Oktober 2025), jadi fitur ini **aman dipakai** di kedua judge. Tapi kalau kamu tidak yakin versi Go di judge lain, classic `for i := 0; i < n; i++` selalu lebih portable dan lebih jelas dibaca — modul ini akan tetap memakai classic for sebagai default di contoh-contoh algoritma.

### Simulasi `do-while`

Go tidak punya `do-while` sama sekali. Untuk mensimulasikan "jalankan dulu badan loop minimal sekali, baru cek kondisi", gunakan infinite loop + `break` manual di akhir:

```go
n := 0
for {
	n++ // badan loop jalan duluan
	if n >= 3 {
		break // cek kondisi di akhir, seperti do-while
	}
}
```

## 3.4 `break` dan `continue`

Sama seperti C++, tapi Go menambahkan **label** untuk mengontrol loop bersarang (nested loop) — ini pengganti `goto` yang sering dipakai programmer C++ untuk keluar dari double loop.

```go
sum := 0
for i := 0; i < 10; i++ {
	if i%2 == 0 {
		continue
	}
	sum += i
}
fmt.Println(sum) // 25 (jumlah angka ganjil 0..9)
```

### Labeled break — keluar dari nested loop langsung

Masalah klasik di C++: `break` di dalam nested loop hanya keluar dari loop terdalam. Solusi C++ biasanya pakai `goto` atau flag boolean tambahan. Go menyediakan **label** yang lebih rapi:

```go
found := false
outer:
	for i := 0; i < 5; i++ {
		for j := 0; j < 5; j++ {
			if i*j == 6 {
				found = true
				break outer // langsung keluar KEDUA loop
			}
		}
	}
fmt.Println(found)
```

Padanan C++ yang biasa kamu tulis:
```cpp
bool found = false;
for (int i = 0; i < 5 && !found; i++) {
    for (int j = 0; j < 5; j++) {
        if (i*j == 6) { found = true; break; }
    }
}
// atau pakai goto:
// for (...) for (...) { if (...) goto done; }
// done:
```

Label di Go jauh lebih bersih untuk kasus ini dibanding flag boolean atau `goto`.

### Labeled continue — lanjut ke iterasi outer loop berikutnya

```go
outer:
	for i := 0; i < 3; i++ {
		for j := 0; j < 3; j++ {
			if j == 1 {
				continue outer // skip sisa inner loop, lanjut ke i berikutnya
			}
			// ...
		}
	}
```

**Catatan penting soal indentasi label:** label (`outer:`) biasanya ditulis tanpa indentasi tambahan atau sejajar dengan `for`-nya. `gofmt` akan merapikan otomatis, jadi jangan terlalu khawatir soal style-nya.

## 3.5 `switch`

Sintaks mirip C++, tapi dengan perbedaan besar: **Go tidak fallthrough secara default**. Setiap `case` otomatis berhenti setelah dieksekusi, tidak perlu `break`.

```go
x := 2
switch x {
case 1:
	fmt.Println("one")
case 2:
	fmt.Println("two") // otomatis berhenti di sini, TIDAK lanjut ke case 3
case 3:
	fmt.Println("three")
default:
	fmt.Println("other")
}
```

Padanan C++ yang setara (perhatikan `break` wajib di C++ untuk mencegah fallthrough):
```cpp
switch (x) {
    case 1: cout << "one"; break;
    case 2: cout << "two"; break; // WAJIB break, kalau lupa akan fallthrough ke case 3!
    case 3: cout << "three"; break;
    default: cout << "other";
}
```

Ini salah satu penyederhanaan yang disukai orang yang pindah dari C++ — bug "lupa break" yang legendaris di C++ **tidak mungkin terjadi** di Go karena arahnya dibalik: kalau kamu **mau** fallthrough, harus eksplisit menulis keyword `fallthrough`:

```go
switch x := 1; x {
case 1:
	fmt.Println("case1")
	fallthrough // eksplisit minta lanjut ke case berikutnya
case 2:
	fmt.Println("case2 (juga jalan karena fallthrough)")
case 3:
	fmt.Println("case3 (tidak dijalankan)")
}
// output: case1, case2 (juga jalan karena fallthrough)
```

### Multi-value case

```go
x := 'b'
switch x {
case 'a', 'e', 'i', 'o', 'u':
	fmt.Println("vokal")
default:
	fmt.Println("konsonan")
}
```

Padanan C++: `case 'a': case 'e': case 'i': ...` (harus ditulis satu-satu, tanpa break di antaranya supaya fallthrough).

### `switch` tanpa ekspresi — pengganti if/else if berantai

Ini pola yang **sangat umum** di Go, dan sangat berguna untuk CP (misalnya klasifikasi kasus):

```go
func classify(n int) string {
	switch {
	case n < 0:
		return "negative"
	case n == 0:
		return "zero"
	case n%2 == 0:
		return "even"
	default:
		return "odd"
	}
}
```

Ini setara dengan rangkaian `if/else if/else if/.../else`, tapi lebih rapi dibaca. Kondisi dievaluasi berurutan dari atas, case pertama yang `true` akan dieksekusi.

### `switch` dengan statement inisialisasi

Sama seperti `if`, `switch` juga bisa punya statement init:

```go
switch y := 10; {
case y > 5:
	fmt.Println("y>5")
default:
	fmt.Println("y<=5")
}
```

## 3.6 Tidak ada `goto`... atau ada?

Go sebenarnya **punya** `goto`, tapi sangat jarang dipakai (dan tidak direkomendasikan) karena hampir semua kasus penggunaan `goto` di C++ (keluar nested loop, cleanup resource) sudah tercover oleh labeled break/continue dan `defer` (dibahas di file 04). Modul ini tidak akan membahas `goto` lebih lanjut — kalau kamu benar-benar butuh, sintaksnya adalah `goto Label` dan `Label:`, mirip C++.

## 3.7 Ringkasan mapping cepat C++ → Go

| C++ | Go |
|-----|-----|
| `for(int i=0;i<n;i++)` | `for i := 0; i < n; i++` (identik) |
| `while(cond)` | `for cond` |
| `while(true)` / `for(;;)` | `for {}` |
| `do { ... } while(cond);` | `for { ...; if !cond { break } }` |
| `for (auto& v : arr)` | `for _, v := range arr` |
| `(a > b) ? a : b` | `if/else`, atau builtin `max(a, b)` |
| `switch` dengan `break` manual | `switch` otomatis berhenti, `fallthrough` untuk lanjut |
| `break;` (nested loop, pakai flag/goto) | `break outerLabel` |

Lanjut ke [04-function-dan-closure.md](04-function-dan-closure.md) untuk fungsi, closure, defer, dan rekursi.
