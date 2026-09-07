# 21. Pola Concurrency Backend

File 19 dan 20 memberi kamu alat dasar: goroutine, channel, `select`, `sync.Mutex`, race detector. File ini menyusun alat-alat itu jadi **pola** yang benar-benar dipakai di backend produksi, dan menagih janji dari file 19.1: membangun fitur **URL health checker** sungguhan untuk Task Manager API.

## 21.1 Membatasi konkurensi — semaphore lewat channel

Worker pool di file 19.7 membatasi jumlah **goroutine**, tapi kadang kamu ingin membatasi jumlah **operasi konkuren** tanpa perlu menyusun ulang jadi worker pool penuh (misalnya karena jumlah pekerjaan sudah diketahui di awal, bukan datang bertahap). Pola yang lebih ringan: pakai channel buffered sebagai **semaphore**.

```go
func checkAllBounded(n int, maxConcurrent int) []string {
	results := make([]string, n)
	sem := make(chan struct{}, maxConcurrent) // semaphore: kapasitas = batas konkurensi
	var wg sync.WaitGroup

	for i := 0; i < n; i++ {
		wg.Add(1)
		go func(idx int) {
			defer wg.Done()

			sem <- struct{}{}        // ambil "slot" -- blocking kalau semua slot terisi
			defer func() { <-sem }() // lepas slot setelah selesai

			results[idx] = simulateCheck(idx)
		}(i)
	}

	wg.Wait()
	return results
}
```

`chan struct{}` dipakai (bukan `chan bool` atau `chan int`) karena kita **tidak butuh nilai apapun** yang dikirim — cuma butuh mekanisme "ambil slot, lepas slot". `struct{}{}` adalah struct kosong, memakai **nol byte** memori (idiom umum Go untuk sinyal murni tanpa payload data).

Sudah diverifikasi dengan 12 "pekerjaan" (masing-masing 100ms) dan `maxConcurrent = 3`:
```
jumlah hasil: 12
durasi: 401.8207ms
```

Perhitungan manual: 12 pekerjaan dengan maksimal 3 konkuren berarti 4 "gelombang" (12/3), masing-masing gelombang 100ms → total sekitar 400ms. Hasil aktual (401ms) cocok persis dengan prediksi ini — bukti nyata bahwa konkurensi benar-benar dibatasi ke 3, tidak lebih (kalau tidak dibatasi, 12 pekerjaan 100ms akan selesai dalam ~100ms saja, bukan 400ms).

**Kapan pakai pola semaphore vs worker pool (file 19.7):** semaphore cocok kalau kamu ingin **tetap** membuat satu goroutine per item kerja (misalnya karena tiap item butuh melakukan sesuatu sebelum "mengantre", seperti pada contoh health checker berikutnya yang butuh `select` untuk menghormati context sebelum masuk antrian), tapi tetap ingin membatasi berapa banyak yang **aktif** bersamaan. Worker pool cocok kalau jumlah item sangat besar/tidak diketahui di awal dan kamu ingin jumlah goroutine benar-benar tetap.

## 21.2 Fitur: URL Health Checker

Sekarang bagian utama — proyek Task Manager API (file 16-18) mendapat fitur baru. Setiap task boleh punya link terlampir, dan sistem mengecek status semua link itu **secara konkuren**, dengan tiga kebutuhan nyata backend:
1. **Dibatasi konkurensinya** — tidak boleh membanjiri server target (atau resource lokal) dengan ratusan request bersamaan.
2. **Menghormati timeout keseluruhan** — kalau proses pengecekan sudah berjalan terlalu lama, hentikan semuanya, jangan tunggu tanpa batas.
3. **Tetap mengembalikan hasil untuk link yang sempat berhasil dicek**, bukan gagal semua-atau-tidak-sama-sekali.

