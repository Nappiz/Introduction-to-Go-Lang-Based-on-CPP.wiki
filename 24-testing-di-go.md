# 24. Testing di Go

Setiap contoh kode di modul CP dan modul backend ini "diuji" dengan cara dijalankan manual dan dicek outputnya. Itu cukup untuk belajar, tapi **tidak cukup** untuk proyek nyata yang terus berubah — kamu butuh test yang bisa dijalankan **otomatis, berulang kali, oleh siapapun**, tanpa perlu mengingat langkah manual apa yang harus dicoba. File ini membahas `testing`, package standar Go untuk itu.

## 24.1 Kenapa testing beda dari "coba jalanin, terus lihat hasilnya"

Ingat 15.1: di CP, "test" kamu adalah submit ke judge — sekali per solusi, hasilnya pasti (AC atau tidak), dan setelah AC, selesai, tidak perlu dites lagi. Di backend:
- Kode yang sama akan **diubah lagi** nanti (fitur baru, refactor, fix bug lain) — tanpa test otomatis, setiap perubahan berisiko **diam-diam merusak** sesuatu yang sebelumnya sudah benar, tanpa ketahuan sampai muncul di production.
- Testing manual (jalankan server, buka Postman/browser, cek satu-satu) **tidak scalable** begitu jumlah endpoint dan skenario bertambah — dan sangat mudah lupa mengetes ulang skenario lama setelah mengubah sesuatu yang lain.
- Test otomatis jadi **dokumentasi hidup**: kode test menunjukkan dengan tepat bagaimana suatu fungsi seharusnya berperilaku, termasuk edge case yang mungkin sudah dilupakan penulis aslinya.

## 24.2 Unit test dasar

Go punya dukungan testing **bawaan** di package `testing` — tidak perlu install framework eksternal untuk mulai. Konvensi filenya: `namafile_test.go` (selalu diakhiri `_test.go`), diletakkan **di package yang sama** dengan kode yang diuji.

```go
// math.go
package mathutil

import "errors"

func Divide(a, b int) (int, error) {
	if b == 0 {
		return 0, errors.New("mathutil: pembagi tidak boleh nol")
	}
	return a / b, nil
}
```

```go
// math_test.go
package mathutil

import "testing"

func TestDivide(t *testing.T) {
	result, err := Divide(10, 2)
	if err != nil {
		t.Fatalf("Divide(10, 2) mengembalikan error tak terduga: %v", err)
	}
	if result != 5 {
		t.Errorf("Divide(10, 2) = %d, ingin 5", result)
	}
}

func TestDivideByZero(t *testing.T) {
	_, err := Divide(10, 0)
	if err == nil {
		t.Error("Divide(10, 0) seharusnya mengembalikan error, tapi nil")
	}
}
```

Aturan penamaan yang **wajib** diikuti supaya `go test` mengenali fungsi ini sebagai test:
- Nama fungsi **harus** diawali `Test`, diikuti huruf kapital (`TestDivide`, bukan `Testdivide` atau `testDivide`).
- Parameter **harus** `t *testing.T`.

Method `*testing.T` yang paling sering dipakai:
| Method | Efek |
|---|---|
| `t.Error(...)` / `t.Errorf(...)` | Tandai test **gagal**, tapi **lanjutkan** eksekusi sisa fungsi test |
| `t.Fatal(...)` / `t.Fatalf(...)` | Tandai test **gagal**, **langsung hentikan** fungsi test ini (mirip `return` paksa) |

Pakai `Fatal` kalau melanjutkan test tidak masuk akal lagi setelah kegagalan itu (misalnya, kalau `err != nil` padahal seharusnya `nil`, memeriksa `result` selanjutnya cuma buang waktu dan bisa memicu panic susulan yang membingungkan, seperti nil pointer dereference). Pakai `Error` kalau beberapa pengecekan independen dan kamu ingin tahu **semua** yang gagal dalam sekali jalan, bukan cuma yang pertama.

Menjalankan test:
```powershell
go test ./...
go test -v ./...   # -v = verbose, tampilkan tiap test yang jalan (PASS/FAIL individual)
```

Sudah diverifikasi jalan, output aktual (`-v`):
```
=== RUN   TestDivide
--- PASS: TestDivide (0.00s)
=== RUN   TestDivideByZero
--- PASS: TestDivideByZero (0.00s)
PASS
ok  	ch24basic	0.471s
```

