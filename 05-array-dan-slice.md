# 5. Array dan Slice

Ini file **paling penting** di seluruh modul. Kalau kamu skip atau baca sambil lalu, kamu akan menghabiskan waktu debug WA yang membingungkan saat contest sungguhan. Slice adalah struktur data yang paling sering dipakai di CP Go (pengganti `vector` C++), dan perilakunya punya beberapa jebakan yang **tidak ada** padanannya di C++.

## 5.1 Array — ukuran fixed, jarang dipakai langsung di CP

```go
var arr [5]int          // [0 0 0 0 0], ukuran BAGIAN DARI TIPE
arr2 := [5]int{1, 2, 3, 4, 5}
arr3 := [...]int{1, 2, 3} // ukuran diinfer dari jumlah elemen -> [3]int
```

Poin penting: `[5]int` dan `[10]int` adalah **tipe yang berbeda** di Go, persis seperti `array<int,5>` vs `array<int,10>` di C++ (bukan seperti C-style array biasa yang lebih fleksibel). Karena keterbatasan ini, **array jarang dipakai langsung** di CP Go — hampir semua kasus yang di C++ kamu tulis sebagai `int arr[100005]`, di Go lebih baik ditulis sebagai **slice**.

### Array adalah value type (di-copy saat assignment)

```go
arr := [3]int{1, 2, 3}
arrCopy := arr       // COPY penuh, bukan reference
arrCopy[0] = 999
fmt.Println(arr)     // [1 2 3] -- arr TIDAK berubah
```

Ini beda dari C-style array C++ yang meluruh jadi pointer. Array Go lebih mirip `std::array` di C++.

## 5.2 Slice — pengganti `vector<T>` C++

Slice adalah "jendela" yang menunjuk ke sebuah underlying array, dengan tiga komponen: **pointer ke data**, **length (`len`)**, dan **capacity (`cap`)**. Inilah struktur data yang **selalu kamu pakai** untuk collection dinamis di CP Go.

```go
var s []int              // nil slice: len=0, cap=0, aman dibaca (len(s)==0)
s2 := []int{1, 2, 3}     // slice literal: len=3, cap=3
s3 := make([]int, 5)     // len=5, cap=5, semua elemen 0
s4 := make([]int, 3, 10) // len=3, cap=10 -- reserve kapasitas seperti vector::reserve
```

Padanan C++:
```cpp
vector<int> v;             // kosong
vector<int> v2 = {1,2,3};  // literal
vector<int> v3(5);         // len 5, semua 0
vector<int> v4;
v4.reserve(10);            // hanya reserve, len tetap 0 -- BEDA dari make([]int, 3, 10)!
```

**Perhatikan bedanya**: `make([]int, 3, 10)` langsung punya **len=3** (3 elemen bisa diakses langsung, semua bernilai 0) sekaligus cap=10 (reserve tambahan). Ini beda dari `vector::reserve` yang tidak mengubah `size()`. Kalau kamu mau versi yang perilakunya seperti `reserve` murni (len=0 tapi cap sudah dialokasikan), tulis:

```go
s := make([]int, 0, 10) // len=0, cap=10
```

### `len()` dan `cap()`

- `len(s)` — jumlah elemen yang valid diakses, setara `v.size()`.
- `cap(s)` — jumlah elemen yang bisa ditampung sebelum perlu realokasi memori baru. **Tidak ada padanan yang sering dicek manual di C++** (jarang orang panggil `v.capacity()`), tapi di Go penting dipahami karena mempengaruhi perilaku `append` (dijelaskan di 5.4).

## 5.3 Slicing syntax — `s[low:high]`

```go
arr := []int{0, 1, 2, 3, 4, 5, 6, 7, 8, 9}
fmt.Println(arr[2:5])  // [2 3 4]  -- index 2,3,4 (high EXCLUSIVE, sama seperti Python)
fmt.Println(arr[:3])   // [0 1 2]  -- dari awal sampai index 2
fmt.Println(arr[7:])   // [7 8 9]  -- dari index 7 sampai akhir
fmt.Println(arr[:])    // seluruh slice
```

