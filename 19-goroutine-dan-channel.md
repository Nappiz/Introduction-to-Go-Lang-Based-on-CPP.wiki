# 19. Goroutine dan Channel

Ini file yang paling ditunggu kalau kamu datang dari modul CP: **concurrency**. Sudah disebut sejak file 15.1 — ini topik yang sengaja **tidak** dibahas di modul CP karena tidak relevan untuk solve soal, tapi di backend, ini salah satu skill paling fundamental yang membedakan kode "asal jalan" dari kode yang benar-benar siap produksi.

## 19.1 Kenapa concurrency muncul secara alami di backend

Ingat file 16.1: setiap request HTTP masuk otomatis dijalankan Go di **goroutine tersendiri**. Kamu sudah "memakai" concurrency sejak file 16, hanya belum diberi nama dan belum dijelaskan cara kerjanya. File ini membuka "kotak hitam" itu.

Selain concurrency yang otomatis dari `net/http`, ada banyak skenario backend yang **butuh** concurrency secara eksplisit:
- Memanggil beberapa API/service eksternal **sekaligus** (bukan satu-satu) supaya total waktu tunggu tidak menumpuk.
- Memproses banyak item (misalnya kirim email ke 1000 user) di background tanpa membuat request utama menunggu semuanya selesai.
- Membatasi berapa banyak pekerjaan berat yang boleh berjalan bersamaan (supaya tidak membanjiri resource seperti database atau CPU).

Untuk motivasi konkret di file ini, proyek Task Manager API akan mendapat fitur baru: **URL health checker** — setiap task boleh memiliki link terlampir, dan sistem perlu mengecek status semua link itu. Kalau dicek satu-satu (sequential), untuk 20 link yang masing-masing butuh waktu network berbeda-beda, total waktu adalah **penjumlahan** semua waktu individual. Dengan concurrency, waktu totalnya mendekati waktu link **paling lambat saja**, karena semua dicek bersamaan.

## 19.2 Goroutine — apa itu, sesederhana apa