### Bagaimana tampilannya kalau test **gagal**

Penting dilihat sekali supaya tidak asing saat menemukannya sungguhan. Sudah diverifikasi dengan test yang sengaja dibuat salah (mengharapkan `IsPrime(9)` bernilai `true`, padahal 9 = 3×3 bukan prima):
```
=== RUN   TestIntentionalFailureDemo
    fail_demo_test.go:10: IsPrime(9) = false, ingin true
--- FAIL: TestIntentionalFailureDemo (0.00s)
FAIL
FAIL	ch24basic	0.412s
FAIL
```

Perhatikan `fail_demo_test.go:10` — `go test` **selalu** menunjukkan file dan baris **tepat** di mana `t.Errorf`/`t.Fatalf` dipanggil, langsung mengarahkan kamu ke lokasi assertion yang gagal, tanpa perlu menebak dari pesan errornya saja.

## 24.3 Table-driven test — pola paling umum dipakai di Go

Menulis satu fungsi test per skenario cepat menjadi berulang-ulang (`TestDivideBy2`, `TestDivideBy3`, dst). Idiom Go yang sangat umum: **table-driven test** — definisikan semua kasus uji sebagai **slice of struct**, lalu loop sekali.

```go
func TestIsPrime_TableDriven(t *testing.T) {
	tests := []struct {
		name string
		n    int
		want bool
	}{
		{"negatif", -5, false},
		{"nol", 0, false},
		{"satu", 1, false},
		{"dua adalah prima terkecil", 2, true},
		{"empat adalah komposit", 4, false},
		{"tujuhbelas adalah prima", 17, true},
		{"seratus adalah komposit", 100, false},
		{"bilangan prima besar", 7919, true},
	}

	for _, tc := range tests {
		t.Run(tc.name, func(t *testing.T) {
			got := IsPrime(tc.n)
			if got != tc.want {
				t.Errorf("IsPrime(%d) = %v, ingin %v", tc.n, got, tc.want)
			}
		})
	}
}
```

`t.Run(name, func(t *testing.T) {...})` membuat **subtest** — setiap baris di tabel jadi test individual dengan nama sendiri, ditampilkan terpisah di output, dan (penting) **satu subtest gagal tidak menghentikan subtest lain** dari tetap dijalankan dan dilaporkan.

Sudah diverifikasi jalan, output aktual (`-v`):
```
=== RUN   TestIsPrime_TableDriven
=== RUN   TestIsPrime_TableDriven/negatif
=== RUN   TestIsPrime_TableDriven/nol
=== RUN   TestIsPrime_TableDriven/satu
=== RUN   TestIsPrime_TableDriven/dua_adalah_prima_terkecil
=== RUN   TestIsPrime_TableDriven/empat_adalah_komposit
=== RUN   TestIsPrime_TableDriven/tujuhbelas_adalah_prima
=== RUN   TestIsPrime_TableDriven/seratus_adalah_komposit
=== RUN   TestIsPrime_TableDriven/bilangan_prima_besar
--- PASS: TestIsPrime_TableDriven (0.00s)
    --- PASS: TestIsPrime_TableDriven/negatif (0.00s)
    ...
```

Perhatikan nama subtest otomatis mengganti spasi jadi underscore (`dua adalah prima terkecil` → `dua_adalah_prima_terkecil`). Manfaat praktis pola ini: menambah kasus uji baru cukup menambah **satu baris** di tabel, tidak perlu menulis fungsi test baru — dan kamu bisa menjalankan **satu** subtest spesifik tanpa yang lain lewat `go test -run TestIsPrime_TableDriven/negatif`.

## 24.4 Testing HTTP handler dengan `net/http/httptest`

Untuk kode backend (Handler dari file 17), testing butuh mensimulasikan request/response HTTP **tanpa** benar-benar menjalankan server dan mengirim request via network sungguhan. Package `net/http/httptest` menyediakan dua pendekatan berbeda.

### Pendekatan 1: `httptest.NewServer` — server HTTP sungguhan, di memori

```go
mock := &mockRepository{
	getFunc: func(ctx context.Context, id int64) (Task, error) {
		return Task{ID: 42, Title: "Task dari mock"}, nil
	},
}
handler := NewHandler(mock)
mux := http.NewServeMux()
handler.Register(mux)

server := httptest.NewServer(mux)
defer server.Close()

resp, err := http.Get(server.URL + "/tasks/42")
```

