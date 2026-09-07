# 13. Latihan Soal Easy dan Medium

Delapan soal (4 easy, 4 medium) untuk mempraktikkan semua materi file 01-12. **Kerjakan dulu sendiri** sebelum lihat solusi — tutup bagian solusi, coba tulis kode kamu sendiri, baru cocokkan.

Semua solusi di file ini **sudah di-compile dan dijalankan** dengan test case yang tercantum, hasilnya sesuai yang diharapkan.

---

## Easy 1: Palindrome Checker

**Soal:** Diberikan $T$ buah string. Untuk setiap string, tentukan apakah string tersebut adalah palindrome (dibaca sama dari depan maupun belakang), tidak case-sensitive.

**Input:**
```
T
s_1
s_2
...
s_T
```

**Output:** Untuk setiap string, output `YA` kalau palindrome, `BUKAN` kalau bukan.

**Contoh input:**
```
4
katak
level
dunia
racecar
```

**Contoh output:**
```
YA
YA
BUKAN
YA
```

<details>
<summary>Solusi</summary>

```go
package main

import (
	"bufio"
	"fmt"
	"os"
	"strings"
)

func isPalindrome(s string) bool {
	s = strings.ToLower(s)
	i, j := 0, len(s)-1
	for i < j {
		if s[i] != s[j] {
			return false
		}
		i++
		j--
	}
	return true
}

func main() {
	reader := bufio.NewReader(os.Stdin)
	writer := bufio.NewWriter(os.Stdout)
	defer writer.Flush()

	var t int
	fmt.Fscan(reader, &t)
	for tc := 0; tc < t; tc++ {
		var s string
		fmt.Fscan(reader, &s)
		if isPalindrome(s) {
			fmt.Fprintln(writer, "YA")
		} else {
			fmt.Fprintln(writer, "BUKAN")
		}
	}
}
```

**Penjelasan:** Pola **two pointer** dari file 11.6 — satu pointer dari depan (`i`), satu dari belakang (`j`), bergerak saling mendekat. Karena string di Go immutable dan indexing `s[i]` menghasilkan `byte` (file 07.2), perbandingan `s[i] != s[j]` bekerja langsung sebagai perbandingan angka byte, aman untuk ASCII. `strings.ToLower` (file 07.7) menangani case-insensitivity sebelum perbandingan.

</details>

---

## Easy 2: Cek Anagram

**Soal:** Diberikan dua string $s$ dan $t$. Tentukan apakah $t$ adalah anagram dari $s$ (tersusun dari huruf yang sama, jumlah kemunculan tiap huruf sama, urutan bisa berbeda).

**Input:** Dua string dipisah spasi, `s t`.

**Output:** `YES` kalau anagram, `NO` kalau bukan.

**Contoh input 1:** `anagram nagaram` → **Output:** `YES`
**Contoh input 2:** `rat car` → **Output:** `NO`
**Contoh input 3:** `abc ab` → **Output:** `NO`

<details>
<summary>Solusi</summary>

```go
package main

import (
	"bufio"
	"fmt"
	"os"
)

func isAnagram(s, t string) bool {
	if len(s) != len(t) {
		return false
	}
	count := make(map[byte]int)
	for i := 0; i < len(s); i++ {
		count[s[i]]++
		count[t[i]]--
	}
	for _, v := range count {
		if v != 0 {
			return false
		}
	}
	return true
}

func main() {
	reader := bufio.NewReader(os.Stdin)
	writer := bufio.NewWriter(os.Stdout)
	defer writer.Flush()

	var s, t string
	fmt.Fscan(reader, &s, &t)
	if isAnagram(s, t) {
		fmt.Fprintln(writer, "YES")
	} else {
		fmt.Fprintln(writer, "NO")
	}
}
```

**Penjelasan:** Memakai `map[byte]int` sebagai counter frekuensi (bukan `map[T]bool` yang biasa untuk set — di sini kita butuh menyimpan **jumlah**, bukan cuma keberadaan, lihat file 06.6). Trik simpel: increment untuk huruf di `s`, decrement untuk huruf di `t`. Kalau keduanya anagram, semua counter akan balik ke 0. Cek panjang dulu di awal sebagai early-exit — kalau panjang beda, sudah pasti bukan anagram, tidak perlu lanjut hitung.