```go
package healthcheck

import (
	"context"
	"net/http"
	"time"
)

type LinkStatus struct {
	URL        string
	StatusCode int
	Err        error
	Duration   time.Duration
}

// checkOne mengecek SATU url, menghormati context untuk timeout/cancellation.
func checkOne(ctx context.Context, client *http.Client, url string) LinkStatus {
	start := time.Now()

	req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
	if err != nil {
		return LinkStatus{URL: url, Err: err, Duration: time.Since(start)}
	}

	resp, err := client.Do(req)
	if err != nil {
		return LinkStatus{URL: url, Err: err, Duration: time.Since(start)}
	}
	defer resp.Body.Close()

	return LinkStatus{URL: url, StatusCode: resp.StatusCode, Duration: time.Since(start)}
}

// CheckAll mengecek semua urls secara KONKUREN, dibatasi maxConcurrent,
// dan menghormati ctx (kalau ctx dibatalkan/timeout, sisa pengecekan berhenti).
func CheckAll(ctx context.Context, urls []string, maxConcurrent int) []LinkStatus {
	results := make([]LinkStatus, len(urls))
	sem := make(chan struct{}, maxConcurrent)
	done := make(chan int)

	client := &http.Client{Timeout: 2 * time.Second}

	for i, url := range urls {
		go func(idx int, u string) {
			select {
			case sem <- struct{}{}:
				defer func() { <-sem }()
			case <-ctx.Done():
				results[idx] = LinkStatus{URL: u, Err: ctx.Err()}
				done <- idx
				return
			}

			results[idx] = checkOne(ctx, client, u)
			done <- idx
		}(i, url)
	}

	for range urls {
		<-done
	}
	return results
}
```

Beberapa detail penting yang menyatukan materi file 19-20:
- `http.NewRequestWithContext(ctx, ...)` — meneruskan `ctx` ke level HTTP client, bukan cuma dipegang di kode kamu sendiri. Kalau `ctx` dibatalkan di tengah request sedang berjalan, `client.Do(req)` akan **berhenti** dan mengembalikan error terkait context, bukan menunggu response selamanya.
- `select { case sem <- struct{}{}: ... case <-ctx.Done(): ... }` — ini **penting**: mengambil slot semaphore **juga** lewat `select` yang menghormati `ctx.Done()`. Kalau ditulis polos `sem <- struct{}{}` (tanpa select), dan `ctx` sudah dibatalkan **sebelum** goroutine ini kebagian slot, goroutine itu akan **menunggu selamanya** kalau semua slot penuh terus — persis pola goroutine leak yang dibahas file 19.8.
- `done := make(chan int)` dipakai untuk sinkronisasi "goroutine ke-i sudah selesai menulis ke `results[idx]`", sebagai alternatif `sync.WaitGroup` — keduanya valid, versi channel ini dipilih di sini karena sudah ada banyak channel lain di fungsi ini, menjaga gaya konsisten.
- Menulis ke `results[idx]` dari banyak goroutine **aman** tanpa mutex, karena **setiap goroutine menulis ke index yang berbeda** (`idx` unik per goroutine) — ini bukan race condition, karena tidak ada dua goroutine yang mengakses elemen slice yang **sama**. (Ini beda dari `append` ke slice yang sama dari banyak goroutine, yang **tetap** race condition karena semua goroutine akan berebut mengubah panjang/header slice yang sama.)

### Verifikasi dengan server HTTP nyata

Diuji dengan `httptest.NewServer` (server HTTP sungguhan yang jalan di memori, dibahas lebih lanjut di file 24) yang meniru beberapa skenario respons: cepat, lambat, 404, 500.

```go
mux := http.NewServeMux()
mux.HandleFunc("/ok", func(w http.ResponseWriter, r *http.Request) {
	w.WriteHeader(http.StatusOK)
})
mux.HandleFunc("/slow", func(w http.ResponseWriter, r *http.Request) {
	time.Sleep(150 * time.Millisecond)
	w.WriteHeader(http.StatusOK)
})
mux.HandleFunc("/notfound", func(w http.ResponseWriter, r *http.Request) {
	w.WriteHeader(http.StatusNotFound)
})
mux.HandleFunc("/servererror", func(w http.ResponseWriter, r *http.Request) {
	w.WriteHeader(http.StatusInternalServerError)
})
server := httptest.NewServer(mux)
defer server.Close()

urls := []string{
	server.URL + "/ok", server.URL + "/ok", server.URL + "/slow",
	server.URL + "/notfound", server.URL + "/servererror", server.URL + "/ok",
}

ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
defer cancel()

results := CheckAll(ctx, urls, 3)
```