`httptest.NewServer` menjalankan server HTTP **sungguhan** di port lokal acak (`server.URL` otomatis berisi alamat lengkapnya, misal `http://127.0.0.1:54321`) — request benar-benar lewat jalur network (walau cuma localhost), bukan sekadar memanggil function Go langsung. Cocok untuk test yang ingin memverifikasi **seluruh** jalur HTTP (routing, header, encoding) benar-benar berfungsi, bukan cuma logika Go internalnya.

### Pendekatan 2: `httptest.NewRecorder` — panggil handler langsung, tanpa server

```go
body := strings.NewReader(`{"title":"Belajar testing Go"}`)
req := httptest.NewRequest(http.MethodPost, "/tasks", body)
rec := httptest.NewRecorder() // ResponseWriter palsu yang MEREKAM apa yang ditulis ke sana

handler.create(rec, req)

if rec.Code != http.StatusCreated {
	t.Errorf("status = %d, ingin %d", rec.Code, http.StatusCreated)
}
```

`httptest.NewRecorder()` membuat implementasi `http.ResponseWriter` **palsu** yang cuma merekam apapun yang ditulis ke dalamnya (`rec.Code` untuk status, `rec.Body` untuk body) — tanpa membuka port atau koneksi network apapun. Ini **lebih cepat** dibanding `NewServer` (tidak ada overhead network sama sekali) dan cocok untuk unit test handler **individual** yang tidak butuh menguji lapisan routing.

**Kapan pakai yang mana:** `NewRecorder` untuk unit test cepat per-handler (paling umum dipakai). `NewServer` untuk test yang butuh memverifikasi keseluruhan setup (misalnya middleware chain, routing pattern) benar-benar terhubung dengan benar.

## 24.5 Mocking lewat interface — mengganti dependency nyata dengan versi palsu

Ini alasan **sesungguhnya** kenapa file 17.2 mendesain `Repository` sebagai **interface**, bukan cuma soal "supaya bisa ganti database" (file 18) — manfaat lain yang sama pentingnya adalah **testability**: Handler bisa dites **tanpa** database sungguhan, tanpa network, tanpa apapun yang lambat/tidak deterministik.

```go
// mockRepository adalah implementasi PALSU dari interface Repository,
// khusus untuk testing -- TIDAK ada database sungguhan di sini sama sekali.
type mockRepository struct {
	getFunc    func(ctx context.Context, id int64) (Task, error)
	createFunc func(ctx context.Context, title string) (Task, error)
}

func (m *mockRepository) Get(ctx context.Context, id int64) (Task, error) {
	return m.getFunc(ctx, id)
}

func (m *mockRepository) Create(ctx context.Context, title string) (Task, error) {
	return m.createFunc(ctx, title)
}
```

Pola ini (kadang disebut "function field mock") memakai **field bertipe function** yang di-assign berbeda-beda **per test case** — fleksibel tanpa perlu membuat struct mock baru untuk setiap skenario. Karena `Handler` di file 17.4/24.4 bergantung pada **interface** `Repository`, bukan struct konkret, `mockRepository` ini **memenuhi interface yang sama** dan bisa disuntikkan langsung ke `NewHandler(mock)` tanpa mengubah kode `Handler` sedikit pun.

### Test yang memverifikasi handler memanggil repository dengan benar

```go
func TestHandler_Get_Found(t *testing.T) {
	mock := &mockRepository{
		getFunc: func(ctx context.Context, id int64) (Task, error) {
			if id != 42 {
				t.Errorf("repo.Get dipanggil dengan id=%d, ingin 42", id)
			}
			return Task{ID: 42, Title: "Task dari mock"}, nil
		},
	}
	// ... setup handler + httptest.NewServer seperti 24.4 ...

	resp, _ := http.Get(server.URL + "/tasks/42")
	// ... assert resp.StatusCode == 200, body cocok ...
}

func TestHandler_Get_NotFound(t *testing.T) {
	mock := &mockRepository{
		getFunc: func(ctx context.Context, id int64) (Task, error) {
			return Task{}, ErrNotFound // simulasikan repo TIDAK menemukan task
		},
	}
	// ...
	resp, _ := http.Get(server.URL + "/tasks/999")
	// assert resp.StatusCode == 404
}
```

