# 26. Latihan Soal Backend dan Concurrency

Delapan soal untuk mempraktikkan materi file 15-25, dengan fokus khusus pada concurrency (sesuai kebutuhan modul ini). **Kerjakan dulu sendiri** — tutup bagian solusi, coba tulis kode kamu sendiri, jalankan dengan `-race`, baru cocokkan.

Semua solusi di file ini **sudah di-compile dan dijalankan** (termasuk dengan `go run -race`), hasilnya sesuai yang dicantumkan. Untuk soal yang membahas bug (deadlock/race), **versi bermasalahnya juga sudah benar-benar dijalankan** untuk memastikan gejalanya seperti yang dijelaskan — bukan cuma "seharusnya begitu secara teori".

---

## Soal 1: Rate Limiter dari Nol (Token Bucket)

**Soal:** Implementasikan rate limiter bergaya *token bucket* **tanpa** memakai `golang.org/x/time/rate` (file 21.6) — kali ini tulis sendiri dari primitif dasar. Struct `TokenBucket` harus punya method `Allow() bool` yang mengembalikan `true` kalau request boleh lewat (dan mengurangi satu token), `false` kalau bucket kosong. Bucket punya kapasitas maksimum dan mengisi ulang dengan rate tertentu (token per detik) secara berkelanjutan (bukan sekali per detik dalam blok, tapi proporsional terhadap waktu yang berlalu).

**Kebutuhan:** Aman dipanggil dari banyak goroutine sekaligus (harus pakai mutex).

<details>
<summary>Solusi</summary>

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

type TokenBucket struct {
	mu         sync.Mutex
	tokens     float64
	maxTokens  float64
	refillRate float64 // token per detik
	lastRefill time.Time
}

func NewTokenBucket(maxTokens, refillRate float64) *TokenBucket {
	return &TokenBucket{
		tokens:     maxTokens,
		maxTokens:  maxTokens,
		refillRate: refillRate,
		lastRefill: time.Now(),
	}
}

func (b *TokenBucket) Allow() bool {
	b.mu.Lock()
	defer b.mu.Unlock()

	now := time.Now()
	elapsed := now.Sub(b.lastRefill).Seconds()
	b.tokens += elapsed * b.refillRate
	if b.tokens > b.maxTokens {
		b.tokens = b.maxTokens
	}
	b.lastRefill = now

	if b.tokens >= 1 {
		b.tokens--
		return true
	}
	return false
}

func main() {
	bucket := NewTokenBucket(3, 2) // kapasitas 3, isi ulang 2 token/detik

	fmt.Println("--- 5 percobaan beruntun (tanpa delay) ---")
	for i := 1; i <= 5; i++ {
		fmt.Printf("percobaan %d: allowed=%v\n", i, bucket.Allow())
	}

	fmt.Println("--- tunggu 1 detik (harus isi ulang ~2 token) ---")
	time.Sleep(1 * time.Second)
	for i := 1; i <= 3; i++ {
		fmt.Printf("percobaan %d: allowed=%v\n", i, bucket.Allow())
	}
}
```

**Output aktual:**
```
--- 5 percobaan beruntun (tanpa delay) ---
percobaan 1: allowed=true
percobaan 2: allowed=true
percobaan 3: allowed=true
percobaan 4: allowed=false
percobaan 5: allowed=false
--- tunggu 1 detik (harus isi ulang ~2 token) ---
percobaan 1: allowed=true
percobaan 2: allowed=true
percobaan 3: allowed=false
```

**Penjelasan:** Kapasitas 3 berarti 3 percobaan pertama beruntun lolos, sisanya ditolak (bucket kosong). Setelah 1 detik, refill rate 2/detik mengisi ulang **2 token** (bukan langsung penuh ke 3) — makanya 2 percobaan berikutnya lolos, percobaan ke-3 ditolak lagi. Pola `elapsed := now.Sub(b.lastRefill).Seconds()` menghitung refill **proporsional** terhadap waktu berlalu, bukan cuma "tambah N token tiap tick timer" — ini yang membuatnya akurat walau dipanggil dengan interval tidak teratur.

</details>

---

## Soal 2: Concurrent Batch Processing dengan Batas Konkurensi dan Error Handling

**Soal:** Diberikan slice `[]int`. Proses setiap elemen secara **konkuren** (kuadratkan nilainya), dibatasi maksimum 3 goroutine aktif bersamaan, dengan `results[i]` harus berisi hasil untuk `input[i]` (urutan terjaga). Kalau ada elemen yang gagal diproses (untuk soal ini: elemen kelipatan 4 dianggap "gagal"), kumpulkan **error pertama** yang terjadi tanpa menghentikan pemrosesan elemen lain. Pakai `golang.org/x/sync/errgroup`.

<details>
<summary>Solusi</summary>

```go
package main