</details>

---

## Easy 3: Elemen Mayoritas

**Soal:** Diberikan array $n$ integer. Dijamin ada satu elemen yang muncul **lebih dari** $n/2$ kali. Cari elemen tersebut.

**Input:**
```
n
a_1 a_2 ... a_n
```

**Output:** Elemen mayoritas.

**Contoh input:**
```
7
2 2 1 1 1 2 2
```
**Contoh output:** `2` (muncul 4 kali dari 7 elemen, lebih dari 3.5)

<details>
<summary>Solusi</summary>

```go
package main

import (
	"bufio"
	"fmt"
	"os"
)

func majorityElement(arr []int) int {
	count := make(map[int]int)
	n := len(arr)
	for _, v := range arr {
		count[v]++
		if count[v] > n/2 {
			return v
		}
	}
	return -1
}

func main() {
	reader := bufio.NewReader(os.Stdin)
	writer := bufio.NewWriter(os.Stdout)
	defer writer.Flush()

	var n int
	fmt.Fscan(reader, &n)
	arr := make([]int, n)
	for i := range arr {
		fmt.Fscan(reader, &arr[i])
	}
	fmt.Fprintln(writer, majorityElement(arr))
}
```

**Penjelasan:** Pendekatan paling langsung: hitung frekuensi tiap elemen dengan `map[int]int`, begitu ada yang lewat $n/2$, langsung return (early exit, tidak perlu proses seluruh array kalau sudah ketemu). Kompleksitas O(n). (Kalau kamu familiar algoritma Boyer-Moore Voting yang O(n) tanpa map/memori tambahan, itu juga valid dan lebih hemat memori — tapi untuk level easy, solusi map ini sudah cukup dan lebih mudah dipahami.)

</details>

---

## Easy 4: Cari Maksimum dan Kedua Terbesar

**Soal:** Diberikan array $n$ integer ($n \ge 2$). Cari nilai terbesar dan terbesar kedua (boleh bernilai sama kalau ada duplikat, tapi berbeda posisi/rank, bukan berbeda posisi index tunggal yang sama).

**Input:**
```
n
a_1 a_2 ... a_n
```

**Output:** Dua angka: terbesar dan terbesar kedua.

**Contoh input:**
```
5
1 2 3 4 5
```
**Contoh output:** `5 4`

<details>
<summary>Solusi</summary>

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
	defer writer.Flush()

	var n int
	fmt.Fscan(reader, &n)
	arr := make([]int, n)
	for i := range arr {
		fmt.Fscan(reader, &arr[i])
	}

	first, second := -1<<62, -1<<62
	for _, v := range arr {
		if v > first {
			second = first
			first = v
		} else if v > second {
			second = v
		}
	}
	fmt.Fprintln(writer, first, second)
}
```

**Penjelasan:** Pendekatan single-pass O(n) tanpa perlu sorting. `-1<<62` dipakai sebagai representasi "negatif tak terhingga" (aman karena `int` 64-bit — lihat file 02.4) sebagai nilai awal, memastikan angka apapun dari input (termasuk yang negatif) akan langsung menggantikannya. Logikanya: setiap elemen baru dicek dulu apakah lebih besar dari `first` (kalau iya, `first` lama "turun jabatan" jadi `second`), kalau tidak, baru dicek apakah cukup besar untuk jadi `second` baru.

</details>

---

## Medium 1: Jarak Terpendek di Grid (BFS)

**Soal:** Diberikan grid $n \times m$ berisi karakter `.` (jalan) dan `#` (tembok). Cari jarak terpendek (jumlah langkah) dari sudut kiri-atas $(0,0)$ ke sudut kanan-bawah $(n-1,m-1)$, hanya bisa bergerak ke 4 arah (atas/bawah/kiri/kanan). Kalau tidak ada jalan, output `-1`.

**Input:**
```
n m
baris_1
baris_2
...
baris_n
```

**Contoh input:**
```
5 5
.....
.###.
.#...
.#.#.
...#.
```
**Contoh output:** `8`

<details>
<summary>Solusi</summary>

