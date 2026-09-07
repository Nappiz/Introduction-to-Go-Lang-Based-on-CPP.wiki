# 20. Sync Primitives dan Race Condition

File 19 mengenalkan channel sebagai cara "berbicara" antar goroutine. Tapi kadang beberapa goroutine perlu mengakses **data yang sama secara langsung** (bukan lewat channel) — misalnya cache di memori, counter statistik, atau (seperti sudah kamu lihat sejak file 16) map penyimpanan yang diakses semua request. File ini membahas apa yang terjadi kalau itu dilakukan **tanpa** perlindungan, dan alat-alat di package `sync` untuk melindunginya dengan benar.

## 20.1 Race condition — bug yang selalu ada tapi tidak selalu kelihatan

**Race condition** terjadi ketika dua atau lebih goroutine mengakses variabel yang sama secara konkuren, **setidaknya satu di antaranya menulis**, tanpa sinkronisasi apapun. Ini beda dari bug CP yang biasa kamu temui — race condition **tidak selalu** menghasilkan crash atau hasil salah setiap kali dijalankan. Kadang jalan "benar" 99 kali, lalu di percobaan ke-100 hasilnya salah, tanpa perubahan kode apapun. Ini yang membuatnya salah satu bug paling berbahaya dan paling sulit dilacak di software backend.

Contoh paling sederhana — 1000 goroutine sama-sama meng-increment satu variabel `counter`:

```go
counter := 0
var wg sync.WaitGroup

const numGoroutines = 1000
for i := 0; i < numGoroutines; i++ {
	wg.Add(1)
	go func() {
		defer wg.Done()
		counter++ // BUG: baca-ubah-tulis tanpa lock, dari 1000 goroutine sekaligus
	}()
}

wg.Wait()
fmt.Println("counter akhir:", counter, "(seharusnya", numGoroutines, ")")
```

Sudah diverifikasi menjalankan program ini **berulang kali**. Hasilnya **selalu berbeda**, dan **tidak pernah** 1000:
```
counter akhir: 989 (seharusnya 1000 )
counter akhir: 989 (seharusnya 1000 )
counter akhir: 987 (seharusnya 1000 )
counter akhir: 995 (seharusnya 1000 )
counter akhir: 991 (seharusnya 1000 )
```

**Kenapa ini terjadi:** `counter++` **terlihat** seperti satu operasi atomik, tapi sebenarnya terdiri dari tiga langkah terpisah di level yang lebih rendah: **baca** nilai `counter` saat ini, **tambah** 1, **tulis** balik hasilnya. Kalau dua goroutine kebetulan melakukan langkah "baca" pada saat yang hampir sama (sebelum salah satu sempat "tulis" hasilnya), keduanya membaca nilai yang **sama**, keduanya menambah 1 dari nilai yang sama itu, dan salah satu penulisan akan **menimpa** yang lain — satu increment "hilang" secara efektif. Terjadi berulang-ulang dari 1000 goroutine, hasil akhirnya jadi kurang dari 1000 secara tidak konsisten.

## 20.2 Race detector — `-race`

Bug ini **sulit ditangkap lewat testing biasa**, karena manifestasinya tidak konsisten. Untungnya, Go punya alat bawaan khusus untuk mendeteksi race condition: **race detector**, diaktifkan lewat flag `-race` di `go run`, `go build`, atau `go test`.

```powershell
go run -race main.go
```

Menjalankan kode 20.1 dengan `-race`, sudah diverifikasi hasil aktualnya:

```
==================
WARNING: DATA RACE
Read at 0x00c000094078 by goroutine 9:
  main.main.func1()
      .../main.go:19 +0x7b
Previous write at 0x00c000094078 by goroutine 8:
  main.main.func1()
      .../main.go:19 +0x8d
Goroutine 9 (running) created at:
  main.main()
      .../main.go:17 +0x99
Goroutine 8 (finished) created at:
  main.main()
      .../main.go:17 +0x99
==================
counter akhir: 949 (seharusnya 1000 )
Found 2 data race(s)
exit status 66
```

