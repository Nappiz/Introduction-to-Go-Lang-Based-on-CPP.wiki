# 6. Map dan Set

## 6.1 Map basics — pengganti `std::map` / `std::unordered_map`

Go hanya punya **satu** tipe map built-in: `map[K]V`, dan implementasinya **hash map** (mirip `unordered_map`, bukan `map` C++ yang terurut berdasarkan key). Tidak ada map yang otomatis terurut berdasarkan key di standard library Go — kalau butuh itu, harus sort manual dari slice key (dibahas di 6.6).

```go
m := make(map[string]int)
m["a"] = 1
m["b"] = 2
fmt.Println(m["a"], m["b"]) // 1 2
fmt.Println(len(m))        // 2

m2 := map[string]int{"x": 1, "y": 2} // literal
```

Padanan C++:
```cpp
unordered_map<string, int> m;
m["a"] = 1;
m["b"] = 2;
cout << m["a"] << m["b"];
cout << m.size();
```

Kompleksitas operasi (`get`, `set`, `delete`) **rata-rata O(1)**, sama seperti `unordered_map`. Kalau butuh key terurut seperti `std::map`, lihat 6.6.

## 6.2 Zero value trap — beda halus dari `std::map::operator[]`

Membaca key yang tidak ada di map **tidak panic** — mengembalikan **zero value** dari tipe value-nya:

```go
m := make(map[string]int)
fmt.Println(m["notexist"]) // 0 (zero value int), TIDAK panic
```

Ini **mirip** perilaku `std::map::operator[]` di C++ yang juga tidak crash untuk key baru. **TAPI ada perbedaan penting**: di C++, `m["x"]` (bahkan cuma untuk *membaca*) akan **menyisipkan** key `"x"` dengan default value kalau belum ada, sehingga `m.size()` bertambah. Di Go, **membaca saja tidak pernah menyisipkan apapun**:

```go
m := make(map[string]int)
_ = m["x"] // hanya membaca
fmt.Println(len(m)) // 0 -- TIDAK bertambah, beda dari C++!
```

```cpp
// C++ -- operator[] pada std::map/unordered_map MENYISIPKAN kalau baca key baru
unordered_map<string,int> m;
m["x"]; // ini menyisipkan {"x": 0}, size() jadi 1!
cout << m.size(); // 1
```

Kalau kamu terbiasa mengandalkan efek samping ini di C++ (jarang disengaja tapi kadang jadi bug tersembunyi juga di C++), **jangan** bawa asumsi itu ke Go — di Go, `len(m)` hanya berubah lewat assignment eksplisit (`m[key] = value`) atau `delete()`.

## 6.3 Idiom `value, ok := m[key]` — cara paling aman cek keberadaan key

Karena membaca key yang tidak ada mengembalikan zero value (bisa ambigu — apakah `0` berarti key tidak ada, atau memang value-nya `0`?), Go menyediakan bentuk **dua nilai return** untuk operasi indexing map:

```go
m := map[string]int{"a": 1}

v, ok := m["a"]
fmt.Println(v, ok) // 1 true

v2, ok2 := m["z"]
fmt.Println(v2, ok2) // 0 false -- ok2 memberitahu key memang tidak ada
```

Padanan C++ untuk mengecek keberadaan key tanpa efek samping insert:
```cpp
if (m.find("a") != m.end()) { ... }
// atau C++20:
if (m.contains("a")) { ... }
```

**Idiom `if v, ok := m[key]; ok { ... }`** akan sangat sering kamu tulis di Go — ini setara `m.find(key) != m.end()` tapi langsung dapat value-nya juga dalam satu baris.

## 6.4 `delete()` — pengganti `erase`

```go
m := map[string]int{"a": 1, "b": 2}
delete(m, "a")
fmt.Println(len(m)) // 1

delete(m, "notexist") // AMAN, tidak panic walau key tidak ada
```