```go
package main

import (
	"bufio"
	"fmt"
	"os"
)

func shortestPath(grid []string, n, m int) int {
	if grid[0][0] == '#' || grid[n-1][m-1] == '#' {
		return -1
	}
	dist := make([][]int, n)
	for i := range dist {
		dist[i] = make([]int, m) // WAJIB alokasi per baris (file 05.6)
		for j := range dist[i] {
			dist[i][j] = -1 // -1 berarti "belum dikunjungi"
		}
	}
	dist[0][0] = 0

	type Point struct{ R, C int }
	queue := []Point{{0, 0}}
	dr := []int{-1, 1, 0, 0}
	dc := []int{0, 0, -1, 1}

	for len(queue) > 0 {
		cur := queue[0]
		queue = queue[1:]
		for k := 0; k < 4; k++ {
			nr, nc := cur.R+dr[k], cur.C+dc[k]
			if nr < 0 || nr >= n || nc < 0 || nc >= m {
				continue
			}
			if grid[nr][nc] == '#' || dist[nr][nc] != -1 {
				continue
			}
			dist[nr][nc] = dist[cur.R][cur.C] + 1
			queue = append(queue, Point{nr, nc})
		}
	}
	return dist[n-1][m-1]
}

func main() {
	reader := bufio.NewReader(os.Stdin)
	writer := bufio.NewWriter(os.Stdout)
	defer writer.Flush()

	var n, m int
	fmt.Fscan(reader, &n, &m)
	grid := make([]string, n)
	for i := range grid {
		fmt.Fscan(reader, &grid[i])
	}
	fmt.Fprintln(writer, shortestPath(grid, n, m))
}
```

**Penjelasan:** BFS klasik (file 11.3) di atas grid. Poin-poin penting yang menyatukan banyak materi modul ini:
- `dist` sebagai slice 2D **wajib** dialokasikan per baris dengan `make()` di dalam loop (file 05.6) — kalau tidak, semua baris akan saling terhubung secara tidak sengaja.
- Struct kecil `Point{R, C}` dipakai sebagai elemen queue (file 08.1) — lebih rapi dibanding dua slice paralel.
- Array `dr`/`dc` adalah trik umum CP untuk generate 4 arah tetangga tanpa menulis 4 blok kode berulang.
- `queue = queue[1:]` untuk dequeue adalah O(1) (file 05.3, 11.3) — aman dipakai walau terlihat seperti "membuang elemen depan".
- Nilai `-1` di `dist` dipakai ganda: sekaligus sebagai "belum dikunjungi" DAN kondisi silang cek `!= -1` untuk skip yang sudah dikunjungi — pola umum pengganti `visited []bool` terpisah.

</details>

---

## Medium 2: Coin Change — Jumlah Koin Minimum

**Soal:** Diberikan $n$ jenis koin dan target `amount`. Tiap jenis koin boleh dipakai berkali-kali (unlimited supply). Cari **jumlah koin minimum** untuk mencapai `amount` persis. Kalau tidak mungkin, output `-1`.

**Input:**
```
n amount
coin_1 coin_2 ... coin_n
```

**Contoh input 1:**
```
3 11
1 2 5
```
**Contoh output 1:** `3` (5+5+1)

**Contoh input 2:**
```
1 3
2
```
**Contoh output 2:** `-1` (tidak mungkin mencapai 3 hanya dengan koin bernilai 2)

<details>
<summary>Solusi</summary>

```go
package main

import (
	"bufio"
	"fmt"
	"os"
)

func coinChange(coins []int, amount int) int {
	const INF = 1 << 30
	dp := make([]int, amount+1)
	for i := 1; i <= amount; i++ {
		dp[i] = INF
	}
	dp[0] = 0
	for i := 1; i <= amount; i++ {
		for _, c := range coins {
			if c <= i && dp[i-c]+1 < dp[i] {
				dp[i] = dp[i-c] + 1
			}
		}
	}
	if dp[amount] == INF {
		return -1
	}
	return dp[amount]
}

func main() {
	reader := bufio.NewReader(os.Stdin)
	writer := bufio.NewWriter(os.Stdout)
	defer writer.Flush()

	var n, amount int
	fmt.Fscan(reader, &n, &amount)
	coins := make([]int, n)
	for i := range coins {
		fmt.Fscan(reader, &coins[i])
	}
	fmt.Fprintln(writer, coinChange(coins, amount))
}
```

