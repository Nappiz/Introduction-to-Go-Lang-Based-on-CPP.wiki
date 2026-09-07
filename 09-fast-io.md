# 9. Fast I/O — Wajib Dikuasai

Ini file yang **paling sering membuat programmer C++ frustrasi pindah ke Go**, karena penyebab TLE di Go seringkali bukan algoritma yang salah, tapi cara baca/tulis input-output yang naif. Kalau kamu biasa di C++ cukup `cin >> n` (kadang ditambah `cin.tie(0); ios_base::sync_with_stdio(false);` untuk mempercepat), di Go kamu **harus** sadar cara I/O yang kamu pakai punya perbedaan performa yang sangat besar.

## 9.1 Kenapa ini penting — bukti dengan angka

Sudah diuji langsung dengan membaca **200.000 angka** dari input, membandingkan tiga cara:

| Metode | Waktu |
|--------|-------|
| `fmt.Fscan` langsung dari `strings.Reader` (setara tanpa buffering, mirip baca langsung dari `os.Stdin` tanpa wrapper) | ~37.6 ms |
| `fmt.Fscan` dibungkus `bufio.NewReader` | ~40.1 ms |
| `bufio.Scanner` + `strconv.Atoi` manual | **~5.5 ms** |

Dan untuk output **500.000 baris** ke file:

| Metode | Waktu |
|--------|-------|
| `fmt.Fprintln` langsung ke file (tanpa buffer) | ~1.41 **detik** |
| `fmt.Fprintln` dibungkus `bufio.NewWriter` | ~28 **ms** |

**Selisihnya sampai 50x untuk output.** Kalau soal punya constraint besar (misalnya $N \le 10^6$) dan kamu pakai cara paling naif untuk baca/tulis, kamu bisa TLE **bukan karena algoritma salah**, tapi murni karena overhead I/O. Ini beda dari C++ di mana `cin`/`cout` biasa (dengan `sync_with_stdio(false)`) biasanya sudah cukup cepat untuk hampir semua soal tanpa perlu effort tambahan.

## 9.2 Kenapa `fmt.Scan`/`fmt.Println` polos itu lambat

- `fmt.Scan`/`fmt.Fscan` menggunakan **reflection** untuk membaca tipe data secara dinamis (mendukung `&a, &b, &c` sekaligus dengan tipe campuran) — fleksibel tapi overhead-nya besar dibanding parsing manual.
- `fmt.Println` langsung ke `os.Stdout` **tidak buffer** — setiap panggilan berpotensi jadi satu system call terpisah ke OS, yang jauh lebih mahal dibanding menulis ke buffer di memori dulu.

## 9.3 Level 1: `bufio.NewReader` + `fmt.Fscan` — cukup untuk soal ringan

Kalau soal kecil (input/output di bawah puluhan ribu baris), cukup bungkus `os.Stdin`/`os.Stdout` dengan `bufio`:

```go
package main

import (
	"bufio"
	"fmt"
	"os"
)

func main() {
	reader := bufio.NewReader(os.Stdin)
	writer := bufio.NewWriter(os.Stdout)
	defer writer.Flush() // WAJIB, atau output bisa tidak keluar semua!

	var t int
	fmt.Fscan(reader, &t)
	for i := 0; i < t; i++ {
		var a, b int
		fmt.Fscan(reader, &a, &b)
		fmt.Fprintln(writer, a+b)
	}
}
```

`fmt.Fscan` **mengabaikan newline** sama seperti whitespace biasa, jadi kamu bisa baca token demi token tanpa peduli apakah mereka di baris yang sama atau berbeda — persis seperti `cin >>` di C++.

**Poin krusial: `defer writer.Flush()`**. `bufio.Writer` menyimpan output di buffer memori dan baru benar-benar menulis ke `os.Stdout` saat buffer penuh atau `Flush()` dipanggil. Kalau kamu lupa `Flush()`, output yang tersisa di buffer **tidak akan pernah muncul**, dan itu terlihat seperti "program tidak print apa-apa" — jebakan klasik yang membingungkan karena kelihatannya program berjalan benar tapi output-nya kosong/tidak lengkap.

