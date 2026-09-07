# 14. Referensi Cepat: C++ vs Go

Cheat sheet satu halaman untuk dibuka **saat contest**. Semua sudah dibahas detail di file 01-11 — ini cuma rangkuman padat untuk lookup cepat.

## Setup dan menjalankan program

| Kebutuhan | C++ | Go |
|-----------|-----|-----|
| Compile | `g++ -O2 -o a.exe a.cpp` | `go build -o main.exe main.go` |
| Compile + run cepat | - | `go run main.go` |
| Run dengan input file (PowerShell) | `.\a.exe < input.txt` (kalau shell mendukung) | `Get-Content input.txt \| go run main.go` (PowerShell **tidak** dukung `<`) |
| Entry point | `int main() { ... }` | `func main() { ... }` |

## Tipe data

| C++ | Go |
|-----|-----|
| `int` (32-bit) | `int32` |
| `long long` (64-bit) | `int` atau `int64` (di judge modern, `int` Go = 64-bit) |
| `double` | `float64` |
| `char` | `byte` (untuk ASCII) atau `rune` (untuk Unicode) |
| `bool` | `bool` |
| `string` (mutable) | `string` (**immutable**) |
| `auto x = 5;` | `x := 5` |
| `const int N = 5;` | `const N = 5` |

## Variabel dan operator

| C++ | Go |
|-----|-----|
| `int x;` (uninitialized/garbage) | `var x int` (otomatis 0, tidak ada garbage value) |
| `swap(a, b);` | `a, b = b, a` |
| `(a > b) ? a : b` | `if/else`, atau builtin `max(a, b)` (Go 1.21+) |
| `x++` sebagai ekspresi (`arr[i++]`) | tidak ada, `++`/`--` hanya statement berdiri sendiri |
| `if (x)` (cek non-zero implisit) | `if x != 0` (wajib eksplisit, tidak ada implicit int-to-bool) |
| `a & ~b` | `a &^ b` (operator "AND NOT" khusus Go) |
| `static_cast<double>(x)` | `float64(x)` (semua konversi tipe numerik harus eksplisit) |
| Pembagian/modulo negatif | Identik: truncate toward zero, sama seperti C++11+ |

## Struktur kontrol

| C++ | Go |
|-----|-----|
| `for(int i=0;i<n;i++)` | `for i := 0; i < n; i++` |
| `while(cond)` | `for cond` |
| `while(true)` / `for(;;)` | `for {}` |
| `do { } while(cond);` | tidak ada, simulasikan dengan `for { ...; if !cond { break } }` |
| `for (auto& v : arr)` | `for _, v := range arr` |
| `switch` (butuh `break` manual, default fallthrough) | `switch` (otomatis berhenti, butuh `fallthrough` eksplisit untuk lanjut) |
| `break;` keluar nested loop (pakai flag/goto) | `break outerLabel` (labeled break) |
| `goto` untuk keluar nested loop | `break`/`continue` dengan label (lebih idiomatis) |

## Fungsi

| C++ | Go |
|-----|-----|
| `pair<int,int> f()` atau output parameter `&` | `func f() (int, int)` — multiple return native |
| Variadic/overload | `func f(nums ...int)` |
| Lambda `[capture](args){...}` | `func(args) { ... }` (auto-capture by reference) |
| RAII/destructor untuk cleanup | `defer` |
| `try { } catch(...) { }` | return value `error` (kasus normal), `panic`/`recover` (kasus fatal) |
| Rekursi (stack fixed, gampang overflow) | Rekursi (stack tumbuh dinamis, limit defaultnya 1 GB — jauh lebih toleran) |

## Struktur data — Array/Slice (pengganti `vector`)

| C++ | Go |
|-----|-----|
| `vector<int> v;` | `var v []int` atau `v := []int{}` |
| `vector<int> v(n);` | `v := make([]int, n)` |
| `vector<int> v(n, x);` | `v := make([]int, n); for i := range v { v[i] = x }` |
| `v.push_back(x)` | `v = append(v, x)` (WAJIB assign balik!) |
| `v.size()` | `len(v)` |
| `v.capacity()` | `cap(v)` |
| `v.erase(v.begin()+i)` | `v = append(v[:i], v[i+1:]...)` |
| `v.insert(v.begin()+i, x)` | lihat helper `insertAt` di file 05.8 |
| `vector<vector<int>> g(n, vector<int>(m))` | `g := make([][]int, n); for i := range g { g[i] = make([]int, m) }` (WAJIB per baris!) |
| Copy vector (otomatis independen) | `dst := make([]T, len(src)); copy(dst, src)` (harus manual, assignment biasa TIDAK copy) |
| `v1 == v2` (element-wise, C++20 punya ini) | `slices.Equal(v1, v2)` — `==` langsung compile error untuk slice! |

## Struktur data — Map/Set (pengganti `map`/`unordered_map`/`set`)