Race detector menunjukkan **persis** baris kode yang bermasalah (`main.go:19`, yaitu baris `counter++`), goroutine mana yang terlibat, dan apa yang mereka lakukan (`Read` vs `Previous write`) pada alamat memori yang sama. Ini jauh lebih informatif dibanding menebak-nebak dari hasil yang salah secara acak.

**Aturan penting:** jalankan `go test -race ./...` (dibahas lebih lanjut di file 24) sebagai bagian rutin verifikasi kode backend yang punya concurrency, **bukan** cuma `go test` biasa. Race detector punya overhead performa (program jadi lebih lambat dan pakai lebih banyak memori saat `-race` aktif), jadi **tidak** dipakai di build production — tapi **wajib** dipakai di CI/testing lokal. Race detector tidak menjamin menemukan **semua** race (dia mendeteksi race yang benar-benar terjadi selama eksekusi itu, bukan menganalisis semua kemungkinan jalur secara statis), tapi kalau dia melaporkan race, itu **pasti** race sungguhan — tidak ada "false positive".

## 20.3 `sync.Mutex` — mengunci akses ke shared state

**Mutex** (*mutual exclusion*) adalah alat paling dasar untuk mencegah race condition: memastikan hanya **satu** goroutine yang bisa mengeksekusi suatu blok kode ("critical section") pada satu waktu. Kamu sudah memakai ini sejak file 16 (`TaskStore.mu`) tanpa penjelasan detail — sekarang saatnya dijelaskan.

```go
counter := 0
var mu sync.Mutex
var wg sync.WaitGroup

const numGoroutines = 1000
for i := 0; i < numGoroutines; i++ {
	wg.Add(1)
	go func() {
		defer wg.Done()
		mu.Lock()
		counter++
		mu.Unlock()
	}()
}

wg.Wait()
fmt.Println("counter akhir:", counter, "(seharusnya", numGoroutines, ")")
```

Sudah diverifikasi (dijalankan 3x dengan `-race`), hasilnya **konsisten** dan **bersih**:
```
counter akhir: 1000 (seharusnya 1000 )
counter akhir: 1000 (seharusnya 1000 )
counter akhir: 1000 (seharusnya 1000 )
```

Tidak ada lagi `WARNING: DATA RACE`, dan hasilnya selalu tepat 1000. `mu.Lock()` memastikan kalau ada goroutine lain yang sedang di antara `Lock()` dan `Unlock()`-nya, goroutine berikutnya yang memanggil `mu.Lock()` akan **menunggu** (blocking) sampai yang pertama memanggil `Unlock()`. Ini memaksa operasi baca-ubah-tulis `counter++` jadi efektif atomik — tidak ada dua goroutine yang bisa "menyelip" di tengah operasi itu.

### Pola aman: `defer mu.Unlock()`

```go
func (s *TaskStore) Get(id int64) (Task, error) {
	s.mu.Lock()
	defer s.mu.Unlock()
	// ...
}
```

Ini pola yang **sudah** kamu pakai sejak file 16-17. Alasan `defer` dipakai (bukan `Unlock()` manual di akhir fungsi): menjamin lock **selalu** terlepas, bahkan kalau ada `return` di tengah fungsi (banyak sekali di kode nyata untuk early-return saat error) atau bahkan kalau terjadi panic. Lupa `Unlock()` di salah satu jalur keluar fungsi adalah bug serius — semua goroutine lain yang butuh lock yang sama akan **macet selamanya** menunggu lock yang tidak akan pernah dilepas.

### Bahaya: `sync.Mutex` tidak reentrant

Beda dari beberapa bahasa lain yang punya *reentrant lock* (goroutine yang sudah memegang lock boleh Lock lagi tanpa masalah), `sync.Mutex` di Go **tidak** reentrant:

```go
func (c *Counter) Increment() {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.value++
}

func (c *Counter) BadReset() {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.value = 0
	c.Increment() // BUG: Increment() akan coba Lock() lagi, padahal sudah dipegang goroutine ini sendiri
}
```

Sudah diverifikasi, memanggil `BadReset()` menghasilkan **deadlock** — bukan error langsung, tapi macet total sampai Go runtime mendeteksinya:
```
sebelum BadReset (baris ini akan tercetak)
fatal error: all goroutines are asleep - deadlock!
goroutine 1 [sync.Mutex.Lock]:
...
main.(*Counter).Increment(...)
	.../main.go:14 +0x3e
main.(*Counter).BadReset(...)
	.../main.go:24 +0x7a
```

`goroutine 1 [sync.Mutex.Lock]` dan jejak pemanggilan (`BadReset` memanggil `Increment` yang macet di `Lock`) menunjukkan **persis** apa yang terjadi: goroutine ini menunggu lock yang **dipegang oleh dirinya sendiri**, yang tidak akan pernah dilepas karena dia sendiri sedang menunggu. Pelajaran: **jangan** panggil method lain yang juga melakukan `Lock()` pada mutex yang sama, dari dalam blok yang sudah memegang lock itu. Kalau butuh logika bersama, ekstrak jadi fungsi **privat** yang **tidak** melakukan locking sendiri, dipanggil dari method-method publik yang sudah memegang lock.

## 20.4 `sync.RWMutex` — pisahkan lock baca dan tulis

`sync.Mutex` mengunci **total** — bahkan dua goroutine yang **cuma membaca** (tidak mengubah apapun) tetap harus bergiliran, padahal membaca bersamaan sebenarnya aman-aman saja selama tidak ada yang menulis di waktu yang sama. Untuk kasus **baca jauh lebih sering daripada tulis** (sangat umum untuk cache, konfigurasi, dsb), `sync.RWMutex` memberi kontrol lebih halus:

```go
type SafeCache struct {
	mu   sync.RWMutex
	data map[string]int
}

func (c *SafeCache) Get(key string) (int, bool) {
	c.mu.RLock() // read lock -- BOLEH banyak goroutine baca bersamaan
	defer c.mu.RUnlock()
	v, ok := c.data[key]
	return v, ok
}

func (c *SafeCache) Set(key string, value int) {
	c.mu.Lock() // write lock -- EKSKLUSIF, tidak boleh ada reader/writer lain
	defer c.mu.Unlock()
	c.data[key] = value
}
```

Aturan `RWMutex`:
- **`RLock()`** ("read lock") boleh dipegang **banyak goroutine sekaligus** — asalkan tidak ada yang memegang write lock.
- **`Lock()`** ("write lock", method sama seperti `Mutex` biasa) **eksklusif total** — kalau ada goroutine yang memegangnya, tidak ada goroutine lain (baik reader maupun writer lain) yang bisa masuk sampai dilepas.

Sudah diverifikasi jalan bersih dengan `-race` (5 goroutine membaca berulang, 1 goroutine menulis di tengah-tengah): nilai akhir `42` (dari `Set("x", 42)` yang dilakukan writer), tanpa race terdeteksi.

**Kapan pakai `RWMutex` vs `Mutex` biasa:** `RWMutex` **hanya** memberi keuntungan performa kalau operasi baca jauh lebih sering/lama dibanding tulis, dan ada **banyak** goroutine yang membaca bersamaan. Untuk kasus yang jarang dibaca konkuren atau rasio baca-tulis seimbang, `RWMutex` sebenarnya punya overhead sedikit lebih besar dibanding `Mutex` biasa (karena logika internal `RWMutex` lebih kompleks) — jangan pakai "karena kedengarannya lebih canggih", pakai kalau memang pola aksesnya cocok.