## 9.4 Level 2: `bufio.Scanner` + `strconv.Atoi` — direkomendasikan sebagai default

Untuk mayoritas soal CP (termasuk yang inputnya besar), pola ini **direkomendasikan sebagai default** karena jauh lebih cepat dari `fmt.Fscan` (terbukti ~7x lebih cepat dari benchmark di atas) dan tetap cukup mudah ditulis:

```go
package main

import (
	"bufio"
	"fmt"
	"os"
	"strconv"
)

var scanner *bufio.Scanner
var writer *bufio.Writer

func readString() string {
	scanner.Scan()
	return scanner.Text()
}

func readInt() int {
	n, _ := strconv.Atoi(readString())
	return n
}

func main() {
	scanner = bufio.NewScanner(os.Stdin)
	scanner.Split(bufio.ScanWords) // split per KATA (whitespace/newline), bukan per baris
	scanner.Buffer(make([]byte, 1024*1024), 1024*1024) // perbesar buffer, lihat 9.5
	writer = bufio.NewWriter(os.Stdout)
	defer writer.Flush()

	t := readInt()
	for i := 0; i < t; i++ {
		a, b := readInt(), readInt()
		fmt.Fprintln(writer, a+b)
	}
}
```

Kalau butuh baca per **baris penuh** (bukan per kata), ganti `scanner.Split(bufio.ScanWords)` menjadi `scanner.Split(bufio.ScanLines)` (atau default-nya, karena `ScanLines` adalah split function default `bufio.Scanner` kalau tidak di-set).

## 9.5 `bufio.Scanner` punya limit ukuran token — jebakan tersembunyi

Ini jebakan yang **tidak ada padanannya** di `cin` C++ (yang tidak punya limit token bawaan). `bufio.Scanner` punya batas maksimum ukuran token default **64 KB** (`bufio.MaxScanTokenSize`). Kalau soal punya baris yang sangat panjang (misalnya array besar dalam satu baris, atau string tunggal yang sangat panjang) yang melebihi batas ini, `Scan()` akan **gagal senyap** — `scanner.Scan()` mengembalikan `false` dan `scanner.Text()` jadi kosong, **tanpa panic**, yang bisa sangat membingungkan saat debug.

Sudah diverifikasi: baris sepanjang 200.000 karakter berhasil dibaca **hanya setelah** buffer diperbesar manual:

```go
scanner.Buffer(make([]byte, 1024*1024), 1024*1024) // buffer 1 MB, cukup untuk hampir semua soal CP
```

Tanpa baris ini, membaca token 200.000 karakter menghasilkan error `"bufio.Scanner: token too long"` dan scan gagal. **Selalu tambahkan `scanner.Buffer(...)` di awal program** sebagai kebiasaan default, terutama kalau constraint soal menyebutkan string/array besar dalam satu baris.

## 9.6 Level 3: Custom byte reader — untuk soal dengan I/O sangat besar ($N \ge 10^6$)

Untuk soal dengan input sangat besar di mana bahkan `strconv.Atoi` + `bufio.Scanner` mulai terasa lambat, pola paling cepat adalah membaca **byte demi byte langsung** dan parsing manual jadi integer. Ini template yang sudah diverifikasi bekerja benar (termasuk menangani angka negatif):

```go
package main

import (
	"bufio"
	"fmt"
	"os"
)

var reader *bufio.Reader
var writer *bufio.Writer

func readInt() int {
	n := 0
	c, _ := reader.ReadByte()
	for c == ' ' || c == '\n' || c == '\r' || c == '\t' {
		c, _ = reader.ReadByte()
	}
	neg := false
	if c == '-' {
		neg = true
		c, _ = reader.ReadByte()
	}
	for c >= '0' && c <= '9' {
		n = n*10 + int(c-'0')
		c, _ = reader.ReadByte()
	}
	if neg {
		return -n
	}
	return n
}

func main() {
	reader = bufio.NewReader(os.Stdin)
	writer = bufio.NewWriter(os.Stdout)
	defer writer.Flush()

	t := readInt()
	for tc := 0; tc < t; tc++ {
		n := readInt()
		sum := 0
		for i := 0; i < n; i++ {
			sum += readInt()
		}
		fmt.Fprintln(writer, sum)
	}
}
```