Sudah diverifikasi jalan (dengan `go run -race`, bersih tanpa race), output aktual:
```
total durasi: 152.4791ms
  .../notfound -> 404 (2ms)
  .../ok -> 200 (2ms)
  .../ok -> 200 (1ms)
  .../ok -> 200 (1ms)
  .../servererror -> 500 (0s)
  .../slow -> 200 (152ms)
```

Total durasi **~152ms** — mendekati durasi endpoint `/slow` **sendirian** (150ms), bukan penjumlahan semua endpoint. Ini bukti nyata bahwa pengecekan berjalan konkuren: kalau sequential, totalnya akan jadi penjumlahan durasi semua 6 request.

### Menyatukan ke layer Service (melengkapi file 17)

```go
func (s *Service) CheckTaskLinks(ctx context.Context, taskID int64) ([]healthcheck.LinkStatus, error) {
	task, err := s.repo.Get(ctx, taskID)
	if err != nil {
		return nil, fmt.Errorf("service: check links task %d: %w", taskID, err)
	}
	if len(task.Links) == 0 {
		return nil, nil
	}

	checkCtx, cancel := context.WithTimeout(ctx, 10*time.Second)
	defer cancel()

	return healthcheck.CheckAll(checkCtx, task.Links, 5), nil
}
```

Perhatikan `checkCtx, cancel := context.WithTimeout(ctx, 10*time.Second)` — **turunan** dari `ctx` yang datang dari HTTP handler (mengalir sejak file 17.5), bukan `context.Background()` baru. Ini memastikan **dua** sinyal pembatalan tetap berlaku: kalau client HTTP asli memutus koneksi (`ctx` induk dibatalkan), pengecekan link juga berhenti; **dan** kalau pengecekan link sendiri lebih lama dari 10 detik, dia berhenti sendiri walau client masih menunggu.

## 21.3 Pipeline — memproses data secara bertahap lewat channel

Pola **pipeline**: beberapa "stage" (tahapan) dihubungkan lewat channel, masing-masing stage menerima dari channel sebelumnya dan mengirim ke channel berikutnya, berjalan **konkuren satu sama lain** (bukan cuma paralel dalam satu stage yang sama).

```go
func generate(ctx context.Context, n int) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)
		for i := 1; i <= n; i++ {
			select {
			case out <- i:
			case <-ctx.Done():
				return
			}
		}
	}()
	return out
}

func square(ctx context.Context, in <-chan int) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)
		for v := range in {
			select {
			case out <- v * v:
			case <-ctx.Done():
				return
			}
		}
	}()
	return out
}

func filterEven(ctx context.Context, in <-chan int) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)
		for v := range in {
			if v%2 != 0 {
				continue
			}
			select {
			case out <- v:
			case <-ctx.Done():
				return
			}
		}
	}()
	return out
}
```

Menyusun pipeline:

```go
numbers := generate(ctx, 10)
squared := square(ctx, numbers)
evenSquares := filterEven(ctx, squared)

var result []int
for v := range evenSquares {
	result = append(result, v)
}
```

Sudah diverifikasi (dengan `-race`, bersih): `hasil: [4 16 36 64 100]` — input 1..10 dikuadratkan (1,4,9,16,25,36,49,64,81,100), difilter yang genap saja (4,16,36,64,100).

Setiap fungsi stage (`generate`, `square`, `filterEven`) punya **bentuk yang seragam**: menerima channel input (kecuali stage pertama), mengembalikan channel output, menjalankan **satu** goroutine di dalamnya yang membaca-proses-tulis lalu `close` output-nya saat input habis. Pola `select` dengan `ctx.Done()` di setiap pengiriman memastikan **seluruh pipeline** bisa dihentikan serentak dari satu titik (membatalkan `ctx`), tanpa perlu menghentikan setiap stage secara manual satu-satu.

**Kapan pola ini relevan di backend:** memproses data dalam jumlah besar secara streaming (baca dari database/file besar → transformasi → tulis ke tempat lain) tanpa harus memuat semuanya ke memori sekaligus, sekaligus setiap tahap bisa berjalan pada baris data yang berbeda secara bersamaan (stage 2 sudah memproses item pertama sementara stage 1 masih menghasilkan item kedua).