Setara dengan `vector::begin()+low` sampai `vector::begin()+high` di C++, tapi dengan sintaks yang jauh lebih ringkas — tidak perlu iterator.

**Detail teknis penting:** hasil slicing **berbagi underlying array** dengan slice aslinya (dijelaskan di 5.5), dan `cap()` dari hasil slicing dihitung dari titik awal sampai akhir underlying array, bukan cuma sampai `high`:

```go
fmt.Println(len(arr[2:5]), cap(arr[2:5])) // len=3, cap=8 (dari index 2 sampai akhir array yang panjangnya 10)
```

## 5.4 `append` — pengganti `push_back`, TAPI dengan jebakan besar

```go
s := []int{1, 2, 3}
s = append(s, 4)       // [1 2 3 4]
s = append(s, 5, 6, 7) // [1 2 3 4 5 6 7], bisa banyak elemen sekaligus
s = append(s, otherSlice...) // pengganti insert range / concat
```

**PENTING: `append` SELALU harus di-assign balik** (`s = append(s, ...)`), karena `append` mungkin mengembalikan slice baru (kalau realokasi terjadi) atau slice yang menunjuk ke array yang sama (kalau tidak). Kalau kamu lupa assign balik, perubahan bisa "hilang" atau malah jadi bug aneh.

### Kapan `append` realokasi, kapan tidak

Slice punya `cap` (kapasitas) yang lebih besar dari `len` biasanya karena strategi growth Go (mirip `vector` yang dobel kapasitas saat penuh — sudah diverifikasi: kapasitas bertumbuh 1→4→8→16→32 mengikuti pola dobel setelah beberapa append pertama). Selama `len` hasil masih `<= cap` slice asli, `append` **tidak** realokasi — ia menulis langsung ke underlying array yang sama dan hanya mengembalikan slice dengan `len` baru. Kalau `len` hasil melebihi `cap`, Go **mengalokasikan array baru** dan menyalin isinya.

Ini **bukan sekadar detail optimisasi** — ini bisa jadi sumber bug nyata:

```go
a := make([]int, 3, 5) // cap=5, ADA ruang kosong
a[0], a[1], a[2] = 1, 2, 3
b := append(a, 4) // TIDAK realokasi (len 4 <= cap 5) -- b berbagi array dengan a!
b[0] = 999
fmt.Println(a[0]) // 999 !! -- a IKUT BERUBAH walaupun kamu cuma modifikasi b
```

Bandingkan dengan kasus cap sudah penuh:

```go
c := make([]int, 3, 3) // cap == len, TIDAK ada ruang kosong
c[0], c[1], c[2] = 1, 2, 3
d := append(c, 4) // realokasi WAJIB terjadi (len 4 > cap 3) -- d punya array baru
d[0] = 999
fmt.Println(c[0]) // 1 -- c TIDAK berubah, karena d sudah "pisah rumah"
```

**Kedua hasil di atas sudah diverifikasi jalan seperti itu.** Kesimpulannya: perilaku `append` **tidak konsisten** secara sekilas — kadang aliasing, kadang tidak — bergantung pada `cap` slice yang di-append. Ini beda total dari `vector::push_back` di C++ yang **tidak pernah** membuat dua vector saling berbagi memori seperti ini (karena di C++ setiap `vector` selalu punya array sendiri, tidak ada konsep "slice dari slice lain" yang built-in seperti Go).

**Aturan aman untuk CP:** kalau kamu butuh slice independen (tidak mau ada aliasing tak terduga), jangan simpan slice lama setelah `append` ke variabel baru tanpa alasan jelas. Kalau memang butuh dua slice independen, pakai `copy()` atau `slices.Clone()` (dibahas file 10).