Sudah diverifikasi jalan (ketiganya, termasuk test `Create` dengan `NewRecorder`), dengan `-race`:
```
=== RUN   TestHandler_Get_Found
--- PASS: TestHandler_Get_Found (0.00s)
=== RUN   TestHandler_Get_NotFound
--- PASS: TestHandler_Get_NotFound (0.00s)
=== RUN   TestHandler_Create
--- PASS: TestHandler_Create (0.00s)
PASS
ok  	ch24httptest	1.980s
```

Poin krusial dari `TestHandler_Get_NotFound`: kita bisa **memaksa** skenario "task tidak ditemukan" terjadi **kapan saja kita mau**, secara deterministik — sesuatu yang sulit dijamin konsisten kalau harus lewat database sungguhan (harus benar-benar menyiapkan data yang **tidak ada** dan berharap tidak ada race dengan test lain yang mungkin mengubah data itu). Ini nilai utama mocking: kontrol penuh atas skenario yang diuji, termasuk skenario error yang mungkin sulit direproduksi secara natural.

## 24.6 Testing kode concurrent — WAJIB pakai `-race`

Ingat file 20.2: race detector mendeteksi race condition secara langsung. Untuk test yang melibatkan goroutine/shared state, `-race` **bukan opsional** — tanpanya, test bisa **lolos padahal kodenya salah**, karena race condition tidak selalu bermanifestasi di setiap run.

```go
func TestSafeCounter_Concurrent(t *testing.T) {
	c := &SafeCounter{} // implementasi BENAR, pakai sync.Mutex
	var wg sync.WaitGroup

	const n = 500
	for i := 0; i < n; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			c.Increment()
		}()
	}
	wg.Wait()

	if got := c.Value(); got != n {
		t.Errorf("Value() = %d, ingin %d", got, n)
	}
}
```

Sudah diverifikasi: dengan implementasi **benar** (pakai `sync.Mutex`), test ini **PASS** konsisten dengan `-race`.

### Demonstrasi nyata: test yang "kadang lolos, kadang gagal" tanpa `-race`

Ini pengalaman langsung yang **penting** dipahami, bukan cuma teori. Dengan implementasi **salah** (`UnsafeCounter`, tanpa mutex sama sekali) dan test yang **sama persis** strukturnya, dijalankan **5 kali berturut-turut tanpa `-race`**:

```
run 1: FAIL - Value() = 497, ingin 500
run 2: PASS
run 3: FAIL - Value() = 499, ingin 500
run 4: PASS
run 5: FAIL - Value() = 494, ingin 500
```

**3 dari 5 kali gagal, 2 dari 5 kali "lolos".** Ini bukan simulasi yang dibuat-buat — ini hasil eksekusi nyata di mesin dengan 20 logical CPU, di mana race condition dengan 500 goroutine cukup sering (tapi **tidak selalu**) bermanifestasi jadi hasil yang salah, tergantung bagaimana OS scheduler kebetulan menjadwalkan goroutine-goroutine itu run itu. Kalau kamu hanya menjalankan test ini **sekali** dan kebetulan dapat run yang "PASS", kamu akan **salah percaya** kodenya benar.

Sekarang test yang **sama persis**, dijalankan dengan `-race`:

```
==================
WARNING: DATA RACE
Read at 0x00c00000a388 by goroutine 10:
  ch24racetest.(*UnsafeCounter).Increment()
      .../counter_buggy.go:10 +0x7e
  ch24racetest.TestUnsafeCounter_Concurrent.func1()
      .../counter_buggy_test.go:17 +0x79

Previous write at 0x00c00000a388 by goroutine 9:
  ch24racetest.(*UnsafeCounter).Increment()
      .../counter_buggy.go:10 +0x90
  ...
==================
--- FAIL: TestUnsafeCounter_Concurrent (0.00s)
    counter_buggy_test.go:23: Value() = 490, ingin 500
    testing.go:1617: race detected during execution of test
FAIL
```

Dengan `-race`, test ini **selalu** gagal (dan Go sendiri menambahkan baris `race detected during execution of test` di luar assertion manual kamu) — **tidak peduil** apakah `Value()` kebetulan menghasilkan angka yang "benar" atau tidak pada run tertentu. Race detector mendeteksi **akses memori yang tidak aman itu sendiri**, bukan cuma menunggu simtomnya (hasil salah) muncul secara kebetulan.

**Kesimpulan yang wajib dipegang:** untuk **semua** test yang melibatkan goroutine, jalankan `go test -race`, **bukan** `go test` polos. Idealnya, ini diatur sebagai **default** command test di proyek (lewat Makefile, script, atau CI config) supaya tidak ada yang lupa.