## 21.4 Fan-in — menggabungkan banyak channel jadi satu

Kebalikan dari pipeline yang **satu jalur** berurutan: **fan-in** menggabungkan **beberapa** channel sumber jadi **satu** channel tujuan.

```go
func fanIn(inputs ...<-chan string) <-chan string {
	out := make(chan string)
	var wg sync.WaitGroup

	for _, in := range inputs {
		wg.Add(1)
		go func(ch <-chan string) {
			defer wg.Done()
			for v := range ch {
				out <- v
			}
		}(in)
	}

	go func() {
		wg.Wait()
		close(out) // ditutup HANYA setelah SEMUA input selesai dikonsumsi
	}()

	return out
}
```

Sudah diverifikasi dengan 3 "producer" (masing-masing menghasilkan 3 item) digabung lewat `fanIn`:
```
total item: 9
 - producer-1-item-0
 - producer-1-item-1
 - producer-1-item-2
 - producer-2-item-0
 - producer-2-item-1
 - producer-2-item-2
 - producer-3-item-0
 - producer-3-item-1
 - producer-3-item-2
```

(Output disortir untuk verifikasi determinstik — urutan **asli** kedatangan item dari `merged` sebenarnya tidak terjamin, karena ketiga producer berjalan konkuren dan bisa "menyelesaikan giliran kirim" dalam urutan berbeda-beda setiap run.)

Poin desain penting: `close(out)` **hanya** dipanggil setelah **semua** goroutine peneruspesan (satu per `input`) selesai — dijamin lewat `wg.Wait()` di goroutine terpisah. Kalau `close(out)` dipanggil terlalu awal (sebelum semua input habis), goroutine yang masih mencoba `out <- v` akan **panic** (`send on closed channel`) — salah satu dari sedikit panic yang **tidak** disebabkan nil pointer/index, tapi murni soal urutan lifecycle channel.

**Kapan pola ini relevan di backend:** menggabungkan hasil dari beberapa sumber independen (misalnya beberapa API eksternal berbeda, atau beberapa shard database) jadi satu aliran data terpadu untuk diproses lebih lanjut.

## 21.5 Graceful shutdown — jangan putus request yang sedang berjalan

Ingat 15.1: backend **hidup terus**, dan harus **dihentikan** suatu saat (deploy versi baru, scaling down, restart). **Graceful shutdown** artinya: ketika sinyal berhenti diterima, server **berhenti menerima request baru**, tapi **tetap menyelesaikan** request yang sudah sedang berjalan, sampai batas waktu tertentu — baru benar-benar exit.

```go
srv := &http.Server{
	Addr:    ":8080",
	Handler: mux,
}

serverErr := make(chan error, 1)
go func() {
	serverErr <- srv.ListenAndServe()
}()

ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
defer stop()

select {
case err := <-serverErr:
	if err != nil && !errors.Is(err, http.ErrServerClosed) {
		log.Fatal("server error:", err)
	}
case <-ctx.Done():
	log.Println("sinyal shutdown diterima, memulai graceful shutdown...")

	shutdownCtx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	if err := srv.Shutdown(shutdownCtx); err != nil {
		log.Println("graceful shutdown gagal:", err)
	} else {
		log.Println("graceful shutdown selesai, semua request tertangani")
	}
}
```

`signal.NotifyContext` (package `os/signal`) membuat `context.Context` yang otomatis **dibatalkan** ketika program menerima sinyal OS tertentu — `os.Interrupt` (Ctrl+C / SIGINT) dan `syscall.SIGTERM` (sinyal standar yang dikirim orchestrator seperti Kubernetes/Docker saat ingin menghentikan container dengan baik, sebelum akhirnya mengirim SIGKILL yang tidak bisa "ditolak" kalau proses tidak berhenti dalam waktu tertentu).

`srv.Shutdown(ctx)` (method bawaan `*http.Server`) melakukan urutan ini secara otomatis:
1. Berhenti menerima **koneksi baru**.
2. **Menunggu** semua request yang sedang aktif diproses sampai selesai.
3. Return begitu semua selesai, **atau** begitu `shutdownCtx` timeout (mana yang lebih dulu) — memberi batas waktu supaya proses shutdown tidak menggantung selamanya kalau ada request yang macet.