## 5.5 Sub-slice berbagi underlying array — jebakan kedua

Operasi slicing (`s[low:high]`) **selalu** berbagi underlying array dengan slice asalnya, tanpa terkecuali:

```go
arr := []int{1, 2, 3, 4, 5}
sub := arr[1:3] // [2 3], TAPI menunjuk ke array yang SAMA dengan arr
sub[0] = 999
fmt.Println(arr) // [1 999 3 4 5] -- arr IKUT BERUBAH
```

Ini **beda dari** iterator range C++ yang biasanya kamu pakai untuk sekadar "melihat" sebagian vector — kalau kamu ubah lewat sub-slice, aslinya ikut berubah. Ini sebenarnya **konsisten** (sub-slice memang didesain sebagai "view", bukan copy), tapi programmer C++ sering lupa ini karena kebiasaan `vector` selalu independen kecuali dikirim lewat reference eksplisit.

**Kapan ini berguna:** justru karena sifat ini, sub-slice sangat efisien untuk operasi seperti membagi array jadi beberapa bagian tanpa copy (misal di merge sort, atau membaca "sisa array setelah index i"). **Kapan ini bahaya:** kalau kamu tidak sadar sedang bekerja dengan "view" dan mengira sedang punya copy independen.

## 5.6 Slice 2D — jebakan ketiga (row yang "kebetulan sama")

Untuk grid/matrix, bikin slice 2D dengan alokasi **per baris secara terpisah**:

```go
n, m := 3, 4
grid := make([][]int, n)
for i := range grid {
	grid[i] = make([]int, m) // WAJIB alokasi baru untuk TIAP baris
}
grid[1][2] = 99 // aman, hanya grid[1] yang berubah
```

**Kesalahan yang sangat umum** (dan sudah diverifikasi menghasilkan bug ini): membuat satu slice baris lalu memakainya berulang untuk semua baris:

```go
gridWrong := make([][]int, n)
row := make([]int, m)
for i := range gridWrong {
	gridWrong[i] = row // BUG: SEMUA baris menunjuk ke slice `row` yang SAMA
}
gridWrong[0][0] = 111
fmt.Println(gridWrong) // [[111 0 0 0] [111 0 0 0] [111 0 0 0]] -- SEMUA baris ikut berubah!
```

Padanan C++ yang biasa kamu tulis dan **tidak punya masalah ini**:
```cpp
vector<vector<int>> grid(n, vector<int>(m, 0)); // setiap baris independen otomatis
```

Karena constructor `vector<vector<int>>(n, vector<int>(m))` di C++ melakukan **copy** dari template vector-nya untuk tiap baris, sedangkan di Go, assignment slice **tidak pernah copy** — selalu jadi referensi ke array yang sama. **Selalu panggil `make()` di dalam loop** untuk tiap baris grid 2D, jangan pernah reuse satu slice untuk banyak baris.

## 5.7 `copy()` — membuat duplikat yang benar-benar independen

```go
src := []int{1, 2, 3, 4, 5}
dst := make([]int, 3)
n := copy(dst, src) // copy MIN(len(dst), len(src)) elemen, TIDAK ada aliasing
fmt.Println(n, dst) // 3 [1 2 3]
dst[0] = 999
fmt.Println(src)    // [1 2 3 4 5] -- src TIDAK berubah, benar-benar independen
```

`copy(dst, src)` menyalin elemen sebanyak `min(len(dst), len(src))` dan mengembalikan jumlah elemen yang berhasil disalin. Ini pengganti `std::copy` dari `<algorithm>` C++, tapi built-in tanpa import apapun.

## 5.8 Pola remove dan insert (Go tidak punya `erase`/`insert` bawaan)

C++ punya `vector::erase(it)` dan `vector::insert(it, val)`. Go tidak punya method setara, tapi bisa disusun dari `append` dan slicing:

### Remove tanpa menjaga urutan (O(1) — swap dengan elemen terakhir)

```go
removeUnordered := func(s []int, i int) []int {
	s[i] = s[len(s)-1]
	return s[:len(s)-1]
}
```

### Remove sambil menjaga urutan (O(n))

```go
removeOrdered := func(s []int, i int) []int {
	return append(s[:i], s[i+1:]...)
}
```

### Insert elemen di index tertentu

```go
insertAt := func(s []int, i, v int) []int {
	s = append(s, 0)      // buat ruang kosong di akhir
	copy(s[i+1:], s[i:])  // shift elemen ke kanan
	s[i] = v
	return s
}
```

Ketiganya sudah diverifikasi bekerja benar. Simpan ketiga helper ini — kamu akan sering butuh salah satunya.

## 5.9 Slice sebagai parameter fungsi

Karena slice pada dasarnya adalah "pointer + len + cap" yang dilewatkan **by value**, tapi pointer-nya menunjuk ke array yang sama, maka:

```go
modify := func(s []int) {
	s[0] = 100          // TERLIHAT oleh caller (mengubah underlying array yang sama)
	s = append(s, 999)  // TIDAK TERLIHAT oleh caller kalau realokasi (s lokal jadi menunjuk array baru)
}

a := []int{1, 2, 3}
modify(a)
fmt.Println(a, len(a)) // [100 2 3] 3 -- elemen[0] berubah, TAPI panjang tetap 3
```

Ini penting dipahami: **modifikasi elemen** (`s[i] = x`) di dalam fungsi selalu terlihat di caller (mirip pass-by-reference C++). Tapi **append yang menambah panjang** di dalam fungsi **tidak otomatis terlihat** di caller, kecuali fungsi itu me-return slice barunya dan caller menampung hasilnya. Ini beda dari `vector<int>&` (pass by reference) C++ di mana `push_back` di dalam fungsi **selalu** terlihat oleh caller.

**Aturan praktis:** kalau kamu punya fungsi yang perlu menambah elemen ke slice dan efeknya harus terlihat di caller, fungsi itu harus **return slice hasilnya**, dan caller **wajib** menampung hasil itu:

```go
func tambahElemen(s []int, v int) []int {
	return append(s, v)
}

a := []int{1, 2, 3}
a = tambahElemen(a, 4) // WAJIB assign balik
```

## 5.10 Ringkasan mapping cepat C++ → Go

| C++ | Go |
|-----|-----|
| `vector<int> v;` | `var v []int` atau `v := []int{}` |
| `vector<int> v(n);` | `v := make([]int, n)` |
| `vector<int> v(n, x);` | `v := make([]int, n); for i := range v { v[i] = x }` |
| `v.push_back(x)` | `v = append(v, x)` |
| `v.size()` | `len(v)` |
| `v.capacity()` | `cap(v)` |
| `v.erase(v.begin()+i)` | `v = append(v[:i], v[i+1:]...)` |
| `v.insert(v.begin()+i, x)` | lihat helper `insertAt` di 5.8 |
| `vector<vector<int>> g(n, vector<int>(m))` | `g := make([][]int, n); for i := range g { g[i] = make([]int, m) }` |
| `vector<int> copy = original;` (auto independen) | `dst := make([]int, len(src)); copy(dst, src)` (harus manual!) |
| Sub-range view (jarang dipakai default) | `s[low:high]` (selalu berbagi array, "default behavior") |

**Checklist sebelum submit kalau pakai slice:**
- [ ] Apakah saya assign balik hasil `append`?
- [ ] Apakah saya sengaja ingin dua slice berbagi array, atau saya butuh independen (pakai `copy`/`Clone`)?
- [ ] Kalau bikin grid 2D, apakah saya `make()` di dalam loop untuk tiap baris?

Lanjut ke [06-map-dan-set.md](06-map-dan-set.md).
