# 10. Package Standar untuk Competitive Programming

Go tidak punya STL selengkap C++, tapi standard library-nya menyediakan cukup banyak yang kamu butuhkan, tersebar di beberapa package terpisah (bukan satu header raksasa seperti `<bits/stdc++.h>`). File ini adalah referensi package-package yang paling relevan untuk CP.

## 10.1 Package `sort` — pengganti `<algorithm>` sort-related

### Fungsi siap pakai untuk tipe primitif

```go
ints := []int{5, 2, 8, 1, 9}
sort.Ints(ints)          // ascending, in-place
fmt.Println(ints)        // [1 2 5 8 9]

strs := []string{"banana", "apple", "cherry"}
sort.Strings(strs)       // ascending, in-place
```

Padanan C++: `sort(v.begin(), v.end())`.

### `sort.Slice` — comparator custom (pengganti comparator lambda C++)

Ini yang **paling sering** kamu pakai untuk sorting dengan aturan custom, termasuk multi-key:

```go
type Person struct {
	Name string
	Age  int
}

people := []Person{{"Bob", 25}, {"Alice", 25}, {"Charlie", 20}}
sort.Slice(people, func(i, j int) bool {
	if people[i].Age != people[j].Age {
		return people[i].Age < people[j].Age // urutkan by Age dulu
	}
	return people[i].Name < people[j].Name // kalau Age sama, urutkan by Name
})
fmt.Println(people) // [{Charlie 20} {Alice 25} {Bob 25}]
```

Padanan C++:
```cpp
sort(people.begin(), people.end(), [](const Person& a, const Person& b) {
    if (a.age != b.age) return a.age < b.age;
    return a.name < b.name;
});
```

**Descending order** — cukup balik arah perbandingan:
```go
sort.Slice(ints, func(i, j int) bool { return ints[i] > ints[j] }) // descending
```

### `sort.Slice` TIDAK stable — pakai `sort.SliceStable` kalau butuh

`sort.Slice` **tidak menjamin** elemen dengan key sama tetap dalam urutan relatif aslinya (sama seperti `std::sort` C++ yang juga tidak stable secara default). Kalau kamu butuh urutan relatif terjaga (setara `std::stable_sort`), pakai `sort.SliceStable` — sudah diverifikasi menjaga urutan relatif elemen dengan key sama:

```go
sort.SliceStable(items, func(i, j int) bool { return items[i].K < items[j].K })
```

### `sort.Search` — binary search generik (pengganti `lower_bound`)

```go
arr := []int{1, 3, 3, 5, 7, 9, 9, 9, 11}
idx := sort.Search(len(arr), func(i int) bool { return arr[i] >= 7 })
fmt.Println(idx) // 4 -- index pertama dengan arr[i] >= 7, setara lower_bound
```

`sort.Search` mengasumsikan slice sudah tersusun sedemikian rupa sehingga fungsi predikat menghasilkan `false, false, ..., false, true, true, ..., true` — dan ia mengembalikan index pertama di mana predikat mulai `true`. Ini generik untuk kondisi apapun, tidak harus soal perbandingan angka biasa (juga berguna untuk binary search jawaban / "binary search on answer", dibahas di file 11).

## 10.2 Package `slices` (Go 1.21+) — operasi modern untuk slice

Ini package yang relatif baru, menyediakan operasi generik untuk slice tanpa perlu nulis loop manual:

```go
import "slices"

a := []int{5, 2, 8, 1, 9}

slices.Sort(a)                    // ascending in-place, setara sort.Ints tapi generic (bisa tipe apapun ordered)
fmt.Println(a)                    // [1 2 5 8 9]

slices.Max(a)                     // 9
slices.Min(a)                     // 1
slices.Contains(a, 8)             // true
idx, found := slices.BinarySearch(a, 8) // 3 true

clone := slices.Clone(a)          // COPY independen, aman dari aliasing (lihat file 05)
slices.Reverse(clone)             // reverse in-place
```

### `slices.SortFunc` — pengganti `sort.Slice` dengan sintaks comparator berbeda

```go
slices.SortFunc(people, func(a, b Person) int {
	if a.Age != b.Age {
		return a.Age - b.Age // negatif kalau a < b, positif kalau a > b, 0 kalau sama
	}
	return strings.Compare(a.Name, b.Name)
})
```