### Verifikasi: `Shutdown()` benar-benar menunggu request yang sedang berjalan

Supaya tidak sekadar percaya dokumentasi, ini diuji langsung: kirim request ke endpoint yang butuh 1 detik, **lalu** (200ms kemudian, saat request itu masih di tengah prosesnya) panggil `srv.Shutdown()`, dan ukur berapa lama `Shutdown()` benar-benar selesai serta apa yang diterima client.

```go
mux.HandleFunc("GET /slow-task", func(w http.ResponseWriter, r *http.Request) {
	time.Sleep(1 * time.Second)
	fmt.Fprintln(w, "slow task selesai")
})
// ... server dijalankan di goroutine terpisah ...

// klien mengirim request lambat
go func() {
	resp, _ := http.Get("http://localhost:8096/slow-task")
	// ... baca response ...
}()

time.Sleep(200 * time.Millisecond) // request klien masih berjalan (butuh 1 detik)
shutdownStart := time.Now()
shutdownErr := srv.Shutdown(shutdownCtx)
shutdownDuration := time.Since(shutdownStart)
```

Sudah diverifikasi (dijalankan berulang, hasil konsisten):
```
memulai graceful shutdown, SAAT request lambat masih berjalan...
srv.Shutdown() selesai setelah: 1.076s | error: <nil>
client menerima: slow task selesai
 | error: <nil> | durasi request: 1.013s
```

Ini bukti konkret: `Shutdown()` dipanggil di detik ke-0.2 (200ms setelah request lambat dikirim), tapi **tidak return** sampai detik ke-~1.08 — dia benar-benar **menunggu** request yang butuh 1 detik itu selesai, bukan langsung memutusnya. Client tetap menerima response lengkap (`"slow task selesai"`), bukan koneksi yang terputus paksa.

**Bandingkan dengan tanpa graceful shutdown** (misalnya proses langsung `os.Exit(0)` begitu sinyal diterima, tanpa `Shutdown()`): semua koneksi aktif akan **langsung diputus paksa**, request yang sedang diproses (termasuk yang sudah 99% selesai, misalnya sudah menulis ke database tapi belum sempat mengirim response sukses ke client) akan gagal secara tidak konsisten dari sudut pandang client — persis jenis bug yang sulit direproduksi dan menyebalkan untuk didebug di production.

## 21.6 Rate limiting — melindungi resource dari beban berlebih

**Rate limiting** membatasi **berapa banyak** request yang diterima dalam periode waktu tertentu, melindungi server (atau resource di baliknya, seperti database atau API eksternal) dari kebanjiran request — baik karena traffic organik yang melonjak maupun karena client yang salah konfigurasi (atau serangan).

Package `golang.org/x/time/rate` (dirawat langsung oleh tim Go, kualitas setara stdlib walau secara teknis modul terpisah) menyediakan implementasi **token bucket**: bucket punya kapasitas maksimum ("burst"), terisi ulang dengan rate tertentu per detik, dan setiap request "mengambil" satu token — kalau bucket kosong, request ditolak.

```go
func RateLimitMiddleware(limiter *rate.Limiter) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			if !limiter.Allow() {
				w.WriteHeader(http.StatusTooManyRequests)
				fmt.Fprintln(w, "rate limit exceeded")
				return
			}
			next.ServeHTTP(w, r)
		})
	}
}

limiter := rate.NewLimiter(rate.Limit(5), 2) // 5 request/detik, burst 2
handler := RateLimitMiddleware(limiter)(mux)
```

`limiter.Allow()` mengembalikan `true`/`false` **langsung** (non-blocking) — cocok untuk middleware HTTP yang harus segera memutuskan menerima atau menolak request saat itu juga (ada juga `limiter.Wait(ctx)` yang **blocking** sampai token tersedia atau `ctx` dibatalkan, cocok untuk kasus di mana kamu ingin menunggu alih-alih langsung menolak — misalnya saat kamu sendiri yang memanggil API eksternal yang membatasi rate, bukan sedang melindungi endpoint sendiri).

