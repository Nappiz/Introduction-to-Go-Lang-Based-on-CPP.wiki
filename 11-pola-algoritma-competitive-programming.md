# 11. Pola Algoritma Competitive Programming di Go

File ini kumpulan template algoritma yang paling sering dipakai di soal easy-medium, ditulis dalam Go dan sudah diverifikasi jalan benar. Anggap ini "starter pack" yang bisa langsung kamu copy-paste dan modifikasi sesuai soal.

## 11.1 Helper dasar yang sering dibutuhkan

Go tidak punya `abs` untuk integer di `math` (`math.Abs` hanya untuk `float64`), jadi ini fungsi yang hampir selalu kamu butuhkan di awal:

```go
func absInt(x int) int {
	if x < 0 {
		return -x
	}
	return x
}

func gcd(a, b int) int {
	for b != 0 {
		a, b = b, a%b
	}
	return a
}

func lcm(a, b int) int {
	return a / gcd(a, b) * b
}
```

Untuk `min`/`max`, ingat sudah ada **builtin** sejak Go 1.21 (dibahas file 03) — tidak perlu tulis manual: `min(a, b)`, `max(a, b)`, bahkan variadic `max(a, b, c, d)`.

## 11.2 DSU / Union-Find

```go
type DSU struct {
	parent []int
	rank   []int
}

func NewDSU(n int) *DSU {
	d := &DSU{parent: make([]int, n), rank: make([]int, n)}
	for i := range d.parent {
		d.parent[i] = i
	}
	return d
}

func (d *DSU) Find(x int) int {
	if d.parent[x] != x {
		d.parent[x] = d.Find(d.parent[x]) // path compression
	}
	return d.parent[x]
}

func (d *DSU) Union(x, y int) bool {
	rx, ry := d.Find(x), d.Find(y)
	if rx == ry {
		return false // sudah dalam komponen yang sama
	}
	if d.rank[rx] < d.rank[ry] {
		rx, ry = ry, rx
	}
	d.parent[ry] = rx
	if d.rank[rx] == d.rank[ry] {
		d.rank[rx]++
	}
	return true
}
```

Pemakaian:
```go
d := NewDSU(6)
d.Union(0, 1)
d.Union(1, 2)
fmt.Println(d.Find(0) == d.Find(2)) // true, 0 dan 2 terhubung
```

Ini pengganti `union-find` yang biasa kamu tulis manual di C++ juga (tidak ada versi bawaan STL) — logikanya identik, cuma sintaks yang beda.

## 11.3 BFS (Breadth-First Search)

```go
func bfs(adj map[int][]int, start int) map[int]int {
	visited := map[int]bool{start: true}
	dist := map[int]int{start: 0}
	queue := []int{start}
	for len(queue) > 0 {
		cur := queue[0]
		queue = queue[1:] // dequeue dari depan
		for _, next := range adj[cur] {
			if !visited[next] {
				visited[next] = true
				dist[next] = dist[cur] + 1
				queue = append(queue, next) // enqueue ke belakang
			}
		}
	}
	return dist
}
```

**Catatan performa:** `queue = queue[1:]` untuk dequeue itu O(1) (cuma menggeser slice header, bukan copy data — ingat konsep slicing dari file 05), jadi aman dipakai untuk BFS meskipun terlihat seperti "membuang elemen depan". Kalau node berupa integer 0..n-1 (bukan sembarang key), lebih efisien pakai `dist := make([]int, n)` dan `visited := make([]bool, n)` (slice) dibanding `map`.

Padanan C++: `queue<int>` dari `<queue>`, logikanya sama persis, cuma representasi queue-nya beda (Go pakai slice sebagai queue, tidak ada tipe `queue` bawaan).

## 11.4 DFS — rekursif dan iteratif

### Rekursif (paling umum, aman untuk graph ukuran wajar — lihat file 04.8 soal batas rekursi)

```go
func dfs(adj [][]int, u int, visited []bool, order *[]int) {
	visited[u] = true
	*order = append(*order, u)
	for _, v := range adj[u] {
		if !visited[v] {
			dfs(adj, v, visited, order)
		}
	}
}
```

Atau dengan closure lokal (pola yang sering dipakai langsung di `main()`/`solve()`, lihat file 04.8):