Beda dari `sort.Slice` yang comparator-nya return `bool` (`less`), `slices.SortFunc` comparator-nya return `int` (mirip `strcmp`/`compareTo`: negatif, nol, atau positif). Kedua cara **valid dipakai**, pilih salah satu yang lebih nyaman — modul ini akan lebih sering memakai `sort.Slice` di contoh karena lebih umum ditemukan di kode Go CP yang sudah ada.

### `slices.Compact` — BUKAN dedup global, hanya duplikat yang BERURUTAN

Jebakan yang harus diwaspadai: `slices.Compact` hanya menghapus duplikat yang **berurutan** (persis seperti `std::unique` C++, bukan dedup global):

```go
s := []int{1, 1, 2, 2, 3, 1, 1}
s = slices.Compact(s)
fmt.Println(s) // [1 2 3 1] -- angka 1 di akhir TIDAK terhapus karena tidak berurutan dengan 1 di awal!
```

Kalau butuh dedup global (semua duplikat hilang, seperti hasil `set` di C++), **sort dulu**, baru `Compact`:

```go
slices.Sort(s)     // [1 1 1 1 2 2 3]
s = slices.Compact(s) // [1 2 3] -- sekarang benar-benar unique
```

Ini identik dengan idiom C++ `sort(v.begin(), v.end()); v.erase(unique(v.begin(), v.end()), v.end());` — kamu tetap harus sort dulu sebelum `unique`/`Compact` kalau mau dedup global.

## 10.3 Package `math` — pengganti `<cmath>`

```go
math.Sqrt(16)        // 4
math.Pow(2, 10)       // 1024
math.Abs(-5.5)        // 5.5 -- HANYA untuk float64, untuk int pakai fungsi manual (lihat file 11)
math.Floor(3.7)       // 3
math.Ceil(3.2)        // 4
math.Log2(8)          // 3
math.MaxInt64         // 9223372036854775807
math.MaxInt32         // 2147483647
math.MaxInt           // sama seperti MaxInt64 di platform 64-bit
```

Catatan penting: `math.Abs` hanya menerima dan mengembalikan `float64`. Untuk `abs` bilangan bulat, Go **tidak punya built-in** — harus tulis sendiri (dibahas di file 11 bagian helper function umum).

## 10.4 Package `math/bits` — operasi bit level rendah

```go
import "math/bits"

bits.OnesCount(uint(29))      // 4 -- popcount, jumlah bit 1 (29 = 11101 biner)
bits.TrailingZeros(uint(8))   // 3 -- posisi bit 1 pertama dari kanan (8 = 1000)
bits.Len(uint(29))            // 5 -- jumlah bit yang dibutuhkan untuk representasi
bits.LeadingZeros64(uint64(1)) // 63
```

Padanan C++: `__builtin_popcount`, `__builtin_ctz`, `__builtin_clz` (GCC builtin yang sering dipakai di CP C++). `math/bits` adalah versi portable dan resmi didukung di Go, tidak seperti `__builtin_*` yang GCC-specific.

## 10.5 Package `math/big` — bignum, pengganti Python-style arbitrary precision

C++ **tidak punya** bignum bawaan (harus pakai library eksternal atau implementasi manual). Go punya `math/big` di standard library:

```go
import "math/big"

a := big.NewInt(1)
for i := 1; i <= 25; i++ {
	a.Mul(a, big.NewInt(int64(i)))
}
fmt.Println(a.String()) // 15511210043330985984000000 -- 25! (jauh melebihi kapasitas int64)
```

API `math/big` bergaya "mutate in place" (`a.Mul(a, b)` mengubah `a` menjadi `a*b` dan return `a`), berbeda dari kebanyakan operasi Go lain yang biasanya return value baru. Untuk soal yang butuh angka sangat besar (faktorial besar, Fibonacci sangat panjang, dll — biasa muncul di beberapa soal medium), `math/big` adalah jawabannya, tanpa perlu implement bignum manual seperti sering terpaksa dilakukan di C++.

## 10.6 Package `container/heap` — priority queue (TIDAK ada built-in seperti C++)

Ini perbedaan besar dari C++ yang punya `priority_queue<T, Container, Compare>` siap pakai. Di Go, kamu harus **mengimplementasikan interface `heap.Interface`** sendiri (5 method: `Len`, `Less`, `Swap`, `Push`, `Pop`) di atas sebuah slice.

