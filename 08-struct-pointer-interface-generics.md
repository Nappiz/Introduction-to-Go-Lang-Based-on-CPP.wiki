# 8. Struct, Pointer Receiver, Interface, dan Generics

## 8.1 Struct — pengganti `struct`/`class` sederhana C++

```go
type Point struct {
	X, Y int
}

p := Point{X: 1, Y: 2}    // named field, urutan bebas, paling aman ditulis
p2 := Point{3, 4}         // positional, HARUS sesuai urutan definisi field

fmt.Println(p.X, p.Y)     // akses field dengan titik, sama seperti C++

var p3 Point              // zero value: {0 0} -- semua field otomatis zero value-nya
```

Padanan C++:
```cpp
struct Point {
    int x, y;
};
Point p = {1, 2};
Point p2; // uninitialized di C++! beda dari Go yang otomatis {0, 0}
```

Sekali lagi konsep zero value dari file 02 berlaku di sini — struct yang dideklarasikan tanpa nilai awal **otomatis** semua field-nya jadi zero value, tidak ada "garbage value" seperti struct C++ yang dideklarasikan tanpa inisialisasi di stack.

## 8.2 Struct adalah value type — assignment = copy penuh

Sama seperti array (file 05), struct di-copy penuh saat assignment, **bukan** reference:

```go
p1 := Point{1, 2}
p2 := p1 // COPY penuh
p2.X = 999
fmt.Println(p1) // {1 2} -- p1 TIDAK berubah
```

Ini sama seperti struct biasa (bukan lewat pointer) di C++. Kalau kamu butuh dua variabel yang menunjuk struct yang sama, harus eksplisit pakai pointer (`*Point`), dibahas 8.4.

## 8.3 Struct comparable dengan `==`

Kalau semua field-nya comparable (int, string, bool, dll — bukan slice/map/func), struct otomatis bisa dibandingkan dengan `==`:

```go
p1 := Point{1, 2}
p2 := Point{1, 2}
p3 := Point{3, 4}
fmt.Println(p1 == p2) // true
fmt.Println(p1 == p3) // false
```

Ini **tidak butuh** operator overload manual seperti C++ (`bool operator==(const Point&) const`). Kelebihan ini juga membuat struct langsung bisa dipakai sebagai map key (sudah dibahas di file 06.7).

## 8.4 Pointer — konsep sama dengan C++, sintaks lebih sederhana

```go
x := 5
p := &x        // p bertipe *int, menyimpan alamat x
fmt.Println(*p) // 5 -- dereference dengan *
*p = 10
fmt.Println(x)  // 10 -- x ikut berubah
```

Padanan C++: `int* p = &x; cout << *p; *p = 10;` — konsepnya **identik**. Bedanya, Go **tidak punya pointer arithmetic** (`p++`, `p + 1` tidak valid untuk pointer biasa di Go) dan **tidak punya `->`** — akses field lewat pointer struct tetap pakai `.` (dijelaskan berikutnya), Go otomatis dereference untuk kamu.

## 8.5 Value receiver vs pointer receiver — konsep paling penting soal method

Method di Go didefinisikan dengan "receiver" — mirip method C++, tapi sintaksnya terpisah dari definisi struct:

```go
type Counter struct{ n int }

// VALUE receiver -- menerima COPY struct, modifikasi TIDAK terlihat di caller
func (c Counter) IncValue() {
	c.n++
}

// POINTER receiver -- menerima ALAMAT struct, modifikasi TERLIHAT di caller
func (c *Counter) IncPointer() {
	c.n++
}
```

```go
c := Counter{n: 0}
c.IncValue()
fmt.Println(c.n) // 0 -- TIDAK berubah! IncValue cuma mengubah copy lokal

c.IncPointer()
fmt.Println(c.n) // 1 -- berubah, karena IncPointer punya akses ke alamat c yang asli
```

**Ini setara** dengan pilihan antara `void IncValue(Counter c)` (pass by value, tidak ada efek ke caller) vs `void IncPointer(Counter& c)` / `void IncPointer(Counter* c)` (pass by reference/pointer, ada efek ke caller) di C++, tapi di Go dibungkus sebagai syntax method langsung.

**Kabar baik:** kamu **tidak perlu** menulis `(&c).IncPointer()` secara eksplisit. Go otomatis mengambil alamat `c` untuk kamu selama `c` adalah variabel yang addressable:

```go
c.IncPointer() // Go otomatis translate jadi (&c).IncPointer()
```

Ini beda dari C++ di mana kamu harus eksplisit pilih `.` (untuk objek/reference) atau `->` (untuk pointer) sesuai tipe variabelnya. Di Go, **selalu pakai `.`**, baik untuk struct langsung maupun pointer ke struct:

```go
c := &Counter{n: 5}
c.IncPointer() // otomatis dereference, TIDAK perlu (*c).IncPointer() atau c->n
fmt.Println(c.n) // 6
```