import (
	"fmt"

	"golang.org/x/sync/errgroup"
)

func processItem(n int) (int, error) {
	if n%4 == 0 {
		return 0, fmt.Errorf("item %d: gagal diproses (simulasi)", n)
	}
	return n * n, nil
}

func main() {
	items := []int{1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
	results := make([]int, len(items))

	var g errgroup.Group
	g.SetLimit(3) // batasi maksimal 3 goroutine aktif bersamaan

	for i, item := range items {
		g.Go(func() error {
			r, err := processItem(item)
			if err != nil {
				return err // errgroup otomatis simpan error PERTAMA yang muncul
			}
			results[i] = r
			return nil
		})
	}

	err := g.Wait()
	fmt.Println("results:", results)
	fmt.Println("error pertama yang terjadi:", err)
}
```

**Output aktual:**
```
results: [1 4 9 0 25 36 49 0 81 100]
error pertama yang terjadi: item 4: gagal diproses (simulasi)
```

**Penjelasan:** `errgroup.Group` (dari `golang.org/x/sync`, dirawat langsung tim Go) adalah pengganti `sync.WaitGroup` + manual error collection: `g.Go(fn)` menjalankan `fn` di goroutine baru, `g.SetLimit(n)` membatasi konkurensi (mirip semaphore file 21.1, tapi bawaan library), dan `g.Wait()` menunggu semua selesai **sekaligus** mengembalikan error **pertama** yang terjadi (kalau ada). Item 4 dan 8 (kelipatan 4) gagal, hasilnya tetap `0` di posisi itu (zero value, tidak pernah di-assign), tapi item lain **tetap diproses** — errgroup tidak membatalkan pekerjaan yang sudah berjalan hanya karena satu gagal (kalau kamu butuh itu, `errgroup` juga punya `WithContext` yang membatalkan context begitu ada error, dipakai kalau memang mau semua berhenti begitu satu gagal).

</details>

---

## Soal 3: Temukan dan Perbaiki Deadlock

**Soal:** Kode berikut **deadlock**. Temukan sebabnya dan perbaiki.

```go
package main

import "fmt"

func produce(ch chan int, n int) {
	for i := 0; i < n; i++ {
		ch <- i
	}
}

func main() {
	ch := make(chan int)
	go produce(ch, 5)

	for v := range ch {
		fmt.Println("terima:", v)
	}
	fmt.Println("selesai")
}
```

<details>
<summary>Solusi</summary>

**Menjalankan kode bermasalah di atas, hasil aktualnya:**
```
terima: 0
terima: 1
terima: 2
terima: 3
terima: 4
fatal error: all goroutines are asleep - deadlock!
goroutine 1 [chan receive]:
main.main()
        .../main.go:17 +0xdf
exit status 2
```

**Sebabnya:** `produce` mengirim 5 nilai ke `ch` lalu **selesai** tanpa memanggil `close(ch)`. `for v := range ch` di `main` terus menunggu nilai berikutnya (atau sinyal channel ditutup) yang **tidak akan pernah datang** — `produce` sudah selesai total, tidak ada goroutine lain yang bisa mengirim atau menutup `ch`. Ini persis pola dari file 19.4: `range` atas channel berhenti otomatis **hanya** kalau channel di-`close`.

**Perbaikan** — tambahkan `close(ch)` setelah semua data terkirim:
```go
func produce(ch chan int, n int) {
	defer close(ch) // FIX
	for i := 0; i < n; i++ {
		ch <- i
	}
}
```

**Output setelah diperbaiki (diverifikasi, `go run -race`, bersih):**
```
terima: 0
terima: 1
terima: 2
terima: 3
terima: 4
selesai
```

**Poin pembelajaran:** setiap kali kamu menulis fungsi yang **mengirim** ke channel dan penerimanya memakai `range`, tanyakan "siapa yang menutup channel ini, dan apakah dia pasti dipanggil?" `defer close(ch)` tepat di awal fungsi pengirim adalah pola paling aman — mirip `defer mu.Unlock()` tepat setelah `Lock()` (file 20.3).

</details>

---

## Soal 4: Temukan dan Perbaiki Race Condition

**Soal:** Kode berikut kadang menghasilkan output yang benar, kadang crash. Temukan sebabnya dan perbaiki.

```go
package main

import (
	"fmt"
	"sync"
)

type WordCounter struct {
	counts map[string]int
}

func NewWordCounter() *WordCounter {
	return &WordCounter{counts: make(map[string]int)}
}

func (w *WordCounter) Add(word string) {
	w.counts[word]++
}

func main() {
	wc := NewWordCounter()
	words := []string{"go", "rust", "go", "python", "go", "rust"}

	var wg sync.WaitGroup
	for _, word := range words {
		wg.Add(1)
		go func(w string) {
			defer wg.Done()
			wc.Add(w)
		}(word)
	}
	wg.Wait()

	fmt.Println(wc.counts)
}
```

<details>
<summary>Solusi</summary>

**Ini kasus nyata yang sudah diverifikasi berkali-kali** (bukan cuma teori): dijalankan 8 kali **tanpa** `-race`, **6 dari 8** kali terlihat "baik-baik saja" (`map[go:3 python:1 rust:2]`), tapi **2 dari 8** kali benar-benar **crash**:
```
fatal error: concurrent map writes

goroutine 10 [running]:
internal/runtime/maps.fatal(...)
	.../runtime/panic.go:1046 +0x18
main.(*WordCounter).Add(...)
	.../main.go:18
main.main.func1(...)
	.../main.go:30 +0x65
```

Dan dengan `go run -race`, **selalu** terdeteksi (bahkan pada run yang "kelihatan" menghasilkan angka benar):
```
WARNING: DATA RACE
Read at 0x00c0000281e0 by goroutine 10:
  runtime.mapaccess1_faststr()
...
Found 3 data race(s)
```

**Sebabnya:** `w.counts[word]++` di method `Add` diakses dari **6 goroutine berbeda** secara bersamaan **tanpa sinkronisasi apapun**. Map di Go (ingat file 06 modul CP dan file 20.1) **bukan** aman diakses konkuren — beberapa goroutine yang sama-sama menulis ke map yang sama bisa merusak struktur internal map itu, yang **kadang** cukup parah untuk memicu crash langsung (`fatal error: concurrent map writes` — ini beda dari panic biasa, bahkan **tidak bisa** ditangkap `recover`, karena ini pengecekan runtime tingkat rendah, bukan panic aplikasi biasa).

**Perbaikan** — lindungi akses map dengan `sync.Mutex` (pola yang sama sejak file 16):
```go
type WordCounter struct {
	mu     sync.Mutex
	counts map[string]int
}

func (w *WordCounter) Add(word string) {
	w.mu.Lock()
	defer w.mu.Unlock()
	w.counts[word]++
}
```

**Output setelah diperbaiki (diverifikasi 5x dengan `-race`, konsisten selalu benar):**
```
map[go:3 python:1 rust:2]
```

**Poin pembelajaran paling penting dari soal ini:** kode yang **kelihatan** jalan benar saat dites manual beberapa kali **tidak** membuktikan kode itu aman. 6 dari 8 run "lolos" secara visual padahal race detector membuktikan **race terjadi di semua run**, cuma kadang gejalanya (crash atau hasil salah) tidak sempat muncul. Inilah kenapa file 20.2 dan 24.6 menegaskan `-race` **wajib**, bukan opsional, untuk kode concurrent — jangan pernah menyimpulkan "kodenya aman" hanya dari beberapa kali run yang kelihatan baik.

</details>

---

## Soal 5: Agregasi Data Konkuren dengan Timeout Keseluruhan

**Soal:** Diberikan daftar ID produk. Untuk setiap ID, panggil `fetchPrice(ctx, id)` (simulasi API eksternal, tersedia sebagai fungsi terpisah, latensinya bervariasi) secara **konkuren**. Kumpulkan **total harga** dari yang berhasil, dan **daftar ID yang gagal** (termasuk yang gagal karena timeout keseluruhan tercapai sebelum sempat selesai). Seluruh proses dibatasi satu timeout keseluruhan (bukan timeout per-item).

<details>
<summary>Solusi</summary>

```go
package main

import (
	"context"
	"fmt"
	"sync"
	"time"
)

func fetchPrice(ctx context.Context, productID int) (float64, error) {
	delay := time.Duration(50+productID*20) * time.Millisecond
	select {
	case <-time.After(delay):
		return float64(productID) * 1000, nil
	case <-ctx.Done():
		return 0, ctx.Err()
	}
}

func FetchAllPrices(productIDs []int, timeout time.Duration) (total float64, failed []int) {
	ctx, cancel := context.WithTimeout(context.Background(), timeout)
	defer cancel()

	var mu sync.Mutex
	var wg sync.WaitGroup

	for _, id := range productIDs {
		wg.Add(1)
		go func(productID int) {
			defer wg.Done()
			price, err := fetchPrice(ctx, productID)

			mu.Lock()
			defer mu.Unlock()
			if err != nil {
				failed = append(failed, productID)
				return
			}
			total += price
		}(id)
	}

	wg.Wait()
	return total, failed
}

func main() {
	productIDs := []int{1, 2, 3, 4, 5}

	fmt.Println("--- timeout cukup panjang (semua harus sukses) ---")
	total, failed := FetchAllPrices(productIDs, 500*time.Millisecond)
	fmt.Printf("total: %.0f, failed: %v\n", total, failed)

	fmt.Println("--- timeout terlalu pendek (beberapa harus gagal) ---")
	total2, failed2 := FetchAllPrices(productIDs, 100*time.Millisecond)
	fmt.Printf("total: %.0f, failed: %v\n", total2, failed2)
}
```

**Output aktual:**
```
--- timeout cukup panjang (semua harus sukses) ---
total: 15000, failed: []
--- timeout terlalu pendek (beberapa harus gagal) ---
total: 3000, failed: [3 5 4]
```

**Penjelasan:** Latensi tiap produk adalah `50 + id*20` ms — produk 1 (70ms), 2 (90ms), 3 (110ms), 4 (130ms), 5 (150ms). Dengan timeout 500ms, semuanya selesai sebelum timeout (`total: 15000` = 1000+2000+3000+4000+5000). Dengan timeout 100ms, hanya produk 1 (70ms) dan 2 (90ms) yang selesai tepat waktu (`total: 3000` = 1000+2000), sisanya (3, 4, 5) gagal karena `ctx.Done()` menyala lebih dulu — urutan `failed` **tidak** terurut (`[3 5 4]`) karena ketiganya "menyerah" pada waktu yang hampir bersamaan begitu timeout tercapai, urutan persisnya tergantung scheduler, **bukan bug**.

**Poin desain:** `mu.Lock()` melindungi **dua** variabel bersama (`total` dan `failed`) yang di-assign dari banyak goroutine — konsisten dengan file 20.3, satu mutex bisa melindungi beberapa variabel terkait sekaligus selama semua akses ke variabel-variabel itu **konsisten** memakai mutex yang sama.

</details>

---

## Soal 6: Pipeline Parsing dan Filtering Data

**Soal:** Diberikan daftar baris teks berformat `"nama:skor"`. Bangun **pipeline** 3 stage (pola file 21.3): (1) generate baris dari slice, (2) parse jadi struct `{Name string, Score int}`, (3) filter hanya yang skornya lebih besar sama dengan suatu nilai passing. Setiap stage harus berupa goroutine terpisah yang berkomunikasi lewat channel.

<details>
<summary>Solusi</summary>

```go
package main

import "fmt"

func generateLines(lines []string) <-chan string {
	out := make(chan string)
	go func() {
		defer close(out)
		for _, l := range lines {
			out <- l
		}
	}()
	return out
}

type Record struct {
	Name  string
	Score int
}

func parseLines(in <-chan string) <-chan Record {
	out := make(chan Record)
	go func() {
		defer close(out)
		for line := range in {
			var name string
			var score int
			for i := 0; i < len(line); i++ {
				if line[i] == ':' {
					name = line[:i]
					fmt.Sscanf(line[i+1:], "%d", &score)
					break
				}
			}
			out <- Record{Name: name, Score: score}
		}
	}()
	return out
}

func filterPassing(in <-chan Record, passingScore int) <-chan Record {
	out := make(chan Record)
	go func() {
		defer close(out)
		for r := range in {
			if r.Score >= passingScore {
				out <- r
			}
		}
	}()
	return out
}

func main() {
	rawLines := []string{"Alice:85", "Bob:42", "Charlie:73", "Diana:91", "Evan:55"}

	lines := generateLines(rawLines)
	records := parseLines(lines)
	passing := filterPassing(records, 70)

	var results []Record
	for r := range passing {
		results = append(results, r)
	}

	fmt.Println("yang lulus (skor >= 70):")
	for _, r := range results {
		fmt.Printf("  %s: %d\n", r.Name, r.Score)
	}
	fmt.Println("total lulus:", len(results))
}
```

**Output aktual:**
```
yang lulus (skor >= 70):
  Alice: 85
  Charlie: 73
  Diana: 91
total lulus: 3
```

**Penjelasan:** Alice (85), Charlie (73), dan Diana (91) lulus; Bob (42) dan Evan (55) tersaring karena di bawah 70. Ketiga stage berjalan sebagai goroutine **independen** yang saling terhubung lewat channel — persis pola file 21.3. Setiap stage mengikuti bentuk seragam: terima channel input (kecuali stage pertama), `close` channel output-nya sendiri setelah input habis (`defer close(out)`), sehingga sinyal "selesai" mengalir otomatis dari stage pertama sampai terakhir tanpa perlu koordinasi manual tambahan.

</details>

---

## Soal 7: Graceful Shutdown untuk Background Worker

**Soal:** Buat fungsi `worker(ctx, id, ...)` yang mensimulasikan background job — memproses "tick" setiap 50ms secara terus-menerus, sampai `ctx` dibatalkan (timeout atau cancel manual). Jalankan 3 worker konkuren, semuanya harus berhenti **bersih** (tidak ada goroutine leak, file 19.8) begitu context berakhir, dan `main` harus **menunggu** semua worker benar-benar selesai sebelum melaporkan hasil akhir.

<details>
<summary>Solusi</summary>

```go
package main

import (
	"context"
	"fmt"
	"sync"
	"time"
)

func worker(ctx context.Context, id int, processed *int, mu *sync.Mutex) {
	ticker := time.NewTicker(50 * time.Millisecond)
	defer ticker.Stop()

	for {
		select {
		case <-ticker.C:
			mu.Lock()
			*processed++
			mu.Unlock()
		case <-ctx.Done():
			fmt.Printf("worker %d: berhenti (%v)\n", id, ctx.Err())
			return
		}
	}
}

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 220*time.Millisecond)
	defer cancel()

	var mu sync.Mutex
	processed := 0

	var wg sync.WaitGroup
	for i := 1; i <= 3; i++ {
		wg.Add(1)
		go func(id int) {
			defer wg.Done()
			worker(ctx, id, &processed, &mu)
		}(i)
	}

	wg.Wait() // menunggu SEMUA worker benar-benar selesai (bukan cuma ctx timeout)
	fmt.Println("semua worker berhenti, total tick terproses:", processed)
}
```

**Output aktual (dijalankan 3x, hasil konsisten):**
```
worker 2: berhenti (context deadline exceeded)
worker 3: berhenti (context deadline exceeded)
worker 1: berhenti (context deadline exceeded)
semua worker berhenti, total tick terproses: 12
```

(Urutan baris "worker N: berhenti" bervariasi antar run — wajar, ketiga worker berjalan independen. **Jumlah tick total selalu 12**, konsisten di semua run.)

**Penjelasan:** 220ms dibagi interval tick 50ms menghasilkan ~4 tick per worker (tick di 50, 100, 150, 200ms — tick ke-5 di 250ms tidak tercapai karena timeout di 220ms) × 3 worker = 12. `defer ticker.Stop()` **wajib** — `time.Ticker` yang tidak di-`Stop()` akan terus berjalan di background dan membocorkan resource, mirip alasan `defer cancel()` di file 17.5. `wg.Wait()` di `main` memastikan program tidak melaporkan hasil akhir **sebelum** semua worker benar-benar keluar dari loop-nya — tanpa ini, ada risiko `main` membaca `processed` di tengah salah satu worker masih menulis (walau di sini `mu.Lock()` tetap melindungi dari race, `wg.Wait()` memastikan tidak ada lagi *increment* yang akan terjadi setelah nilai dibaca untuk di-print).

</details>

---

## Soal 8: Worker Pool dengan Urutan Hasil Terjaga

**Soal:** Ini variasi penting dari worker pool dasar (file 19.7). Proses setiap elemen `[]int` secara konkuren dengan **maksimal 4 worker**, tapi **hasil akhirnya harus tetap sesuai urutan input asli** — walau pemrosesan tiap elemen boleh selesai dalam urutan berapapun (elemen yang lebih lambat diproses tidak boleh "menggeser" posisi elemen lain di output).

**Petunjuk:** worker pool dasar di file 19.7 cukup untuk memproses, tapi tidak menjaga urutan — kamu perlu cara membawa "posisi asli" tiap elemen sampai ke titik penulisan hasil.

<details>
<summary>Solusi</summary>

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

type job struct {
	index int
	value int
}

type result struct {
	index int
	value int
}

func ProcessOrdered(input []int, maxWorkers int, process func(int) int) []int {
	jobs := make(chan job, len(input))
	results := make(chan result, len(input))

	var wg sync.WaitGroup
	for w := 0; w < maxWorkers; w++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for j := range jobs {
				results <- result{index: j.index, value: process(j.value)}
			}
		}()
	}

	for i, v := range input {
		jobs <- job{index: i, value: v}
	}
	close(jobs)

	go func() {
		wg.Wait()
		close(results)
	}()

	output := make([]int, len(input))
	for r := range results {
		output[r.index] = r.value // ditulis ke index ASLI, bukan urutan selesai
	}
	return output
}

func main() {
	input := []int{1, 2, 3, 4, 5, 6, 7, 8}

	// Latensi SENGAJA dibuat bervariasi dan TERBALIK (item pertama paling lambat)
	// supaya kalau urutan output cuma "kebetulan benar", itu ketahuan.
	process := func(n int) int {
		delay := time.Duration(100-n*10) * time.Millisecond
		time.Sleep(delay)
		return n * n
	}

	start := time.Now()
	output := ProcessOrdered(input, 4, process)
	elapsed := time.Since(start)

	fmt.Println("output:", output)
	fmt.Println("durasi:", elapsed)
}
```