Padanan C++: `m.erase("a")`. Perilakunya sama-sama aman dipanggil untuk key yang tidak ada (tidak throw/panic).

## 6.5 Nil map — baca aman, tulis PANIC

Zero value dari tipe `map` adalah `nil` (bukan map kosong yang teralokasi). Ini penting:

```go
var m map[string]int // nil map, BELUM di-make()

fmt.Println(m["x"])       // 0 -- baca dari nil map AMAN
fmt.Println(len(m))       // 0
v, ok := m["x"]
fmt.Println(v, ok)        // 0 false

m["x"] = 1 // PANIC runtime: "assignment to entry in nil map"
```

**Aturan wajib:** sebelum melakukan **penulisan** (`m[k] = v`) ke map, pastikan sudah di-inisialisasi dengan `make(map[K]V)` atau literal `map[K]V{...}`. Membaca dari nil map aman-aman saja (berguna misalnya untuk parameter fungsi opsional), tapi menulis akan selalu panic (setara Runtime Error di judge).

```go
var m map[string]int
m = make(map[string]int) // wajib sebelum menulis
m["x"] = 1 // sekarang aman
```

## 6.6 Tidak ada `set` bawaan — polanya pakai `map[T]bool`

Go **tidak punya** tipe `set` di standard library. Pengganti standarnya adalah `map[T]bool` (atau `map[T]struct{}` untuk versi paling hemat memori):

```go
set := make(map[int]bool)
set[5] = true
set[10] = true
set[5] = true // duplikat, tidak masalah, tetap 1 entry

fmt.Println(len(set)) // 2 -- ini jumlah elemen unik di set

_, exists := set[5]
fmt.Println(exists) // true
_, exists2 := set[99]
fmt.Println(exists2) // false
```

Padanan C++:
```cpp
unordered_set<int> set;
set.insert(5);
set.insert(10);
cout << set.size(); // 2
cout << set.count(5); // 1 (truthy)
```

### Versi hemat memori: `map[T]struct{}`

`struct{}` adalah "empty struct" yang berukuran nol byte — dipakai kalau kamu benar-benar tidak butuh menyimpan value apapun (murni membership check), dan mau paling hemat memori:

```go
set2 := make(map[int]struct{})
set2[7] = struct{}{}
_, ok := set2[7]
fmt.Println(ok) // true
```

Untuk soal easy-medium, `map[T]bool` sudah lebih dari cukup dan lebih mudah dibaca — pakai `map[T]struct{}` hanya kalau kamu tahu itu penting (soal dengan constraint memori ketat).

### Kalau butuh `set` terurut (pengganti `std::set` / `std::map` C++)

Karena tidak ada balanced tree map bawaan di Go, kalau butuh iterasi **terurut** (yang di C++ otomatis didapat dari `std::set`/`std::map`), pola standarnya: simpan data di `map` biasa untuk O(1) lookup, lalu kalau butuh urutan, ambil semua key ke slice dan `sort` manual:

```go
m := map[int]bool{5: true, 1: true, 3: true}
keys := make([]int, 0, len(m))
for k := range m {
	keys = append(keys, k)
}
sort.Ints(keys) // sekarang keys terurut: [1 3 5]
```

`sort.Ints` dan package `sort` dibahas lengkap di file 10. Untuk kebanyakan soal easy-medium, kebutuhan "terurut" biasanya bisa diselesaikan dengan sort sekali di awal + pointer/index, tanpa perlu struktur data tree yang self-balancing.

## 6.7 Struct sebagai key map

Selama semua field-nya **comparable** (bisa dibandingkan dengan `==`, seperti int, string, bool — bukan slice/map/function), struct bisa langsung dipakai sebagai key map:

```go
type Point struct{ X, Y int }

visited := make(map[Point]bool)
visited[Point{1, 2}] = true
fmt.Println(visited[Point{1, 2}]) // true
fmt.Println(visited[Point{3, 4}]) // false
```