**Aturan praktis untuk CP: kalau method mengubah state struct, SELALU pakai pointer receiver.** Kalau cuma membaca (misal method `Area()` yang cuma menghitung dan return), value receiver juga boleh, tapi kebanyakan kode Go modern tetap konsisten pakai pointer receiver untuk semua method dari satu tipe supaya tidak membingungkan.

## 8.6 Constructor pattern — Go tidak punya constructor bawaan

Tidak ada keyword `constructor` atau method otomatis seperti `Counter()` di C++. Konvensinya: buat fungsi biasa bernama `NewXxx` yang mengembalikan pointer ke struct baru:

```go
type Graph struct {
	adj [][]int
}

func NewGraph(n int) *Graph {
	return &Graph{adj: make([][]int, n)}
}

func (g *Graph) AddEdge(u, v int) {
	g.adj[u] = append(g.adj[u], v)
	g.adj[v] = append(g.adj[v], u)
}

g := NewGraph(5)
g.AddEdge(0, 1)
g.AddEdge(1, 2)
```

Ini pola yang **sangat umum** dipakai di CP Go untuk struktur data seperti DSU, Graph, segment tree, dll (contoh lengkap DSU ada di file 11).

## 8.7 Struct embedding — pengganti (sebagian) inheritance

Go **tidak punya class inheritance** seperti C++ (`class Dog : public Animal`). Sebagai gantinya, Go punya **embedding** — menaruh satu struct di dalam struct lain tanpa nama field, sehingga field dan method-nya otomatis "naik" ke struct luar:

```go
type Animal struct {
	Name string
}

func (a Animal) Speak() string {
	return a.Name + " makes a sound"
}

type Dog struct {
	Animal // embedded, tanpa nama field
	Breed  string
}

d := Dog{Animal: Animal{Name: "Rex"}, Breed: "Labrador"}
fmt.Println(d.Name)    // "Rex" -- akses field embedded langsung, seolah field Dog sendiri
fmt.Println(d.Speak())  // "Rex makes a sound" -- method embedded juga ikut naik
```

Ini **bukan** inheritance sungguhan (tidak ada polymorphism otomatis, tidak ada virtual method) — ini murni **composition** yang disyntax-gula supaya terasa seperti inheritance untuk kasus akses field/method sederhana. Untuk CP, embedding jarang dibutuhkan kecuali kamu membuat struktur data yang extend struktur data lain (misal custom heap yang extend slice, dibahas di file 11).

## 8.8 `any` (dulu `interface{}`) — tipe yang bisa menampung apa saja

`any` adalah alias untuk `interface{}` (kosong interface) sejak Go 1.18, dan bisa diisi dengan value bertipe **apapun** — mirip `void*` C++ tapi type-safe, atau mirip `std::any` C++17:

```go
var x any = 42
fmt.Println(x) // 42

values := []any{1, "hello", 3.14, true} // slice yang isinya campuran tipe
for _, v := range values {
	fmt.Println(v)
}
```

Untuk CP, `any` paling sering muncul secara **tidak langsung** lewat `fmt.Println(a, b, c)` (parameternya `...any`), atau kalau kamu butuh container yang isinya campuran tipe (jarang, tapi kadang berguna untuk struct heap generic sebelum Go 1.18 populer generics-nya).

### Type assertion — "cast" dari `any` ke tipe konkret

```go
var x any = 42
if v, ok := x.(int); ok {
	fmt.Println("int:", v)
}
if _, ok := x.(string); !ok {
	fmt.Println("bukan string")
}
```

Padanan konsepnya `dynamic_cast` C++, tapi dengan pola `ok` yang sama seperti map (file 06) — aman, tidak panic kalau assertion gagal (selama kamu pakai bentuk dua-return `v, ok := ...`).

### Type switch — assertion untuk banyak kemungkinan tipe

```go
values := []any{1, "hello", 3.14, true}
for _, v := range values {
	switch t := v.(type) {
	case int:
		fmt.Println("int:", t)
	case string:
		fmt.Println("string:", t)
	case float64:
		fmt.Println("float64:", t)
	default:
		fmt.Println("other:", t)
	}
}
```

## 8.9 Interface — kontrak method (mirip abstract base class C++, tapi implisit)

```go
type Shape interface {
	Area() float64
}

type Rectangle struct{ W, H float64 }
type Circle struct{ R float64 }

func (r Rectangle) Area() float64 { return r.W * r.H }
func (c Circle) Area() float64    { return 3.14159 * c.R * c.R }

shapes := []Shape{
	Rectangle{W: 3, H: 4},
	Circle{R: 2},
}
for _, s := range shapes {
	fmt.Printf("%.2f\n", s.Area()) // 12.00, 12.57
}
```