```go
visited := make([]bool, n)
var order []int
var dfsRec func(u int)
dfsRec = func(u int) {
	visited[u] = true
	order = append(order, u)
	for _, v := range adj[u] {
		if !visited[v] {
			dfsRec(v)
		}
	}
}
dfsRec(startNode)
```

### Iteratif dengan explicit stack (kalau khawatir rekursi terlalu dalam)

```go
func dfsIterative(adj [][]int, start int, n int) []int {
	visited := make([]bool, n)
	var order []int
	stack := []int{start}
	for len(stack) > 0 {
		u := stack[len(stack)-1]
		stack = stack[:len(stack)-1] // pop dari belakang
		if visited[u] {
			continue
		}
		visited[u] = true
		order = append(order, u)
		for _, v := range adj[u] {
			if !visited[v] {
				stack = append(stack, v)
			}
		}
	}
	return order
}
```

Sudah diverifikasi bekerja benar untuk graph sederhana. Perhatikan pola cek `if visited[u] { continue }` **setelah** pop, bukan sebelum push — ini untuk menghindari kasus node yang sama masuk stack lebih dari sekali sebelum diproses.

## 11.5 Binary Search — lower_bound dan upper_bound manual

Go tidak punya `lower_bound`/`upper_bound` bawaan seperti `<algorithm>` C++ (yang ada `sort.Search`, tapi butuh predikat custom setiap kali). Berikut versi yang siap pakai langsung:

```go
// index pertama di mana arr[i] >= target (setara std::lower_bound)
func lowerBound(arr []int, target int) int {
	lo, hi := 0, len(arr)
	for lo < hi {
		mid := lo + (hi-lo)/2
		if arr[mid] < target {
			lo = mid + 1
		} else {
			hi = mid
		}
	}
	return lo
}

// index pertama di mana arr[i] > target (setara std::upper_bound)
func upperBound(arr []int, target int) int {
	lo, hi := 0, len(arr)
	for lo < hi {
		mid := lo + (hi-lo)/2
		if arr[mid] <= target {
			lo = mid + 1
		} else {
			hi = mid
		}
	}
	return lo
}
```

Sudah diverifikasi dengan `arr := []int{1, 3, 3, 5, 7, 9, 9, 9, 11}`: `lowerBound(arr, 9)` = 5, `upperBound(arr, 9)` = 8 (rentang index elemen bernilai 9 adalah [5,8)); `lowerBound(arr, 4)` = `upperBound(arr, 4)` = 3 (4 tidak ada di array, kedua fungsi konvergen ke posisi sisip yang sama).

**Alternatif:** kalau tidak mau tulis manual, bisa pakai `sort.Search` (file 10.1) atau `slices.BinarySearch` (file 10.2) untuk kasus yang lebih sederhana.

### Binary search on answer — pola khas soal medium

Banyak soal medium sebenarnya minta kamu **binary search pada jawaban**, bukan pada array. Pola umumnya: kamu punya fungsi `cek(x)` yang monoton (`false,false,...,true,true` atau sebaliknya), dan kamu cari batas transisinya.

```go
// contoh: cari x integer minimum sedemikian hingga x*x >= 50
lo, hi := 0, 100 // pastikan hi cukup besar untuk mencakup jawaban
for lo < hi {
	mid := lo + (hi-lo)/2
	if mid*mid >= 50 {
		hi = mid // mid memenuhi syarat, coba cari yang lebih kecil
	} else {
		lo = mid + 1 // mid belum memenuhi, naikkan batas bawah
	}
}
fmt.Println(lo) // 8 (7*7=49<50, 8*8=64>=50)
```

Template ini **generik** — ganti kondisi `mid*mid >= 50` dengan kondisi apapun yang monoton sesuai soal (misalnya "apakah dengan kapasitas X, semua barang bisa diangkut dalam K trip?").

## 11.6 Two Pointer

```go
// contoh: cari pasangan (i, j) di array TERURUT yang sum-nya == target
func twoSum(arr []int, target int) (int, int, bool) {
	lo, hi := 0, len(arr)-1
	for lo < hi {
		sum := arr[lo] + arr[hi]
		if sum == target {
			return lo, hi, true
		} else if sum < target {
			lo++
		} else {
			hi--
		}
	}
	return -1, -1, false
}
```

Sudah diverifikasi: `arr := []int{1,2,3,4,6,8,9}`, `target=10` → ketemu pasangan `(1, 9)`. Kompleksitas O(n), pengganti pendekatan O(n²) naive.