**Goroutine** adalah unit eksekusi konkuren di Go — mirip "thread", tapi jauh lebih ringan. Sebuah thread OS biasanya memesan stack tetap besar (bisa sampai 1 MB), sementara goroutine dimulai dengan stack kecil (sekitar 2 KB) yang bisa **tumbuh dan menyusut** dinamis sesuai kebutuhan ([Uber Engineering Blog, soal stack goroutine](https://www.uber.com/in/en/blog/zero-growth-stack/); [StackOverflow soal evolusi ukuran stack minimum goroutine](https://stackoverflow.com/questions/22333024)). Konsekuensinya: kamu bisa punya **puluhan ribu** goroutine hidup bersamaan dalam satu program tanpa masalah berarti — sesuatu yang tidak realistis dilakukan dengan thread OS mentah.

Cara membuat goroutine sesederhana menambahkan keyword `go` di depan pemanggilan fungsi:

```go
func sayHello(name string) {
	fmt.Println("hello,", name)
}

func main() {
	go sayHello("C") // dijalankan di goroutine BARU, TIDAK menunggu selesai
	go sayHello("D") // goroutine lain lagi
	fmt.Println("main() langsung lanjut, goroutine C/D mungkin belum jalan sama sekali")
}
```

**Ini bug yang disengaja untuk demonstrasi.** Sudah diverifikasi jalan berulang kali, `main()` **selalu** langsung lanjut dan program **exit** sebelum goroutine `sayHello("C")`/`sayHello("D")` sempat tereksekusi — output `hello, C`/`hello, D` **tidak pernah muncul** di percobaan manapun. Ini poin krusial pertama yang wajib kamu pahami:

> **`go func()` tidak menunggu apapun.** Begitu `main()` (atau goroutine manapun) selesai, **semua** goroutine lain langsung dihentikan paksa, selesai atau tidak. Program tidak "menunggu" goroutine latar belakang secara otomatis.

Ini beda **total** dari mental model rekursi/fungsi biasa di CP, di mana setiap pemanggilan fungsi otomatis "ditunggu" selesai sebelum lanjut. `go` sengaja membuat pemanggilan **tidak** menunggu — supaya `main()` (atau goroutine pemanggil) bisa langsung mengerjakan hal lain sambil goroutine baru itu berjalan **paralel** di belakang.

## 19.3 `sync.WaitGroup` — cara menunggu goroutine selesai

Karena `go` tidak menunggu otomatis, dibutuhkan mekanisme eksplisit untuk "tunggu semua goroutine ini selesai baru lanjut". `sync.WaitGroup` adalah alat paling umum untuk itu (detail lengkap semua primitif `sync` di file 20 — di sini fokus dulu ke pemakaian praktisnya).

```go
func simulateFetch(id int) string {
	time.Sleep(200 * time.Millisecond) // simulasi operasi I/O lambat
	return fmt.Sprintf("hasil-%d", id)
}

func concurrent(n int) []string {
	results := make([]string, n)
	var wg sync.WaitGroup

	for i := 0; i < n; i++ {
		wg.Add(1)
		go func(idx int) {
			defer wg.Done()
			results[idx] = simulateFetch(idx)
		}(i)
	}

	wg.Wait()
	return results
}
```

Tiga method `WaitGroup` yang dipakai berpasangan:
- `wg.Add(1)` — "ada satu pekerjaan lagi yang harus ditunggu", dipanggil **sebelum** `go` (untuk menghindari race kecil di mana `Wait()` sudah keburu jalan sebelum `Add` tercatat).
- `wg.Done()` — "satu pekerjaan ini sudah selesai", dipanggil **di dalam** goroutine, biasanya lewat `defer` (supaya tetap terpanggil walau ada `return` di tengah atau bahkan panic).
- `wg.Wait()` — blocking sampai **hitungan internal WaitGroup kembali ke 0** (semua `Add` sudah punya pasangan `Done`).

Perhatikan pola `func(idx int) { ... }(i)` — closure yang menerima `idx` sebagai **parameter**, dipanggil langsung dengan `(i)`. Ini idiom penting: kalau kamu tulis `results[i] = ...` langsung memakai `i` dari luar closure (tanpa lewat parameter), sebelum Go 1.22 semua goroutine akan "melihat" **variabel `i` yang sama** (classic closure bug, sudah disinggung di file 12.4 modul CP). Sejak Go 1.22, setiap iterasi loop otomatis punya variabel sendiri, jadi menulis `results[i]` langsung juga sudah aman — tapi pola `func(idx int){...}(i)` tetap dipakai luas di kode Go yang harus kompatibel dengan versi lebih lama, dan tetap valid serta jelas maksudnya di versi manapun.

Perbandingan nyata sequential vs concurrent, dengan 5 operasi yang masing-masing "lambat" 200ms:

```go
start := time.Now()
seqResult := sequential(5)
fmt.Println("sequential:", seqResult, "durasi:", time.Since(start))

start = time.Now()
conResult := concurrent(5)
fmt.Println("concurrent:", conResult, "durasi:", time.Since(start))
```

Sudah diverifikasi jalan, output aktual:
```
sequential: [hasil-0 hasil-1 hasil-2 hasil-3 hasil-4] durasi: 1.0028508s
concurrent: [hasil-0 hasil-1 hasil-2 hasil-3 hasil-4] durasi: 200.6201ms
speedup: 5.0x
```

Hasilnya identik (`[hasil-0 ... hasil-4]`), tapi durasi konkuren **5x lebih cepat** — karena 5 operasi 200ms berjalan **bersamaan**, bukan berurutan (5 x 200ms = 1000ms secara sequential, tapi cuma ~200ms secara konkuren karena semuanya "menunggu" pada waktu yang sama). Ini persis motivasi URL health checker dari 19.1: memeriksa N link secara konkuren makan waktu ~selambat link paling lambat, bukan total semua link.

## 19.4 Channel — cara goroutine "berbicara" satu sama lain

Goroutine yang berjalan sendiri-sendiri tidak banyak gunanya kalau tidak bisa saling mengirim data atau sinyal. **Channel** adalah "pipa" tersinkronisasi untuk komunikasi antar goroutine — filosofi terkenal dari tim Go: *"Do not communicate by sharing memory; instead, share memory by communicating."* Alih-alih beberapa goroutine mengakses variabel yang sama secara langsung (rawan race condition, dibahas file 20), mereka **mengirim data lewat channel**.

```go
ch := make(chan string) // channel bertipe string
ch <- "halo"            // KIRIM ke channel
msg := <-ch             // TERIMA dari channel
```

### Unbuffered channel — blocking sampai ada yang menerima

```go
ch := make(chan string) // tanpa angka kapasitas = unbuffered

go func() {
	fmt.Println("goroutine: mengirim pesan...")
	ch <- "halo dari goroutine" // BLOCKING sampai ada yang menerima
	fmt.Println("goroutine: pesan terkirim (setelah diterima)")
}()

time.Sleep(100 * time.Millisecond)
fmt.Println("main: belum menerima, goroutine seharusnya masih blocking di atas")

msg := <-ch
fmt.Println("main: menerima:", msg)
```

Sudah diverifikasi, output aktual (urutan ini **konsisten**, bukan kebetulan):
```
goroutine: mengirim pesan...
main: belum menerima, goroutine seharusnya masih blocking di atas
main: menerima: halo dari goroutine
goroutine: pesan terkirim (setelah diterima)
```

Perhatikan baris ke-2 muncul **sebelum** baris ke-3: ini membuktikan `ch <- "halo dari goroutine"` benar-benar **blocking** — goroutine berhenti tepat di baris itu, menunggu, sampai `main` benar-benar menerimanya lewat `<-ch`. Baris terakhir (`"pesan terkirim..."`) baru tercetak **setelah** `main` menerima — bukti bahwa kirim dan terima di channel unbuffered terjadi seolah "serentak" (rendezvous), bukan kirim dulu lalu ditinggal.

### Buffered channel — punya kapasitas, tidak selalu blocking

```go
ch := make(chan int, 2) // buffered, kapasitas 2

ch <- 1 // TIDAK blocking, buffer masih ada slot
ch <- 2 // TIDAK blocking, buffer PAS penuh sekarang

fmt.Println(<-ch) // 1
fmt.Println(<-ch) // 2
```

Sudah diverifikasi:
```
kirim 1: TIDAK blocking (buffer masih ada slot)
kirim 2: TIDAK blocking (buffer penuh sekarang, cap=2)
terima: 1
terima: 2
```

Kalau kamu coba kirim yang **ketiga** sebelum ada yang menerima (`ch <- 3` saat buffer sudah penuh dengan 2 item), baris itu **akan** blocking sampai ada slot kosong (yaitu sampai ada yang menerima salah satu item lama). Buffered channel jadi mirip queue dengan kapasitas terbatas — mengirim hanya blocking kalau **penuh**, menerima hanya blocking kalau **kosong**.

### Menutup channel dan `range`

```go
ch := make(chan int)

go func() {
	for i := 1; i <= 3; i++ {
		ch <- i * 10
	}
	close(ch) // WAJIB, atau range di bawah akan blocking selamanya
}()

for v := range ch {
	fmt.Println("terima dari range:", v)
}
fmt.Println("channel closed, range berhenti otomatis")
```

Sudah diverifikasi:
```
terima dari range: 10
terima dari range: 20
terima dari range: 30
channel closed, range berhenti otomatis
```

`close(ch)` memberi sinyal "tidak akan ada pengiriman lagi ke channel ini". `for v := range ch` otomatis berhenti (bukan blocking selamanya) begitu channel di-close **dan** semua data yang sempat terkirim sebelumnya sudah diterima semua. Aturan penting: **hanya pengirim yang boleh `close` channel**, tidak pernah penerima — closing channel yang salah arah (atau closing channel yang sama dua kali) menyebabkan panic.

Menerima dari channel yang sudah closed **tidak** blocking maupun panic — langsung mengembalikan **zero value** dan flag `ok=false`:

```go
v, ok := <-ch
fmt.Println(v, ok) // 0 false (sudah diverifikasi)
```

Idiom `v, ok := <-ch` ini krusial untuk membedakan "menerima nilai zero value yang valid" dari "channel sudah ditutup" — mirip persis idiom `v, ok := m[key]` untuk map (file 06.3 modul CP).

## 19.5 `select` — menunggu beberapa channel sekaligus

`select` adalah `switch` khusus untuk channel — menunggu **beberapa** operasi channel sekaligus, dan menjalankan case pertama yang siap.

### Pola timeout — sangat umum di backend

```go
ch := make(chan string)

go func() {
	time.Sleep(300 * time.Millisecond)
	ch <- "data lambat"
}()

select {
case msg := <-ch:
	fmt.Println("terima:", msg)
case <-time.After(100 * time.Millisecond):
	fmt.Println("timeout! data terlalu lambat, lanjut tanpa menunggu")
}
```

Sudah diverifikasi, output: `timeout! data terlalu lambat, lanjut tanpa menunggu` — karena `time.After(100ms)` "menyala" lebih dulu dibanding channel `ch` yang baru terisi setelah 300ms. Pola ini persis yang dipakai `context.WithTimeout` secara internal (file 17.5) — kalau kamu ingat demo `slowOperation` di sana, itu memakai `select` dengan cara yang sama persis.

### Non-blocking check dengan `default`

```go
ch := make(chan int)

select {
case v := <-ch:
	fmt.Println("ada data:", v)
default:
	fmt.Println("tidak ada data siap, lanjut tanpa nunggu (non-blocking check)")
}
```

Sudah diverifikasi: `tidak ada data siap, lanjut tanpa nunggu (non-blocking check)`. Kasus `default` membuat `select` **tidak pernah blocking** — kalau tidak ada channel yang siap saat itu juga, langsung jalankan `default`. Berguna untuk "coba cek sebentar, kalau belum ada ya lanjut saja" tanpa menghentikan goroutine.

## 19.6 Kesalahan klasik: deadlock

```go
func main() {
	ch := make(chan int) // unbuffered

	ch <- 1 // BUG: kirim ke unbuffered channel tanpa ada penerima -- blocking selamanya
	fmt.Println("baris ini tidak akan pernah tercapai")
}
```

Sudah diverifikasi, hasil aktual saat dijalankan:
```
fatal error: all goroutines are asleep - deadlock!
goroutine 1 [chan send]:
main.main()
        .../main.go:8 +0x28
exit status 2
```

Ini **bukan** panic biasa yang bisa ditangkap `recover` (file 17.7) — ini `fatal error` dari Go runtime, program langsung mati. Kenapa terjadi: `ch <- 1` di goroutine utama (`main`) menunggu ada goroutine **lain** yang menerima dari `ch`, tapi tidak ada goroutine lain yang dibuat sama sekali. Runtime Go **cukup pintar** mendeteksi kondisi "semua goroutine yang masih hidup sedang menunggu satu sama lain, tidak ada yang bisa maju" dan langsung menghentikan program dengan pesan jelas, alih-alih hang selamanya tanpa penjelasan.

Pesan `goroutine 1 [chan send]` menunjukkan **persis** goroutine mana yang macet dan **kenapa** (`chan send` = sedang mencoba mengirim ke channel). Kalau kamu bertemu error ini di kode nyata, baca baris itu dulu — itu titik awal debugging paling langsung.

## 19.7 Pola pengantar: worker pool sederhana

Ini pratinjau pola yang akan dibahas mendalam (dengan variasi lebih realistis) di file 21 — versi paling sederhana untuk membangun intuisi dulu.

**Masalah:** kamu punya banyak "job" yang harus diproses, tapi tidak ingin membuat goroutine **sebanyak jumlah job** (kalau job-nya jutaan, itu boros) — maunya jumlah "pekerja" (worker) yang **tetap**, mengambil job dari sebuah antrian bersama.

```go
func worker(id int, jobs <-chan int, results chan<- int, wg *sync.WaitGroup) {
	defer wg.Done()
	for j := range jobs {
		results <- j * j // pekerjaan: kuadratkan angka
	}
}

func main() {
	const numJobs = 9
	const numWorkers = 3

	jobs := make(chan int, numJobs)
	results := make(chan int, numJobs)

	var wg sync.WaitGroup
	for w := 1; w <= numWorkers; w++ {
		wg.Add(1)
		go worker(w, jobs, results, &wg)
	}

	for j := 1; j <= numJobs; j++ {
		jobs <- j
	}
	close(jobs) // sinyal ke semua worker: tidak ada job baru lagi

	wg.Wait()      // tunggu semua worker selesai memproses
	close(results) // aman ditutup sekarang, tidak ada lagi yang menulis ke results

	sum := 0
	for r := range results {
		sum += r
	}
	fmt.Println("sum:", sum) // 285 = 1^2+2^2+...+9^2
}
```

Beberapa detail tipe yang perlu diperhatikan:
- `jobs <-chan int` (parameter fungsi `worker`) — ini **directional channel type**: `<-chan int` berarti "channel yang **hanya bisa dibaca**" dari sudut pandang fungsi ini, `chan<- int` berarti "hanya bisa ditulis". Go akan **compile error** kalau kamu coba menulis ke `<-chan int` atau membaca dari `chan<- int` — ini jaring pengaman tipe untuk mendokumentasikan (dan menegakkan) arah aliran data secara eksplisit.
- 3 worker berbagi **satu** channel `jobs` — Go menjamin setiap item yang dikirim ke channel hanya akan diterima **oleh tepat satu** penerima, meski ada banyak goroutine yang sama-sama menunggu menerima. Ini penyaluran kerja (*load distribution*) otomatis, tanpa perlu logika pembagian kerja manual.
- Urutan penutupan penting: `close(jobs)` dulu (setelah semua job terkirim) → `wg.Wait()` (tunggu worker benar-benar selesai memproses semua yang tersisa di `jobs`) → baru `close(results)` (aman, karena dijamin tidak akan ada lagi yang menulis ke `results` setelah semua worker selesai).

Sudah diverifikasi jalan (termasuk dengan `go run -race`, race detector dijelaskan detail di file 20 — hasilnya **bersih**, tidak ada race terdeteksi): `sum: 285`, sesuai perhitungan manual $1^2+2^2+\cdots+9^2=285$.

## 19.8 Goroutine leak — bug yang sering terlewat

**Goroutine leak** terjadi ketika sebuah goroutine dibuat tapi **tidak pernah selesai** dan tidak pernah bisa di-*garbage collect*, karena macet menunggu sesuatu yang tidak akan pernah terjadi (biasanya channel yang tidak pernah dikirimi/ditutup, atau tidak pernah dibaca). Ini setara "memory leak" versi concurrency — programnya tidak crash, tapi pelan-pelan menumpuk goroutine mati-tapi-hidup yang memakan memori, sampai akhirnya bermasalah.

Contoh pola yang **berpotensi** leak:

```go
func processWithTimeout(work func() int) int {
	resultCh := make(chan int)
	go func() {
		resultCh <- work() // kalau work() lambat/macet, goroutine ini nunggu di sini SELAMANYA
	}()

	select {
	case res := <-resultCh:
		return res
	case <-time.After(100 * time.Millisecond):
		return -1 // TIMEOUT -- tapi goroutine di atas TETAP hidup menunggu resultCh diterima!
	}
}
```

Kalau `work()` butuh waktu lebih dari 100ms, `select` akan memilih cabang `time.After` dan fungsi ini **return** — tapi goroutine yang dibuat di dalamnya **tidak tahu** kalau pemanggilnya sudah "menyerah". Begitu `work()` akhirnya selesai (katakanlah 5 detik kemudian), goroutine itu mencoba `resultCh <- work()`, tapi **tidak ada siapapun** yang akan membaca `resultCh` lagi (fungsi sudah lama return) — goroutine itu macet **selamanya** di titik itu, tidak pernah dibersihkan.

Solusinya (versi lengkap dengan `context` ada di file 21) minimal memakai buffered channel berkapasitas 1, supaya pengiriman itu tidak pernah blocking selamanya walau tidak ada yang membaca:

```go
func processWithTimeoutFixed(work func() int) int {
	resultCh := make(chan int, 1) // buffered -- goroutine TIDAK akan macet menunggu penerima
	go func() {
		resultCh <- work()
	}()

	select {
	case res := <-resultCh:
		return res
	case <-time.After(100 * time.Millisecond):
		return -1 // goroutine tetap akan selesai kirim ke buffer, lalu exit normal
	}
}
```

Poin pembelajaran: **setiap kali** kamu membuat goroutine yang mengirim ke channel, tanyakan "apakah ada skenario di mana tidak ada yang menerima ini?" Kalau ya, itu potensi leak. File 21 membahas pola lebih sistematis untuk mencegah ini lewat `context` cancellation.

## 19.9 Perbandingan mental model untuk yang familiar C++ competitive programming

| Konsep CP | Konsep Goroutine/Channel |
|---|---|
| Satu alur eksekusi berurutan | Banyak alur eksekusi (goroutine) berjalan "bersamaan" |
| Rekursi/fungsi biasa — pemanggil otomatis menunggu return | `go func()` — pemanggil **tidak** menunggu, harus eksplisit lewat `WaitGroup`/channel |
| `queue<int>` untuk BFS (dari file 11.3 modul CP) | Channel mirip queue, tapi dengan sinkronisasi bawaan antar goroutine |
| Variabel global diakses bebas dalam satu alur | Variabel yang diakses dari banyak goroutine butuh sinkronisasi (`sync`, dibahas file 20) — mengakses tanpa itu adalah race condition |
| Program berhenti kalau `main()` selesai (`return 0`) | Sama — **tapi** semua goroutine lain ikut mati paksa, tidak ditunggu, kalau `main()` selesai lebih dulu |

## 19.10 Ringkasan

- `go functionCall()` menjalankan fungsi di goroutine baru, **tidak menunggu** — pemanggil harus eksplisit menunggu lewat `sync.WaitGroup` atau channel.
- Channel unbuffered = rendezvous (kirim & terima terjadi "serentak", saling blocking sampai pasangannya siap). Channel buffered = punya slot, blocking hanya kalau penuh (kirim) atau kosong (terima).
- `close(ch)` memberi sinyal "tidak ada kiriman lagi"; hanya pengirim yang boleh menutup; `for range ch` otomatis berhenti saat channel closed dan kosong; `v, ok := <-ch` membedakan "data valid" dari "channel sudah closed".
- `select` menunggu beberapa channel sekaligus, dipakai luas untuk pola timeout (`time.After`) dan non-blocking check (`default`).
- Deadlock (`fatal error: all goroutines are asleep`) terjadi kalau semua goroutine saling menunggu tanpa ada yang bisa maju — Go runtime mendeteksinya otomatis dan menghentikan program dengan pesan jelas.
- Worker pool: sejumlah goroutine tetap berbagi satu channel job, Go menjamin setiap job hanya diambil satu worker.
- Goroutine leak terjadi kalau goroutine macet menunggu channel yang tidak akan pernah menerima/mengirim lagi — waspadai terutama pada pola timeout yang tidak menyediakan "jalan keluar" buat goroutine di baliknya.

File berikutnya membahas apa yang terjadi kalau beberapa goroutine mengakses **data yang sama** tanpa lewat channel — race condition, dan bagaimana `sync.Mutex` serta race detector Go melindungi dari bug jenis ini. Lanjut ke [[20-sync-primitives-dan-race-condition]].