**Perbedaan besar dari C++:** tidak ada keyword `implements` atau `: public Shape`. Sebuah tipe **otomatis** memenuhi interface kalau ia punya semua method yang dibutuhkan — ini disebut **structural typing** (implicit interface satisfaction). Bandingkan dengan C++ yang butuh eksplisit `class Rectangle : public Shape { ... override ... };` dan biasanya `virtual`/pure virtual function.

Untuk soal easy-medium, interface **jarang benar-benar dibutuhkan** — kebanyakan solusi CP cukup dengan struct dan fungsi biasa. Interface lebih relevan kalau kamu membangun abstraksi yang dipakai ulang di banyak tempat (misalnya implementasi `heap.Interface` untuk priority queue custom, dibahas file 10-11).

## 8.10 Generics — untuk struktur data yang generik (Go 1.18+)

Sebelum Go 1.18, kalau mau bikin `Stack` yang bisa menampung tipe apapun, harus pakai `interface{}`/`any` dan type assertion di setiap operasi (verbose dan tidak type-safe). Generics menyelesaikan ini, mirip template C++ tapi dengan sintaks constraint yang lebih eksplisit.

### Generic function

```go
func GMax[T int | float64](a, b T) T {
	if a > b {
		return a
	}
	return b
}

GMax(3, 7)      // 7 (T = int)
GMax(3.5, 2.1)  // 3.5 (T = float64)
```

Padanan C++: `template <typename T> T gmax(T a, T b) { return a > b ? a : b; }` — konsepnya sama, tapi Go **mewajibkan** kamu mendeklarasikan constraint tipe apa saja yang valid (`int | float64`), sedangkan template C++ tidak strict soal itu (baru error saat instantiate dengan tipe yang tidak valid).

### Generic struct — Stack generik (pengganti `stack<T>` C++)

```go
type Stack[T any] struct {
	data []T
}

func (s *Stack[T]) Push(v T) { s.data = append(s.data, v) }
func (s *Stack[T]) Pop() T {
	n := len(s.data)
	v := s.data[n-1]
	s.data = s.data[:n-1]
	return v
}
func (s *Stack[T]) Empty() bool { return len(s.data) == 0 }
func (s *Stack[T]) Len() int    { return len(s.data) }
```

```go
st := &Stack[int]{}
st.Push(1)
st.Push(2)
st.Push(3)
for !st.Empty() {
	fmt.Println(st.Pop()) // 3 2 1
}

stStr := &Stack[string]{} // tipe T yang sama persis, diisi string
stStr.Push("a")
stStr.Push("b")
fmt.Println(stStr.Pop(), stStr.Pop()) // b a
```

Padanan C++: `stack<int> st; stack<string> stStr;` — sekali kamu tulis `Stack[T]` generik, bisa dipakai untuk tipe apapun tanpa duplikasi kode, sama seperti keuntungan template C++.

### Constraint custom dengan interface

Kalau butuh constraint yang lebih spesifik dari `any` tapi tidak cukup dengan union sederhana, definisikan interface sebagai constraint:

```go
type Number interface {
	int | int64 | float64
}

func Sum[T Number](nums []T) T {
	var total T
	for _, n := range nums {
		total += n
	}
	return total
}

Sum([]int{1, 2, 3})        // 6
Sum([]float64{1.5, 2.5})   // 4
```

**Untuk CP, generics paling berguna** kalau kamu bikin struktur data yang akan dipakai berulang dengan tipe berbeda (Stack, Queue, Pair generik, dsb). Untuk logika solve soal yang spesifik, biasanya cukup pakai tipe konkret (`int`, `string`) tanpa generics — jangan over-engineer soal simple jadi generic kalau tidak perlu.

## 8.11 Ringkasan mapping cepat C++ → Go

| C++ | Go |
|-----|-----|
| `struct Point { int x, y; };` | `type Point struct { X, Y int }` |
| `Point p = {1, 2};` | `p := Point{1, 2}` atau `Point{X: 1, Y: 2}` |
| `int* p = &x;` | `p := &x` |
| `*p = 10;` | `*p = 10` (identik) |
| `p->field` | `p.field` (Go otomatis dereference, selalu pakai titik) |
| Constructor `Point(int x, int y)` | fungsi `func NewPoint(x, y int) *Point` |
| `class Dog : public Animal` | struct embedding (composition, bukan true inheritance) |
| `void*` / `std::any` | `any` (alias `interface{}`) |
| `dynamic_cast<T*>(ptr)` | `v, ok := x.(T)` |
| Abstract class + `virtual` | `interface` (implicit satisfaction, tanpa keyword `implements`) |
| `template <typename T>` | `[T constraint]` di function/struct |
| `stack<T>`, `vector<T>`, dll | bikin sendiri dengan generic struct `Stack[T any]` |

Lanjut ke [09-fast-io.md](09-fast-io.md) — bagian yang **wajib** dikuasai supaya tidak TLE karena I/O.