**Output aktual (dijalankan berulang, konsisten):**
```
output: [1 4 9 16 25 36 49 64]
durasi: 111.127ms
```

**Penjelasan:** Kunci soal ini adalah `job.index` dan `result.index` — setiap pekerjaan membawa "posisi asli"-nya sepanjang perjalanan lewat channel, sampai akhirnya `output[r.index] = r.value` menulis ke **posisi yang benar**, tidak peduli urutan penyelesaian aktualnya. Latensi sengaja dibuat **terbalik** (`100-n*10` — elemen 1 paling lambat 90ms, elemen 8 paling cepat 20ms) justru untuk membuktikan urutan output **benar-benar** dijaga oleh logika index, bukan kebetulan karena elemen memang selesai berurutan.

Soal ini menggabungkan: worker pool (file 19.7), pola job/result terpisah dari direct value passing (perlu supaya index ikut terbawa), dan `close` bertingkat yang benar (`close(jobs)` setelah semua job terkirim, `close(results)` di goroutine terpisah **setelah** `wg.Wait()` — pola yang identik dengan file 19.7, hanya sekarang membawa data tambahan).

</details>

---

## Rekap: materi yang dipakai di soal mana

| Soal | Materi utama |
|------|---------------|
| 1 (Token Bucket) | `sync.Mutex`, aritmetika waktu (file 20, 21.6) |
| 2 (Batch + errgroup) | `errgroup.Group`, `SetLimit` (file 21.1, konsep semaphore) |
| 3 (Deadlock) | `close()` channel, `range` atas channel (file 19.4, 19.6) |
| 4 (Race condition) | `sync.Mutex` untuk map, race detector (file 20.1-20.3) |
| 5 (Timeout agregasi) | `context.WithTimeout`, `sync.Mutex` untuk shared state (file 17.5, 20.3) |
| 6 (Pipeline) | Pipeline pattern, `close` berantai (file 21.3) |
| 7 (Graceful worker) | `context` cancellation, `time.Ticker`, `sync.WaitGroup` (file 21.5) |
| 8 (Ordered worker pool) | Worker pool, job/result struct, index tracking (file 19.7) |

Kalau kamu bisa mengerjakan (atau minimal memahami sepenuhnya, termasuk **kenapa** versi bermasalah di soal 3 dan 4 gagal) kedelapan soal di atas, kamu sudah punya fondasi solid untuk menulis kode concurrent yang benar di backend Go — bukan cuma yang "kelihatan jalan", tapi yang **benar-benar** aman, diverifikasi lewat race detector, bukan ditebak dari beberapa kali percobaan manual.

Lanjut ke [[27-referensi-cepat-backend-dan-deployment]] untuk cheat sheet dan langkah dasar sebelum kode kamu dijalankan di server sungguhan.