## 11.7 Sliding Window

```go
// contoh: cari sum maksimum dari subarray dengan panjang tepat k
func maxSumWindow(arr []int, k int) int {
	windowSum := 0
	for i := 0; i < k; i++ {
		windowSum += arr[i]
	}
	maxSum := windowSum
	for i := k; i < len(arr); i++ {
		windowSum += arr[i] - arr[i-k] // tambah elemen baru, buang elemen paling kiri window
		maxSum = max(maxSum, windowSum)
	}
	return maxSum
}
```

Sudah diverifikasi: `arr := []int{2,1,5,1,3,2}`, `k=3` → hasil `9` (dari subarray `[5,1,3]`).

## 11.8 Prefix Sum

```go
func buildPrefixSum(arr []int) []int {
	prefix := make([]int, len(arr)+1)
	for i, v := range arr {
		prefix[i+1] = prefix[i] + v
	}
	return prefix
}

// sum arr[l..r] inclusive, 0-indexed
func rangeSum(prefix []int, l, r int) int {
	return prefix[r+1] - prefix[l]
}
```

Sudah diverifikasi: `arr := []int{1,2,3,4,5}`, `rangeSum(prefix, 1, 3)` = 9 (yaitu 2+3+4). Pola `prefix[i+1] = prefix[i] + arr[i]` (ukuran prefix = len(arr)+1, dengan `prefix[0]=0`) ini menghindari perlu pengecekan khusus untuk `l=0`.

## 11.9 Dynamic Programming

### DP 1D bottom-up (contoh: Fibonacci)

```go
func fibDP(n int) int64 {
	if n <= 1 {
		return int64(n)
	}
	dp := make([]int64, n+1)
	dp[0], dp[1] = 0, 1
	for i := 2; i <= n; i++ {
		dp[i] = dp[i-1] + dp[i-2]
	}
	return dp[n]
}
```

### DP 2D bottom-up (contoh: 0/1 Knapsack)

```go
func knapsack(weights, values []int, capacity int) int {
	n := len(weights)
	dp := make([][]int, n+1)
	for i := range dp {
		dp[i] = make([]int, capacity+1) // INGAT: make() per baris (file 05.6)!
	}
	for i := 1; i <= n; i++ {
		for w := 0; w <= capacity; w++ {
			dp[i][w] = dp[i-1][w] // pilihan: tidak ambil item i
			if weights[i-1] <= w {
				dp[i][w] = max(dp[i][w], dp[i-1][w-weights[i-1]]+values[i-1]) // pilihan: ambil item i
			}
		}
	}
	return dp[n][capacity]
}
```

Sudah diverifikasi: `weights=[1,3,4,5]`, `values=[1,4,5,7]`, `capacity=7` → hasil `9`.

### DP rekursif top-down dengan memoization (dibahas juga di file 04.8)

```go
func solveMemo(n int, memo map[int]int64) int64 {
	if n <= 1 {
		return int64(n)
	}
	if v, ok := memo[n]; ok {
		return v
	}
	res := solveMemo(n-1, memo) + solveMemo(n-2, memo)
	memo[n] = res
	return res
}
```

**Rule of thumb:** kalau state DP bisa direpresentasikan sebagai index array biasa (misal `dp[i]` atau `dp[i][j]`), pakai slice (lebih cepat). Kalau state lebih kompleks (misal butuh struct atau kombinasi yang jarang, sehingga slice akan boros memori kalau dialokasikan penuh), map + memoization lebih praktis walau sedikit lebih lambat.

## 11.10 Modular Arithmetic — modpow dan modular inverse

```go
const MOD = 1000000007

func modpow(base, exp, mod int64) int64 {
	result := int64(1)
	base %= mod
	for exp > 0 {
		if exp&1 == 1 {
			result = result * base % mod
		}
		exp >>= 1
		base = base * base % mod
	}
	return result
}

// modular inverse via Fermat's Little Theorem (HANYA valid kalau mod adalah prima)
func modInverse(a, mod int64) int64 {
	return modpow(a, mod-2, mod)
}
```

Sudah diverifikasi: `modpow(2, 10, 1e9+7)` = 1024, dan `(5 * modInverse(5, 1e9+7)) % (1e9+7)` = 1 (memverifikasi inverse benar).

## 11.11 Kombinatorik — nCr dengan precompute factorial