**Penjelasan:** DP 1D bottom-up (file 11.9). `dp[i]` = jumlah koin minimum untuk mencapai nilai `i`. `dp[0] = 0` (basis: butuh 0 koin untuk mencapai 0). Untuk setiap `i` dari 1 sampai `amount`, coba semua jenis koin `c` — kalau `c <= i`, berarti kita bisa "datang" ke nilai `i` dari `i-c` dengan menambah 1 koin bernilai `c`. `INF = 1<<30` dipakai sebagai representasi "belum bisa dicapai" (cukup besar untuk tidak tertukar dengan jawaban valid, tapi cukup kecil untuk tidak overflow saat ditambah 1 berulang).

</details>

---

## Medium 3: Aggressive Cows (Binary Search on Answer)

**Soal:** Diberikan $n$ posisi kandang di garis lurus dan $c$ ekor sapi. Tempatkan semua $c$ sapi di kandang-kandang tersebut (satu kandang maksimal satu sapi) sedemikian hingga **jarak minimum antar sapi manapun dibuat sebesar mungkin**. Cari jarak minimum terbesar yang bisa dicapai.

Ini soal klasik yang **wajib** dikenali sebagai pola binary search on answer (file 11.5) — soal tidak secara eksplisit minta "cari nilai X", tapi mengoptimalkan sesuatu yang bisa dicek monotonisitasnya.

**Input:**
```
n c
pos_1 pos_2 ... pos_n
```

**Contoh input:**
```
5 3
1 2 4 8 9
```
**Contoh output:** `3`

(Penempatan optimal: sapi di posisi 1, 4, 8 — jarak minimum antar sapi adalah 3.)

<details>
<summary>Solusi</summary>

```go
package main

import (
	"bufio"
	"fmt"
	"os"
	"sort"
)

// cek: apakah mungkin menempatkan c sapi dengan jarak minimum >= minDist?
func canPlace(positions []int, c int, minDist int) bool {
	count := 1
	lastPos := positions[0]
	for i := 1; i < len(positions); i++ {
		if positions[i]-lastPos >= minDist {
			count++
			lastPos = positions[i]
			if count >= c {
				return true
			}
		}
	}
	return count >= c
}

func aggressiveCows(positions []int, c int) int {
	sort.Ints(positions)
	lo, hi := 0, positions[len(positions)-1]-positions[0]
	for lo < hi {
		mid := lo + (hi-lo+1)/2 // bias ke atas -- kita cari batas TRUE terbesar
		if canPlace(positions, c, mid) {
			lo = mid
		} else {
			hi = mid - 1
		}
	}
	return lo
}

func main() {
	reader := bufio.NewReader(os.Stdin)
	writer := bufio.NewWriter(os.Stdout)
	defer writer.Flush()

	var n, c int
	fmt.Fscan(reader, &n, &c)
	positions := make([]int, n)
	for i := range positions {
		fmt.Fscan(reader, &positions[i])
	}
	fmt.Fprintln(writer, aggressiveCows(positions, c))
}
```

**Penjelasan:** Ini contoh nyata **binary search on answer** (file 11.5). Perhatikan: kita **tidak** binary search di array `positions`, kita binary search di **ruang jawaban** (jarak minimum, dari 0 sampai `max-min`). Fungsi `canPlace(minDist)` bersifat monoton: kalau jarak minimum kecil selalu mungkin ditempatkan, semakin besar jaraknya semakin sulit — begitu `canPlace` return `false` untuk suatu `minDist`, semua `minDist` yang lebih besar juga pasti `false`. Ini pola `true,true,...,true,false,false,...,false`, kebalikan dari contoh `lowerBound` di file 11.5 (yang mencari batas awal `true`), makanya di sini kita cari batas **akhir** `true` — makanya `mid := lo + (hi-lo+1)/2` (bias ke atas) dan `lo = mid` (bukan `mid+1`) saat kondisi terpenuhi.