Ini sangat berguna untuk BFS/DFS di grid 2D (state = koordinat), atau memoization DP dengan multiple state (misalnya `map[[2]int]int64` untuk DP dua dimensi tanpa perlu slice 2D eksplisit).

Padanan C++ untuk kasus ini biasanya butuh custom hash function:
```cpp
struct Point { int x, y; };
// perlu definisikan operator== dan std::hash<Point> manual untuk dipakai di unordered_map!
```

Go **tidak butuh** definisi hash manual — struct comparable otomatis bisa jadi map key. Ini salah satu kenyamanan Go dibanding C++ untuk kasus ini.

## 6.8 Urutan iterasi map — DIACAK SENGAJA, jangan pernah diandalkan

Ini beda besar dari kebiasaan C++. Kalau kamu iterasi `for k := range m`, urutannya **tidak deterministik** — bisa berbeda antar run program yang sama, atau bahkan antar iterasi dalam program yang sama:

```go
m := map[int]int{1: 1, 2: 2, 3: 3, 4: 4, 5: 5}
for k := range m {
	fmt.Println(k)
}
```

Sudah diverifikasi dengan menjalankan program yang sama beberapa kali: urutan iterasi **berubah-ubah antar run** (kadang `[1 2 3 4 5]`, kadang `[3 4 5 1 2]`, dst). Ini bukan bug, ini **perilaku yang sengaja dirancang** oleh tim Go untuk mencegah developer secara tidak sengaja mengandalkan urutan tertentu.

Bandingkan dengan `unordered_map` di C++ yang urutannya **konsisten** dalam satu run program (walau tidak dijamin sama antar implementasi compiler), atau `std::map` yang selalu terurut berdasarkan key.

**Konsekuensi untuk CP:** kalau soal butuh output dalam urutan tertentu (misal urutan ascending berdasarkan key atau urutan insertion), **jangan pernah** langsung iterasi map dan print. Selalu ambil key/value ke slice dulu, sort kalau perlu, baru iterasi slice itu untuk output.

```go
// SALAH kalau soal butuh urutan tertentu
for k, v := range m {
	fmt.Println(k, v) // urutan tidak terjamin!
}

// BENAR
keys := make([]int, 0, len(m))
for k := range m {
	keys = append(keys, k)
}
sort.Ints(keys)
for _, k := range keys {
	fmt.Println(k, m[k])
}
```

## 6.9 Ringkasan mapping cepat C++ → Go

| C++ | Go |
|-----|-----|
| `unordered_map<K,V> m;` | `m := make(map[K]V)` |
| `m[k] = v;` (insert/update) | `m[k] = v` |
| `m.find(k) != m.end()` | `_, ok := m[k]; ok` |
| `m.count(k)` | `_, ok := m[k]; ok` |
| `m.erase(k)` | `delete(m, k)` |
| `m.size()` | `len(m)` |
| `unordered_set<T> s;` | `s := make(map[T]bool)` |
| `s.insert(x)` | `s[x] = true` |
| `struct` custom perlu `hash<>` manual untuk jadi key | struct comparable otomatis bisa jadi key, tanpa setup |
| Urutan iterasi konsisten dalam satu run (`unordered_map`) atau terurut (`map`) | Urutan iterasi **selalu diacak**, harus sort manual kalau perlu urutan |

**Checklist sebelum submit kalau pakai map:**
- [ ] Sudah `make()` sebelum menulis ke map (bukan cuma `var m map[K]V` lalu langsung `m[k]=v`)?
- [ ] Kalau soal butuh urutan output tertentu, sudah sort key/value ke slice dulu, bukan iterasi map langsung?
- [ ] Kalau cuma butuh cek "apakah key ada", pakai idiom `_, ok := m[k]` bukan bandingkan value ke zero value (karena zero value bisa ambigu dengan value asli)?

Lanjut ke [07-string-rune-byte.md](07-string-rune-byte.md).