### Min-heap

```go
import "container/heap"

type MinHeap []int

func (h MinHeap) Len() int            { return len(h) }
func (h MinHeap) Less(i, j int) bool  { return h[i] < h[j] } // "<" untuk min-heap
func (h MinHeap) Swap(i, j int)       { h[i], h[j] = h[j], h[i] }
func (h *MinHeap) Push(x interface{}) { *h = append(*h, x.(int)) }
func (h *MinHeap) Pop() interface{} {
	old := *h
	n := len(old)
	x := old[n-1]
	*h = old[:n-1]
	return x
}
```

Pemakaian:
```go
h := &MinHeap{}
heap.Init(h)
for _, v := range []int{5, 2, 8, 1, 9, 3} {
	heap.Push(h, v)
}
for h.Len() > 0 {
	fmt.Println(heap.Pop(h)) // 1 2 3 5 8 9 -- ascending
}
```

### Max-heap — cukup balik logika `Less`

```go
type MaxHeap []int

func (h MaxHeap) Len() int            { return len(h) }
func (h MaxHeap) Less(i, j int) bool  { return h[i] > h[j] } // ">" untuk max-heap
func (h MaxHeap) Swap(i, j int)       { h[i], h[j] = h[j], h[i] }
func (h *MaxHeap) Push(x interface{}) { *h = append(*h, x.(int)) }
func (h *MaxHeap) Pop() interface{} {
	old := *h
	n := len(old)
	x := old[n-1]
	*h = old[:n-1]
	return x
}
```

Sudah diverifikasi kedua versi bekerja benar: `MinHeap` pop dalam urutan ascending `[1 2 3 5 8 9]`, `MaxHeap` pop dalam urutan descending `[9 8 5 3 2 1]`.

Padanan C++:
```cpp
priority_queue<int, vector<int>, greater<int>> minHeap; // min-heap
priority_queue<int> maxHeap; // max-heap (default)
```

Verbose-nya Go di sini memang nyata — 5 method untuk hal yang di C++ cukup 1 baris. **Tapi**, setelah kamu tulis struct heap generik SEKALI (lihat versi generic-nya di file 11.7), kamu bisa reuse untuk semua soal berikutnya tanpa menulis ulang.

### `heap.Fix` dan `heap.Remove` — operasi tambahan

```go
heap.Fix(h, i)      // panggil setelah mengubah h[i] secara manual, re-heapify dari index i
heap.Remove(h, i)   // hapus elemen di index i (bukan cuma dari puncak), lalu re-heapify
```

Sudah diverifikasi keduanya bekerja benar untuk kasus mengubah elemen di tengah heap lalu memperbaikinya, atau menghapus elemen bukan dari puncak — berguna untuk kasus seperti Dijkstra dengan "decrease key" atau menghapus entry yang sudah tidak valid.

## 10.7 Ringkasan mapping cepat C++ → Go

| C++ (`<algorithm>`, dll) | Go |
|---------------------------|-----|
| `sort(v.begin(), v.end())` | `sort.Ints(v)` / `slices.Sort(v)` |
| `sort(v.begin(), v.end(), cmp)` | `sort.Slice(v, less)` / `slices.SortFunc(v, cmp)` |
| `stable_sort(...)` | `sort.SliceStable(...)` |
| `lower_bound(v.begin(), v.end(), x)` | `sort.Search(len(v), pred)` atau `slices.BinarySearch(v, x)` |
| `unique(v.begin(), v.end())` (butuh sort dulu) | `slices.Compact(v)` (butuh sort dulu juga) |
| `*max_element(v.begin(), v.end())` | `slices.Max(v)` |
| `__builtin_popcount(x)` | `bits.OnesCount(uint(x))` |
| `__builtin_ctz(x)` | `bits.TrailingZeros(uint(x))` |
| bignum (library eksternal/manual) | `math/big` (built-in!) |
| `priority_queue<T>` | implement `heap.Interface` manual di atas slice |
| `priority_queue<T, vector<T>, greater<T>>` | sama, cukup balik logika `Less` |

Lanjut ke [11-pola-algoritma-competitive-programming.md](11-pola-algoritma-competitive-programming.md) untuk template algoritma siap pakai.