## 24.7 Test coverage

```powershell
go test -cover ./...
```

Sudah diverifikasi, output aktual: `ok  ch24httptest  1.388s  coverage: 70.4% of statements`. Angka ini menunjukkan berapa persen **baris kode** (bukan skenario logis) yang tereksekusi setidaknya sekali selama test berjalan. Untuk laporan lebih detail (baris mana yang **belum** tertutup):

```powershell
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out
```

Command kedua membuka laporan visual di browser, menandai baris yang tercover (hijau) vs tidak (merah). **Peringatan penting soal coverage:** persentase tinggi **tidak** menjamin test-nya bagus — kode bisa "tereksekusi" tanpa assertion yang benar-benar memverifikasi apapun bermakna. Coverage adalah alat untuk **menemukan area yang benar-benar belum diuji sama sekali** (0% pada suatu fungsi jelas berarti belum ada test apapun untuknya), bukan target angka yang dikejar tanpa mempertimbangkan kualitas assertion di dalamnya.

## 24.8 Ringkasan struktur test untuk Task Manager API

Mengikuti struktur proyek dari file 17.9:
```
internal/task/
├── task.go
├── repository.go
├── service.go
├── service_test.go      <- unit test Service, mock Repository
├── handler.go
└── handler_test.go      <- test Handler via httptest, mock Service (atau Repository)
```

Konvensi umum: **satu file test per file implementasi**, dites di layer masing-masing dengan dependency di bawahnya **di-mock**. Service dites dengan mock Repository (tidak perlu database sungguhan). Handler dites dengan mock Service atau Repository (tidak perlu HTTP roundtrip sungguhan kecuali memang sengaja pakai `httptest.NewServer` untuk verifikasi routing). Setiap layer diuji **terisolasi**, konsisten dengan filosofi pemisahan layer dari file 17.1.

## 24.9 Perbandingan mental model untuk yang familiar C++ competitive programming

| Konsep CP | Konsep Testing Backend |
|---|---|
| Contoh input/output di soal | Test case individual (`TestXxx` atau baris di table-driven test) |
| Judge menjalankan semua test case tersembunyi | `go test ./...` menjalankan semua test yang ada di proyek |
| Verdict AC/WA/RE/TLE | `PASS`/`FAIL` per test, dengan pesan spesifik dari `t.Errorf` |
| Stress testing (generate random input, bandingkan brute force vs solusi cepat) | Property-based testing / fuzzing (`testing/quick`, atau `go test -fuzz`, di luar cakupan modul ini tapi konsepnya mirip) |
| Menulis ulang solusi dari nol tiap soal baru | Test **tetap ada** dan dijalankan ulang setiap kali kode diubah, melindungi dari regresi |

## 24.10 Ringkasan

- File test diakhiri `_test.go`, fungsi test diawali `Test` + huruf kapital, parameter `t *testing.T`. `t.Error`/`t.Errorf` gagal-tapi-lanjut, `t.Fatal`/`t.Fatalf` gagal-dan-berhenti.
- Table-driven test (`[]struct{...}` + `t.Run`) adalah idiom standar Go untuk banyak skenario tanpa duplikasi fungsi test.
- `httptest.NewRecorder` untuk unit test handler cepat tanpa network; `httptest.NewServer` untuk test yang butuh jalur HTTP sungguhan (localhost).
- Mocking dilakukan lewat interface (bukan library mocking framework khusus, meski itu juga valid) — dependency (`Repository`, dll) diganti versi palsu yang dikontrol penuh oleh test, memungkinkan simulasi skenario apapun (termasuk error) secara deterministik.
- Kode concurrent **wajib** dites dengan `go test -race` — test tanpa `-race` bisa lolos secara **tidak konsisten** (kadang pass kadang fail) meski kodenya salah, terverifikasi langsung: 3 dari 5 run gagal tanpa `-race` untuk kode yang sama, sementara `-race` selalu menangkapnya.
- `go test -cover` mengukur baris kode yang tereksekusi selama test — berguna menemukan area yang benar-benar belum diuji, tapi bukan ukuran kualitas test.

File berikutnya menyatukan **semua** materi file 15-24 jadi satu proyek Task Manager API yang utuh dan bisa dijalankan end-to-end. Lanjut ke [[25-proyek-capstone-backend]].