Sudah diverifikasi dengan dua skenario berbeda terhadap limiter `5 request/detik, burst 2`:

```
10 request BERUNTUN (tanpa delay): 2 OK, 8 ditolak (429)
10 request dengan jarak 250ms (~4/detik): 9 OK, 1 ditolak (429)
```

Skenario pertama (10 request dikirim secepat mungkin, tanpa jeda) hanya meloloskan **2** — persis sesuai `burst=2`, sisanya kena `429 Too Many Requests`. Skenario kedua (request diberi jeda 250ms, setara ~4 request/detik — di bawah limit 5/detik) meloloskan **9 dari 10** (satu ditolak karena bucket masih dalam proses "isi ulang" dari sisa pemakaian skenario pertama yang dijalankan tepat sebelumnya dalam demo yang sama). Ini menunjukkan perilaku token bucket yang sebenarnya: bukan sekadar "hitung request per detik", tapi mekanisme isi-ulang berkelanjutan yang memperbolehkan sedikit lonjakan (`burst`) di atas rate normal.

**Di mana rate limiting biasanya diterapkan di backend nyata:** per-IP address atau per-API-key (bukan satu limiter global untuk semua client, seperti contoh sederhana ini) — supaya satu client yang berlebihan tidak mempengaruhi jatah client lain. Ini butuh **map** dari identitas client ke `*rate.Limiter` masing-masing (dengan mekanisme membersihkan entry lama supaya map tidak tumbuh tanpa batas) — di luar cakupan detail modul ini, tapi penting diketahui sebagai arah pengembangan lanjutan.

## 21.7 Ringkasan pola dan kapan dipakai

| Pola | Kapan dipakai |
|---|---|
| Worker pool (file 19.7) | Jumlah pekerjaan besar/berkelanjutan, ingin jumlah goroutine tetap |
| Semaphore (channel buffered sebagai penghitung slot) | Ingin satu goroutine per item tapi batasi yang aktif bersamaan |
| Pipeline (stage berantai lewat channel) | Pemrosesan data bertahap, tiap tahap bisa jalan konkuren dengan tahap lain |
| Fan-in | Menggabungkan beberapa sumber data konkuren jadi satu aliran |
| `context` cancellation di semua pola di atas | **Selalu** disertakan kalau prosesnya bisa berjalan lama — mencegah goroutine leak (file 19.8) |
| Graceful shutdown (`srv.Shutdown`) | Setiap server HTTP produksi, tanpa kecuali |
| Rate limiting (`x/time/rate`) | Melindungi endpoint dari beban berlebih, terutama yang memanggil resource terbatas (DB, API eksternal berbayar) |

## 21.8 Ringkasan

- Semaphore lewat `chan struct{}` membatasi konkurensi tanpa perlu restrukturisasi jadi worker pool penuh — cocok untuk kasus jumlah pekerjaan sudah diketahui di awal.
- Fitur URL health checker menyatukan `context` (timeout + cancellation), `select` ganda (menghormati context bahkan saat menunggu slot semaphore), dan penulisan ke index slice yang aman karena setiap goroutine memegang index unik.
- Pipeline menghubungkan beberapa stage lewat channel, masing-masing berjalan sebagai goroutine sendiri, memproses data secara streaming.
- Fan-in menggabungkan beberapa channel sumber jadi satu, dengan `close` hanya dipanggil setelah dijamin semua sumber sudah habis (`sync.WaitGroup`).
- Graceful shutdown (`srv.Shutdown`) memastikan request yang sedang berjalan diselesaikan dulu sebelum server benar-benar berhenti — **sudah diverifikasi** benar-benar menunggu (1.08s untuk request 1 detik yang dimulai sebelum shutdown dipanggil), bukan asumsi dari dokumentasi.
- Rate limiting (token bucket, `x/time/rate`) melindungi resource dari beban berlebih, dengan `burst` mengizinkan sedikit lonjakan di atas rate normal.

File berikutnya merapikan sisi observability dan robustness dari semua kode yang sudah dibangun: error handling yang konsisten, logging terstruktur yang benar-benar bisa dianalisis, dan konfigurasi yang tervalidasi sejak awal. Lanjut ke [[22-error-handling-logging-konfigurasi]].