**Ini variasi penting dari template binary search yang perlu kamu kenali**: soal binary search on answer punya dua "bentuk" tergantung arah monotonisitasnya (cari batas awal `true` vs cari batas akhir `true`), dan kamu harus sesuaikan arah bias `mid` dan update `lo`/`hi` sesuai kasusnya.

</details>

---

## Medium 4: Merge Intervals

**Soal:** Diberikan $n$ interval berbentuk $[start, end]$. Gabungkan semua interval yang saling tumpang tindih (overlap) atau bersentuhan. Output jumlah interval hasil, lalu tiap interval hasil (urut berdasarkan `start`).

**Input:**
```
n
start_1 end_1
start_2 end_2
...
```

**Contoh input:**
```
4
1 3
2 6
8 10
15 18
```
**Contoh output:**
```
3
1 6
8 10
15 18
```

<details>
<summary>Solusi</summary>

```go
package main

import (
	"bufio"
	"fmt"
	"os"
	"sort"
)

type Interval struct{ Start, End int }

func mergeIntervals(intervals []Interval) []Interval {
	if len(intervals) == 0 {
		return intervals
	}
	sort.Slice(intervals, func(i, j int) bool {
		return intervals[i].Start < intervals[j].Start
	})
	result := []Interval{intervals[0]}
	for _, cur := range intervals[1:] {
		last := &result[len(result)-1] // pointer ke elemen terakhir, supaya bisa dimodifikasi langsung
		if cur.Start <= last.End {
			if cur.End > last.End {
				last.End = cur.End
			}
		} else {
			result = append(result, cur)
		}
	}
	return result
}

func main() {
	reader := bufio.NewReader(os.Stdin)
	writer := bufio.NewWriter(os.Stdout)
	defer writer.Flush()

	var n int
	fmt.Fscan(reader, &n)
	intervals := make([]Interval, n)
	for i := range intervals {
		fmt.Fscan(reader, &intervals[i].Start, &intervals[i].End)
	}

	merged := mergeIntervals(intervals)
	fmt.Fprintln(writer, len(merged))
	for _, iv := range merged {
		fmt.Fprintln(writer, iv.Start, iv.End)
	}
}
```

**Penjelasan:** Sort dulu berdasarkan `Start` pakai `sort.Slice` dengan comparator custom (file 10.1), lalu sapu sekali dari kiri ke kanan. Trik penting: `last := &result[len(result)-1]` mengambil **pointer** ke elemen terakhir di `result` (file 08.4), supaya `last.End = cur.End` benar-benar mengubah elemen di dalam slice `result`, bukan mengubah copy lokal yang tidak berefek (kalau kamu tulis `last := result[len(result)-1]` tanpa `&`, itu akan jadi copy struct — file 08.2 — dan modifikasinya tidak akan terlihat di `result`). Ini juga contoh nyata kenapa penting paham value vs pointer semantics dari file 08.

</details>

---

## Rekap: materi apa yang dipakai di soal mana

| Soal | Materi utama yang dipakai |
|------|---------------------------|
| Easy 1 (Palindrome) | Two pointer, string indexing (file 07, 11.6) |
| Easy 2 (Anagram) | Map sebagai counter (file 06.6) |
| Easy 3 (Mayoritas) | Map sebagai counter, early exit |
| Easy 4 (Max & 2nd Max) | Single-pass tracking, konstanta besar (file 02) |
| Medium 1 (BFS Grid) | BFS, slice 2D, struct kecil sebagai elemen queue (file 05, 08, 11.3) |
| Medium 2 (Coin Change) | DP 1D bottom-up (file 11.9) |
| Medium 3 (Aggressive Cows) | Binary search on answer, sort (file 10, 11.5) |
| Medium 4 (Merge Intervals) | Sort dengan comparator custom, pointer ke elemen slice (file 08.4, 10.1) |

Kalau kamu bisa mengerjakan (atau minimal memahami sepenuhnya) kedelapan soal di atas, kamu sudah siap mengerjakan soal-soal easy dan medium di online judge manapun menggunakan Go. Lanjut ke [14-referensi-cepat-cpp-vs-go.md](14-referensi-cepat-cpp-vs-go.md) untuk cheat sheet yang bisa kamu buka saat contest sungguhan.