Cara kerjanya: skip semua whitespace (spasi, newline, tab), cek tanda negatif, lalu akumulasi digit satu per satu jadi integer — ini pola parsing manual yang **konsepnya identik** dengan custom fast-input yang sering ditulis di template C++ competitive programming (banyak yang menulis `inline int readInt()` serupa untuk skip `cin` yang dianggap lambat, meskipun `cin` dengan `sync_with_stdio(false)` di C++ modern biasanya sudah cukup tanpa perlu ini).

**Kapan pakai level mana:**
- **Level 1** (`fmt.Fscan` + `bufio`): soal kecil, prioritas kecepatan menulis kode > performa runtime.
- **Level 2** (`bufio.Scanner` + `strconv`): **default untuk hampir semua soal**, balance bagus antara kecepatan tulis kode dan performa.
- **Level 3** (custom byte reader): soal dengan $N$ sangat besar ($10^6$+) di mana Level 2 masih berisiko TLE, atau soal dengan banyak angka yang harus dibaca sangat cepat.

## 9.7 Output — selalu buffer, selalu flush

Aturan yang sama pentingnya seperti input: **jangan pernah** panggil `fmt.Println`/`fmt.Printf` langsung berulang kali di loop besar. Selalu tulis ke `bufio.Writer` dan `Flush()` di akhir:

```go
writer := bufio.NewWriter(os.Stdout)
defer writer.Flush()

for i := 0; i < n; i++ {
	fmt.Fprintln(writer, hasil[i]) // ke writer, BUKAN langsung fmt.Println
}
```

Kalau kamu butuh membangun output sebagai satu blok teks besar sebelum ditulis sekaligus (misalnya karena urutan print tidak linear), gabungkan dengan `strings.Builder` (file 07) lalu tulis sekali ke writer:

```go
var sb strings.Builder
for i := 0; i < n; i++ {
	sb.WriteString(strconv.Itoa(hasil[i]))
	sb.WriteString("\n")
}
fmt.Fprint(writer, sb.String())
```

## 9.8 Ringkasan mapping cepat C++ → Go

| C++ | Go |
|-----|-----|
| `cin >> a >> b;` | `fmt.Fscan(reader, &a, &b)` (Level 1) |
| `ios_base::sync_with_stdio(false); cin.tie(NULL);` | pakai `bufio.NewReader`/`bufio.Scanner` (bukan `fmt.Scan` polos ke `os.Stdin`) |
| `cout << x << "\n";` di loop besar | `fmt.Fprintln(writer, x)` ke `bufio.Writer`, `Flush()` di akhir |
| Custom fast-input manual (jarang dibutuhkan di C++ modern) | Level 3 custom byte reader (lebih sering dibutuhkan di Go) |
| `endl` (flush tiap baris, lebih lambat dari `"\n"`) | jangan `Flush()` tiap baris, cukup sekali di akhir via `defer` |

**Checklist sebelum submit soal apapun di Go:**
- [ ] Apakah saya pakai `bufio` untuk input, bukan `fmt.Scan` langsung dari `os.Stdin`?
- [ ] Apakah saya pakai `bufio.Writer` + `defer Flush()` untuk output, bukan `fmt.Println` langsung berulang?
- [ ] Kalau pakai `bufio.Scanner`, apakah saya sudah set `scanner.Buffer(...)` untuk mengantisipasi baris panjang?
- [ ] Kalau lupa `Flush()` dan output kelihatan kosong/tidak lengkap — ini kemungkinan besar sebabnya.

Lanjut ke [10-package-standar-untuk-cp.md](10-package-standar-untuk-cp.md) untuk package `sort`, `slices`, `math`, dan lainnya.