Untuk soal yang butuh banyak query $\binom{n}{r} \bmod p$, precompute factorial dan inverse factorial sekali di awal supaya setiap query jadi O(1):

```go
const MOD = 1000000007
const MAXN = 200005

var fact, invFact [MAXN]int64

func precomputeFactorials() {
	fact[0] = 1
	for i := 1; i < MAXN; i++ {
		fact[i] = fact[i-1] * int64(i) % MOD
	}
	invFact[MAXN-1] = modInverse(fact[MAXN-1], MOD)
	for i := MAXN - 2; i >= 0; i-- {
		invFact[i] = invFact[i+1] * int64(i+1) % MOD
	}
}

func nCr(n, r int) int64 {
	if r < 0 || r > n {
		return 0
	}
	return fact[n] * invFact[r] % MOD * invFact[n-r] % MOD
}
```

Sudah diverifikasi: `nCr(10, 3)` = 120, `nCr(5, 0)` = `nCr(5, 5)` = 1 (edge case terverifikasi benar).

## 11.12 Dijkstra dengan `container/heap`

Menggabungkan graph adjacency list dengan priority queue (file 10.6):

```go
type Edge struct{ To, Weight int }
type PQItem struct{ Dist, Node int }
type PQ []PQItem

func (h PQ) Len() int            { return len(h) }
func (h PQ) Less(i, j int) bool  { return h[i].Dist < h[j].Dist }
func (h PQ) Swap(i, j int)       { h[i], h[j] = h[j], h[i] }
func (h *PQ) Push(x interface{}) { *h = append(*h, x.(PQItem)) }
func (h *PQ) Pop() interface{} {
	old := *h
	n := len(old)
	item := old[n-1]
	*h = old[:n-1]
	return item
}

func dijkstra(n int, adj [][]Edge, src int) []int {
	dist := make([]int, n)
	for i := range dist {
		dist[i] = math.MaxInt64
	}
	dist[src] = 0
	pq := &PQ{{0, src}}
	heap.Init(pq)
	for pq.Len() > 0 {
		cur := heap.Pop(pq).(PQItem)
		if cur.Dist > dist[cur.Node] {
			continue // entry basi (sudah ada jalur lebih pendek), skip
		}
		for _, e := range adj[cur.Node] {
			nd := cur.Dist + e.Weight
			if nd < dist[e.To] {
				dist[e.To] = nd
				heap.Push(pq, PQItem{nd, e.To})
			}
		}
	}
	return dist
}
```

Sudah diverifikasi dengan graph 5 node — hasil `dist` dari node 0: `[0 3 1 4 7]`, sesuai perhitungan manual (jalur ke node 1 lewat node 2 lebih pendek: `0->2->1` dengan cost 1+2=3, dibanding langsung `0->1` dengan cost 4).

Pola `if cur.Dist > dist[cur.Node] { continue }` ini **penting** — karena Go tidak punya `decrease-key` di heap standar, kita cukup push entry baru setiap kali ketemu jarak lebih pendek, dan skip entry yang sudah "basi" (lebih besar dari jarak terbaik yang sudah ditemukan) saat di-pop.

## 11.13 Ringkasan — kapan pakai pola apa

| Tanda-tanda di soal | Pola yang dipakai |
|---------------------|---------------------|
| "kelompok/komponen terhubung", "apakah A dan B terhubung" | DSU |
| "jarak terpendek tanpa bobot", "level BFS" | BFS |
| "jelajahi semua", "urutan kunjungan", "connected component" | DFS |
| Array terurut + "cari elemen tertentu/posisi sisip" | Binary search (lower/upper bound) |
| "cari nilai X minimum/maksimum yang memenuhi kondisi" | Binary search on answer |
| Array + "pasangan dengan sum tertentu" (sudah/bisa disortir) | Two pointer |
| "subarray dengan panjang K", "window bergerak" | Sliding window |
| "sum dari range [l,r]" dipanggil berulang kali | Prefix sum |
| "jumlah cara", "maksimum/minimum dengan pilihan bertahap" | DP |
| "jarak terpendek dengan bobot" | Dijkstra |
| Angka hasil sangat besar, disebut "mod $10^9+7$" | modpow + (kalau ada kombinasi) nCr |

Lanjut ke [12-perangkap-cpp-ke-go-cheatsheet.md](12-perangkap-cpp-ke-go-cheatsheet.md) untuk checklist jebakan yang wajib diperiksa sebelum contest.