## 20.5 `sync.WaitGroup` — rekap dan detail tambahan

Sudah dipakai sejak file 19.3. Detail tambahan yang penting:
- `Add(n)` boleh dipanggil dengan `n` lebih dari 1 sekaligus (`wg.Add(len(items))`), tidak harus selalu `Add(1)` berulang.
- **Jangan** panggil `Add()` **dari dalam** goroutine yang dijalankan `go` — ada risiko race antara `Add` yang terlambat dengan `Wait()` yang sudah keburu selesai menghitung mundur ke nol lebih dulu. Selalu `Add()` di goroutine **pemanggil**, sebelum `go func(){...}()`.
- Sejak Go 1.25, ada juga `WaitGroup.Go(func())` sebagai shortcut yang otomatis memanggil `Add(1)` sebelum menjalankan goroutine dan `Done()` setelahnya — menghilangkan risiko lupa salah satu pasangan `Add`/`Done`. Modul ini tetap mengajarkan pola `Add`/`Done`/`defer` manual karena itu yang paling banyak kamu temui di kode Go yang sudah ada (termasuk kode yang harus kompatibel dengan versi Go lebih lama), tapi kalau lingkunganmu sudah Go 1.25+, `wg.Go(fn)` valid dipakai sebagai pengganti yang lebih ringkas.

## 20.6 `sync.Once` — jalankan sesuatu tepat sekali

Kadang kamu butuh inisialisasi yang **harus** terjadi tepat sekali, meski dipanggil dari banyak goroutine bersamaan (misalnya lazy-loading konfigurasi, atau membuka koneksi ke resource yang mahal untuk dibuat berkali-kali).

```go
var (
	once     sync.Once
	instance *Config
)

func loadConfig() *Config {
	fmt.Println("loadConfig() dipanggil -- ini harus HANYA muncul SEKALI")
	return &Config{APIKey: "secret-123"}
}

func GetConfig() *Config {
	once.Do(func() {
		instance = loadConfig()
	})
	return instance
}
```

Sudah diverifikasi dengan 10 goroutine memanggil `GetConfig()` bersamaan:
```
loadConfig() dipanggil -- ini harus HANYA muncul SEKALI
config akhir: secret-123
```

Pesan `loadConfig() dipanggil...` hanya tercetak **satu kali** meski dipanggil dari 10 goroutine konkuren — `sync.Once` menjamin fungsi di dalam `Do()` **hanya** dieksekusi sekali sepanjang hidup program, dan **semua** pemanggil `Do()` lainnya (baik yang datang sebelum, saat, maupun sesudah eksekusi pertama itu) akan menunggu sampai eksekusi pertama selesai sebelum sama-sama lanjut — tidak ada yang "kebagian" `instance` yang belum sempat diisi.

## 20.7 Package `sync/atomic` — operasi atomik tanpa lock eksplisit

Untuk kasus sesederhana counter atau flag boolean, `sync/atomic` menyediakan tipe yang operasinya **atomik** di level hardware, tanpa perlu `Lock`/`Unlock` eksplisit:

```go
var counter atomic.Int64
var wg sync.WaitGroup

const numGoroutines = 1000
for i := 0; i < numGoroutines; i++ {
	wg.Add(1)
	go func() {
		defer wg.Done()
		counter.Add(1)
	}()
}

wg.Wait()
fmt.Println("counter akhir (atomic):", counter.Load())
```

Sudah diverifikasi: `counter akhir (atomic): 1000` — konsisten, tanpa mutex sama sekali. Tipe atomik yang tersedia di `sync/atomic` (sejak Go 1.19): `atomic.Int32`, `atomic.Int64`, `atomic.Uint32`, `atomic.Uint64`, `atomic.Bool`, `atomic.Value`, dan beberapa lainnya — masing-masing punya method `Load()`, `Store()`, `Add()` (untuk tipe numerik), `CompareAndSwap()`, dll.