| C++ | Go |
|-----|-----|
| `unordered_map<K,V> m;` | `m := make(map[K]V)` |
| `m[k] = v;` | `m[k] = v` (WAJIB `make()` dulu, atau panic "assignment to nil map") |
| `m.find(k) != m.end()` | `_, ok := m[k]; ok` |
| `m.erase(k)` | `delete(m, k)` |
| `m.size()` | `len(m)` |
| `unordered_set<T> s;` | `s := make(map[T]bool)` (tidak ada set bawaan) |
| `set<T>` (terurut otomatis) | tidak ada; simpan di map, lalu sort key ke slice manual |
| Custom struct sebagai key (butuh `hash<>` manual) | struct comparable otomatis bisa jadi key |
| Urutan iterasi konsisten/terurut | Urutan iterasi **selalu diacak**, jangan pernah diandalkan |

## String

| C++ | Go |
|-----|-----|
| `std::string s = "hi";` | `s := "hi"` |
| `s[0] = 'H';` (mutable) | tidak bisa langsung; convert ke `[]byte`, modif, convert balik |
| `char c = s[0];` | `b := s[0]` (tipe `byte`, bukan char langsung) |
| `s.length()` | `len(s)` (byte count, bisa beda dari jumlah karakter untuk Unicode) |
| `s.substr(l, len)` | `s[l:l+len]` |
| `ostringstream` untuk build string | `strings.Builder` |
| `stoi(s)` | `strconv.Atoi(s)` (return error, bukan exception) |
| `to_string(n)` | `strconv.Itoa(n)` |
| `c - '0'` | sama persis, `c - '0'` |

## Struct/OOP

| C++ | Go |
|-----|-----|
| `struct Point { int x, y; };` | `type Point struct { X, Y int }` |
| `int* p = &x;` | `p := &x` |
| `p->field` | `p.field` (Go otomatis dereference) |
| Constructor `Point(int x, int y)` | fungsi `func NewPoint(x, y int) *Point` |
| `class Dog : public Animal` | struct embedding (composition, bukan inheritance) |
| `void*` / `std::any` | `any` |
| `dynamic_cast<T*>(ptr)` | `v, ok := x.(T)` |
| Abstract class + `virtual` | `interface` (implicit satisfaction) |
| `template <typename T>` | `[T constraint]` |

## Algoritma — package `sort`/`slices`/`math`

| C++ (`<algorithm>`) | Go |
|----------------------|-----|
| `sort(v.begin(), v.end())` | `sort.Ints(v)` / `slices.Sort(v)` |
| `sort(v.begin(), v.end(), cmp)` | `sort.Slice(v, less)` |
| `stable_sort(...)` | `sort.SliceStable(...)` |
| `lower_bound(...)` | `sort.Search(...)` atau `slices.BinarySearch(...)` atau helper manual (file 11.5) |
| `unique(...)` (butuh sort dulu) | `slices.Compact(...)` (butuh sort dulu juga) |
| `*max_element(...)` | `slices.Max(v)` |
| `__builtin_popcount(x)` | `bits.OnesCount(uint(x))` |
| `abs(x)` untuk int | tidak ada builtin, tulis manual (file 11.1) |
| Bignum (library eksternal) | `math/big` (built-in!) |
| `priority_queue<T>` | implement `heap.Interface` manual (file 10.6) |

## I/O — WAJIB diperhatikan (lihat file 09 untuk detail lengkap)

| C++ | Go |
|-----|-----|
| `cin >> a >> b;` | `fmt.Fscan(reader, &a, &b)` di mana `reader := bufio.NewReader(os.Stdin)` |
| `ios_base::sync_with_stdio(false); cin.tie(0);` | pakai `bufio` (bukan `fmt.Scan` langsung ke `os.Stdin`) |
| `cout << x << "\n";` (loop besar) | `fmt.Fprintln(writer, x)` ke `bufio.Writer`, `defer writer.Flush()` |
| Custom fast-input (opsional di C++ modern) | Custom byte reader (lebih sering perlu di Go untuk $N$ besar, lihat file 09.6) |

## Checklist cepat sebelum submit

- [ ] `append` di-assign balik?
- [ ] Grid 2D di-`make()` per baris?
- [ ] State di-reset antar test case?
- [ ] Pakai `int` (bukan `int32`) untuk hindari overflow?
- [ ] Pakai `bufio` untuk I/O, bukan `fmt.Scan`/`fmt.Println` polos?
- [ ] `defer writer.Flush()` ada?
- [ ] Map sudah `make()` sebelum ditulis?

Kalau ada gejala WA/RE/TLE yang membingungkan, buka [12-perangkap-cpp-ke-go-cheatsheet](12-perangkap-cpp-ke-go-cheatsheet) untuk penjelasan lebih detail per kasus. Kalau butuh starter code, pakai [template.go](template.go).

---

Ini file terakhir bagian Competitive Programming. Kalau kamu sudah nyaman menulis solusi Go untuk soal easy-medium, lanjutkan ke bagian **Backend Engineering** dari modul ini: [[15-pengantar-backend-engineering]] — membahas HTTP server, database, goroutine/channel untuk concurrency, autentikasi, sampai proyek backend nyata yang siap di-deploy.