**Kapan pakai `atomic` vs `Mutex`:** `atomic` cocok untuk **satu** nilai sederhana (counter, flag) yang di-update secara independen. Begitu kamu butuh mengubah **beberapa** variabel terkait secara konsisten (misalnya `balance` dan `lastUpdated` harus sama-sama berubah "bersamaan" secara logis), `Mutex` lebih tepat — mencoba pakai beberapa variabel atomic terpisah untuk data yang saling terkait justru bisa membuka window race baru di antara operasi-operasi atomik individual itu.

## 20.8 Ringkasan aturan memilih alat sinkronisasi

| Situasi | Alat yang dipakai |
|---|---|
| Satu goroutine perlu menunggu N goroutine lain selesai | `sync.WaitGroup` |
| Beberapa goroutine baca/tulis shared state (struct, map, dll), campuran read-write | `sync.Mutex` |
| Baca jauh lebih sering dari tulis, banyak reader konkuren | `sync.RWMutex` |
| Inisialisasi yang harus tepat sekali walau dipanggil banyak goroutine | `sync.Once` |
| Satu counter/flag sederhana, operasi independen | `sync/atomic` |
| Goroutine perlu **mengirim data/sinyal** ke goroutine lain | channel (file 19), bukan `sync` |
| Tidak yakin apakah kode konkuren aman | Jalankan dengan `-race` sebelum percaya |

## 20.9 Perbandingan mental model untuk yang familiar C++ competitive programming

| Konsep | Analoginya |
|---|---|
| Race condition | Konsep serupa ada di C++ multi-threading (`std::thread` + shared variable tanpa lock) — sama berbahayanya, cuma di CP kamu mungkin belum pernah pakai multi-threading sama sekali |
| `sync.Mutex` | Setara `std::mutex` di C++ (`<mutex>`), API-nya bahkan mirip (`Lock`/`Unlock` vs `lock`/`unlock`) |
| `defer mu.Unlock()` | Setara `std::lock_guard`/`std::unique_lock` (RAII) — otomatis unlock saat keluar scope, walau mekanismenya beda (`defer` vs destructor) |
| Race detector (`-race`) | Mirip **ThreadSanitizer (TSan)** di dunia C++ — konsepnya identik, alat berbeda bahasa |

## 20.10 Ringkasan

- Race condition terjadi ketika beberapa goroutine mengakses variabel sama tanpa sinkronisasi, minimal satu menulis — hasilnya nondeterministic, kadang benar kadang salah, sulit dilacak tanpa alat bantu.
- Race detector (`go run -race`, `go test -race`) mendeteksi race condition secara langsung dengan menunjukkan baris kode dan goroutine yang terlibat — jalankan rutin di testing/CI, jangan di build production (overhead performa).
- `sync.Mutex.Lock()`/`Unlock()` memaksa satu goroutine pada satu waktu di critical section; selalu pasangkan dengan `defer Unlock()`; **tidak reentrant** — jangan panggil ulang `Lock()` dari method lain yang dipanggil saat lock yang sama masih dipegang.
- `sync.RWMutex` memisahkan lock baca (`RLock`, boleh banyak sekaligus) dari lock tulis (`Lock`, eksklusif) — dipakai kalau baca jauh lebih sering dari tulis.
- `sync.Once.Do(fn)` menjamin `fn` dieksekusi tepat sekali walau dipanggil dari banyak goroutine bersamaan.
- `sync/atomic` menyediakan tipe (`atomic.Int64`, dst) dengan operasi atomik tanpa lock eksplisit, untuk kasus counter/flag sederhana.

File berikutnya menggabungkan goroutine, channel, dan sync primitives jadi pola-pola concurrency yang benar-benar dipakai di backend produksi — termasuk implementasi nyata fitur URL health checker yang sudah dijanjikan sejak file 19.1. Lanjut ke [[21-pola-concurrency-backend]].
