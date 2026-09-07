# 18. Database dan Persistence

File 17 mendesain `Repository` sebagai interface supaya implementasinya bisa diganti tanpa menyentuh Service/Handler. Sekarang saatnya menagih janji itu: mengganti `memoryRepository` dengan implementasi yang menyimpan data secara **persisten** di database sungguhan.

**Catatan soal verifikasi di file ini:** kode inti `database/sql` di bagian 18.2-18.6 dijalankan dan diverifikasi memakai **SQLite** (lewat driver pure-Go `modernc.org/sqlite`) sebagai pengganti server database eksternal — supaya semua contoh bisa langsung kamu jalankan tanpa install Postgres/Docker dulu. Semantik `database/sql` (interface, `Query`/`Exec`/`Scan`, transaksi, connection pool) **identik** dipakai untuk database manapun yang punya driver `database/sql`-compatible, termasuk Postgres. Bagian 18.7 (implementasi `pgx` khusus Postgres, dipakai di proyek nyata) **dicek lolos compile** dan disesuaikan dengan interface `Repository` dari file 17, walau tidak dieksekusi terhadap server Postgres sungguhan di lingkungan penulisan modul ini — kalau kamu punya Postgres lokal atau lewat Docker, kode itu siap dipakai langsung.

## 18.1 Kenapa perlu database, bukan cukup map di memori

Ingat 15.1: state di CP hilang begitu program exit, dan itu tidak masalah. Di backend, `memoryRepository` (file 17) punya masalah serius:
- **Data hilang setiap server restart** (deploy baru, crash, restart server) — untuk aplikasi nyata ini fatal.
- **Tidak bisa dipakai lebih dari satu instance server sekaligus** — kalau load makin besar dan kamu jalankan 2+ instance server untuk membagi beban, tiap instance punya `map` sendiri-sendiri yang tidak sinkron.
- **Tidak ada query kompleks** — mencari, memfilter, menggabungkan (join) data cuma bisa lewat loop manual di kode, yang untuk data besar jauh lebih lambat dibanding database yang punya index dan query planner.

Database menyelesaikan semua ini: data tersimpan di disk (bertahan lintas restart), diakses lewat network sehingga banyak instance server bisa berbagi data yang sama, dan punya bahasa query (SQL) yang dioptimalkan untuk operasi pada data besar.

## 18.2 `database/sql` — interface generik, bukan driver konkret

`database/sql` adalah package standar library Go, tapi **dia sendiri tidak tahu cara bicara ke database manapun**. Dia hanya interface generik (`sql.DB`, `sql.Rows`, dst) — kamu tetap butuh **driver** spesifik untuk tiap jenis database (Postgres, MySQL, SQLite, dll), yang didaftarkan lewat `import _ "nama/driver"` (side-effect import, ingat pola `import _` dari file-file sebelumnya untuk registrasi tanpa memakai nama package-nya langsung).

```go
import (
	"database/sql"

	_ "modernc.org/sqlite" // driver SQLite pure-Go, untuk demo tanpa CGO/binary eksternal
)

db, err := sql.Open("sqlite", "file:demo.db?mode=memory&cache=shared")
if err != nil {
	log.Fatal(err)
}
defer db.Close()

if err := db.Ping(); err != nil {
	log.Fatal(err)
}
```

Untuk Postgres di proyek nyata, driver yang dipakai adalah `pgx` (dibahas 18.7) — bisa dipasang dalam mode `database/sql`-compatible (`pgx/v5/stdlib`) atau mode native `pgx` yang lebih cepat (dipakai langsung, bukan lewat `database/sql`). Alasan `pgx` direkomendasikan dibanding `lib/pq` (driver Postgres populer versi lama): `lib/pq` sudah dalam status maintenance mode, dan pemeliharanya sendiri merekomendasikan pindah ke `pgx` ([diskusi migrasi CockroachDB](https://github.com/cockroachdb/docs/issues/7185); [catatan GitLab soal deprecation notice `lib/pq`](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/49135)). `pgx` juga diukur lebih cepat karena memakai format komunikasi biner ke Postgres, dibanding `lib/pq` yang berbasis teks ([ReliaSoftware, perbandingan performa pgx](https://reliasoftware.com/blog/pgx-golang)).

Penting dipahami: `sql.Open` **tidak langsung membuka koneksi** — dia hanya menyiapkan struct `*sql.DB` (yang sebenarnya adalah **connection pool**, dibahas 18.6). Koneksi sungguhan baru terjadi saat query pertama dijalankan (atau eksplisit lewat `db.Ping()`, seperti contoh di atas — dipakai supaya error konfigurasi ketahuan sedini mungkin, saat startup, bukan baru muncul di request pertama user).

## 18.3 `Exec`, `Query`, `QueryRow` — tiga cara menjalankan SQL

| Method | Dipakai untuk | Mengembalikan |
|---|---|---|
| `db.Exec(query, args...)` | `INSERT`/`UPDATE`/`DELETE`, atau `CREATE TABLE` — statement yang **tidak** mengembalikan baris data | `sql.Result` (`LastInsertId()`, `RowsAffected()`) |
| `db.QueryRow(query, args...)` | `SELECT` yang **pasti** menghasilkan tepat satu baris (atau nol) | `*sql.Row`, di-`Scan()` langsung |
| `db.Query(query, args...)` | `SELECT` yang bisa menghasilkan **banyak** baris | `*sql.Rows`, di-iterasi dengan `Next()` |

Contoh lengkap ketiganya, dengan tabel `tasks`:

```go
schema := `
CREATE TABLE tasks (
	id INTEGER PRIMARY KEY AUTOINCREMENT,
	title TEXT NOT NULL,
	done INTEGER NOT NULL DEFAULT 0,
	created_at DATETIME NOT NULL
);`
if _, err := db.Exec(schema); err != nil {
	log.Fatal(err)
}

res, err := db.Exec(
	"INSERT INTO tasks (title, done, created_at) VALUES (?, ?, ?)",
	"Belajar database/sql", false, time.Now(),
)
if err != nil {
	log.Fatal(err)
}
id, _ := res.LastInsertId()
```

**Perhatikan placeholder `?`** — parameter query **selalu** dilewatkan sebagai argumen terpisah ke `Exec`/`Query`/`QueryRow`, **tidak pernah** digabung manual ke string SQL lewat `fmt.Sprintf`. Ini bukan soal gaya — menggabung input user langsung ke string SQL adalah celah **SQL injection**, salah satu bug keamanan paling klasik dan paling berbahaya di backend. Driver akan meng-escape parameter dengan benar di belakang layar. (Catatan: SQLite dan MySQL pakai `?`, sedangkan Postgres pakai `$1`, `$2`, dst — beda per driver, lihat 18.7.)

### `QueryRow` — tepat satu baris

```go
var t Task
row := db.QueryRow("SELECT id, title, done, created_at FROM tasks WHERE id = ?", id)
if err := row.Scan(&t.ID, &t.Title, &t.Done, &t.CreatedAt); err != nil {
	log.Fatal(err)
}
```

`Scan` menerima **pointer** ke tiap field (`&t.ID`, dst) — pola yang sama seperti `fmt.Fscan(reader, &x)` di file 09 dan `json.Decode(&req)` di file 16: fungsi butuh menulis balik ke variabel kamu, jadi butuh alamatnya, bukan copy value-nya.

**Kasus khusus penting:** kalau baris yang dicari **tidak ada**, `Scan` mengembalikan error spesial `sql.ErrNoRows`, bukan `Task` kosong tanpa error:

```go
var t2 Task
row2 := db.QueryRow("SELECT id, title, done, created_at FROM tasks WHERE id = ?", 9999)
err = row2.Scan(&t2.ID, &t2.Title, &t2.Done, &t2.CreatedAt)
fmt.Println(err, err == sql.ErrNoRows)
```

Sudah diverifikasi, output aktual: `sql: no rows in result set true`. Ini pola yang **wajib** kamu tangani secara eksplisit — kalau lupa cek `err == sql.ErrNoRows` (atau `errors.Is(err, sql.ErrNoRows)`) secara khusus, kode kamu akan salah menganggap "baris tidak ketemu" sebagai "error database", padahal itu dua hal yang beda maknanya (mirip pola `ErrNotFound` yang sudah kamu bangun sendiri di file 17 — nanti di 18.5 keduanya disatukan).

### `Query` — banyak baris

```go
rows, err := db.Query("SELECT id, title, done, created_at FROM tasks ORDER BY id")
if err != nil {
	log.Fatal(err)
}
defer rows.Close()

var all []Task
for rows.Next() {
	var task Task
	if err := rows.Scan(&task.ID, &task.Title, &task.Done, &task.CreatedAt); err != nil {
		log.Fatal(err)
	}
	all = append(all, task)
}
if err := rows.Err(); err != nil {
	log.Fatal(err)
}
```

Tiga hal yang **wajib** diperhatikan di pola ini (sumber bug paling umum untuk pemula `database/sql`):
1. **`defer rows.Close()` wajib**, bahkan kalau kamu berniat membaca semua baris sampai habis. Lupa `Close()` membuat koneksi itu tidak bisa dipakai ulang oleh connection pool (dibahas 18.6) — kebocoran resource yang perlahan menghabiskan slot koneksi.
2. **`rows.Scan()` di dalam loop**, bukan sekali di luar — setiap `Next()` yang mengembalikan `true` berarti "ada satu baris baru siap dibaca", dan `Scan` membaca baris **itu**.
3. **`rows.Err()` dicek setelah loop selesai** — `for rows.Next()` berhenti baik karena baris sudah habis **maupun** karena ada error di tengah jalan (misalnya koneksi putus). `rows.Err()` adalah satu-satunya cara membedakan dua kasus itu.

Sudah diverifikasi jalan lengkap (`sql.Open` sampai `Query` iterasi), output aktual:
```
koneksi OK
tabel dibuat
insert id: 1
insert id: 2
QueryRow hasil: {ID:1 Title:Belajar database/sql Done:false CreatedAt:2026-09-07 13:06:22.1675751 +0700 +07}
scan id tidak ada, err: sql: no rows in result set | is ErrNoRows: true
total task: 2
  - [1] Belajar database/sql (done=false)
  - [2] Baca buku Go (done=true)
```

## 18.4 Transaksi — memastikan operasi bertahap tetap atomik

Bayangkan operasi transfer saldo antar akun: kurangi saldo pengirim, tambah saldo penerima. Kalau langkah kedua gagal setelah langkah pertama berhasil, data jadi **korup** (uang hilang begitu saja). Transaksi (`Tx`) memastikan sekumpulan operasi berjalan **semua-atau-tidak-sama-sekali** (atomik).

```go
var ErrInsufficientBalance = errors.New("saldo tidak cukup")

func transfer(ctx context.Context, db *sql.DB, fromID, toID int64, amount int) error {
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	var balance int
	err = tx.QueryRowContext(ctx, "SELECT balance FROM accounts WHERE id = ?", fromID).Scan(&balance)
	if err != nil {
		return fmt.Errorf("cek saldo: %w", err)
	}
	if balance < amount {
		return ErrInsufficientBalance
	}

	if _, err := tx.ExecContext(ctx, "UPDATE accounts SET balance = balance - ? WHERE id = ?", amount, fromID); err != nil {
		return fmt.Errorf("kurangi saldo pengirim: %w", err)
	}
	if _, err := tx.ExecContext(ctx, "UPDATE accounts SET balance = balance + ? WHERE id = ?", amount, toID); err != nil {
		return fmt.Errorf("tambah saldo penerima: %w", err)
	}

	return tx.Commit()
}
```

Poin desain yang krusial dipahami:
- **`defer tx.Rollback()` diletakkan tepat setelah `BeginTx` berhasil**, sebelum operasi apapun. Kalau fungsi berhenti di titik manapun sebelum `tx.Commit()` dipanggil (baik lewat `return err` biasa maupun panic), `Rollback` otomatis jalan lewat `defer`, membatalkan semua perubahan yang sudah dilakukan dalam transaksi ini. Ini pola yang sama seperti `defer mu.Unlock()` di file 16-17 — pasang cleanup **segera** setelah resource berhasil didapat.
- Kalau `tx.Commit()` **berhasil** dipanggil lebih dulu, `Rollback()` yang tetap terpanggil lewat `defer` sesudahnya menjadi no-op yang aman (mengembalikan error `sql: transaction has already been committed or rolled back`, yang **sengaja diabaikan** di sini karena memang tidak relevan lagi di titik itu).
- Semua operasi di dalam transaksi memanggil method pada **`tx`** (`tx.QueryRowContext`, `tx.ExecContext`), bukan `db` langsung. Kalau salah pakai `db.Exec` di dalam blok yang seharusnya transaksional, operasi itu akan jalan **di luar** transaksi (langsung permanen), meniadakan seluruh tujuan pakai transaksi.
- Dipakai varian `...Context` (`QueryRowContext`, `ExecContext`) yang menerima `ctx context.Context` sebagai argumen tambahan — inilah pemakaian nyata `context.Context` yang sudah disiapkan sejak file 17.5: kalau request HTTP dibatalkan (client putus koneksi) atau timeout, `ctx` yang diteruskan dari handler bisa menghentikan query yang sedang berjalan di database, bukan terus menunggu tanpa guna.

Sudah diverifikasi dengan skenario nyata (saldo awal Andi=1000, Budi=500):

```
--- transfer 300 dari Andi(1) ke Budi(2): harus SUKSES ---
transfer sukses
--- saldo setelah transfer sukses ---
  [1] Andi: 700
  [2] Budi: 800
--- transfer 10000 dari Andi(1) ke Budi(2): harus GAGAL (saldo tidak cukup) ---
error: saldo tidak cukup | errors.Is InsufficientBalance: true
--- saldo setelah transfer gagal (harus SAMA seperti sebelumnya, bukti rollback) ---
  [1] Andi: 700
  [2] Budi: 800
```

Baris terakhir membuktikan rollback bekerja: setelah percobaan transfer yang gagal (saldo tidak cukup), saldo **tidak berubah sama sekali** dari kondisi sebelumnya — tidak ada perubahan parsial yang "menyelinap" walau proses transfer sudah sempat membaca saldo sebelum gagal.

## 18.5 Migration — mengelola perubahan skema secara terkontrol

Sejauh ini schema (`CREATE TABLE ...`) ditulis langsung di kode Go untuk demo. Di proyek nyata, ini **tidak dilakukan** — schema database dikelola lewat **migration**: file-file SQL terurut yang mendeskripsikan perubahan skema tahap demi tahap, dijalankan oleh tool migration, bukan oleh aplikasi itu sendiri saat start.

Kenapa tidak cukup "jalankan `CREATE TABLE IF NOT EXISTS` tiap kali start"?
- Tidak menangani **perubahan** skema (menambah kolom, mengubah tipe, dst) pada tabel yang sudah berisi data production.
- Tidak ada riwayat/versi — sulit tahu skema versi berapa yang sedang berjalan di server mana.
- Tidak bisa di-**rollback** dengan aman kalau ternyata perubahan skema baru bermasalah.

Tool migration yang umum dipakai komunitas Go adalah [`golang-migrate/migrate`](https://github.com/golang-migrate/migrate) — bisa dipakai sebagai CLI standalone maupun diimpor sebagai library dari kode Go. Konvensi penamaan filenya:

```
migrations/
├── 000001_create_tasks_table.up.sql
├── 000001_create_tasks_table.down.sql
├── 000002_add_priority_column.up.sql
└── 000002_add_priority_column.down.sql
```

- File `.up.sql` — perubahan yang **diterapkan** (migrate ke versi lebih baru).
- File `.down.sql` — cara **membatalkan** perubahan itu (migrate ke versi lebih lama), disiapkan sebagai jalur darurat kalau versi baru bermasalah.

Contoh isi `000001_create_tasks_table.up.sql`:
```sql
CREATE TABLE tasks (
    id BIGSERIAL PRIMARY KEY,
    title TEXT NOT NULL,
    done BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

Dan `000001_create_tasks_table.down.sql`:
```sql
DROP TABLE tasks;
```

Menjalankannya lewat CLI ([dokumentasi resmi `cmd/migrate`](https://github.com/golang-migrate/migrate/blob/master/cmd/migrate/README.md)):
```powershell
migrate -database "postgres://user:pass@localhost:5432/taskapi?sslmode=disable" -path migrations up
```

Modul ini tidak membahas instalasi/konfigurasi tool migration secara mendalam (di luar cakupan "belajar Go"), tapi penting kamu tahu **konsepnya**: skema database punya riwayat versi terurut, diterapkan lewat tool khusus, terpisah dari siklus deploy aplikasi Go itu sendiri (walau di beberapa setup, migration dijalankan otomatis sebagai langkah sebelum aplikasi start).

## 18.6 Connection pool — `MaxOpenConns`, `MaxIdleConns`, `ConnMaxLifetime`

Disebut di 18.2: `*sql.DB` sebenarnya representasi **connection pool**, bukan satu koneksi tunggal. Setiap kali kamu memanggil `Query`/`Exec`, Go mengambil satu koneksi dari pool (atau membuat baru kalau perlu), memakainya, lalu mengembalikannya ke pool untuk dipakai ulang.

```go
db.SetMaxOpenConns(25)
db.SetMaxIdleConns(25)
db.SetConnMaxLifetime(5 * time.Minute)
```

| Setting | Makna | Kenapa penting |
|---|---|---|
| `SetMaxOpenConns(n)` | Batas maksimum koneksi **terbuka** ke database (aktif dipakai + idle) | Database punya batas maksimum koneksi simultan (Postgres default 100). Kalau banyak instance server Go semua tanpa batas, gabungan mereka bisa membanjiri database. |
| `SetMaxIdleConns(n)` | Batas koneksi yang **dibiarkan menyala** menganggur untuk dipakai ulang cepat | Terlalu kecil berarti sering buka-tutup koneksi (mahal); terlalu besar berarti resource idle terbuang. Umumnya disamakan dengan `MaxOpenConns`. |
| `SetConnMaxLifetime(d)` | Umur maksimum satu koneksi sebelum "dipensiunkan" dan dibuat baru | Mencegah koneksi yang sudah sangat tua (bisa jadi terganjal masalah network intermiten) terus dipakai selamanya; juga membantu kalau ada load balancer di depan database yang perlu rotasi koneksi berkala. |

Nilai yang tepat **tergantung** beban aplikasi dan kapasitas database — tidak ada angka ajaib universal, tapi memulai dengan `MaxOpenConns` di kisaran puluhan (bukan ribuan) untuk satu instance aplikasi adalah titik awal yang wajar, lalu disesuaikan berdasarkan observasi nyata (metrics, dibahas singkat di file 22).

## 18.7 Implementasi `Repository` dengan `pgx` (Postgres)

Sekarang menyatukan semuanya: implementasi `Repository` (interface dari file 17.2) berbasis Postgres memakai `pgx`. Perhatikan signature setiap method **identik** dengan `memoryRepository` — itulah inti dari mendesain lewat interface.

```go
package task

import (
	"context"
	"errors"
	"fmt"

	"github.com/jackc/pgx/v5"
	"github.com/jackc/pgx/v5/pgxpool"
)

type pgRepository struct {
	pool *pgxpool.Pool
}

func NewPostgresRepository(pool *pgxpool.Pool) Repository {
	return &pgRepository{pool: pool}
}

func (r *pgRepository) Create(ctx context.Context, t Task) (Task, error) {
	const q = `
		INSERT INTO tasks (title, done, created_at)
		VALUES ($1, $2, $3)
		RETURNING id`
	err := r.pool.QueryRow(ctx, q, t.Title, t.Done, t.CreatedAt).Scan(&t.ID)
	if err != nil {
		return Task{}, fmt.Errorf("insert task: %w", err)
	}
	return t, nil
}

func (r *pgRepository) List(ctx context.Context) ([]Task, error) {
	const q = `SELECT id, title, done, created_at FROM tasks ORDER BY id`
	rows, err := r.pool.Query(ctx, q)
	if err != nil {
		return nil, fmt.Errorf("list tasks: %w", err)
	}
	defer rows.Close()

	var result []Task
	for rows.Next() {
		var t Task
		if err := rows.Scan(&t.ID, &t.Title, &t.Done, &t.CreatedAt); err != nil {
			return nil, fmt.Errorf("scan task: %w", err)
		}
		result = append(result, t)
	}
	return result, rows.Err()
}

func (r *pgRepository) Get(ctx context.Context, id int64) (Task, error) {
	const q = `SELECT id, title, done, created_at FROM tasks WHERE id = $1`
	var t Task
	err := r.pool.QueryRow(ctx, q, id).Scan(&t.ID, &t.Title, &t.Done, &t.CreatedAt)
	if err != nil {
		if errors.Is(err, pgx.ErrNoRows) {
			return Task{}, ErrNotFound
		}
		return Task{}, fmt.Errorf("get task: %w", err)
	}
	return t, nil
}

func (r *pgRepository) Update(ctx context.Context, t Task) (Task, error) {
	const q = `UPDATE tasks SET title = $1, done = $2 WHERE id = $3`
	tag, err := r.pool.Exec(ctx, q, t.Title, t.Done, t.ID)
	if err != nil {
		return Task{}, fmt.Errorf("update task: %w", err)
	}
	if tag.RowsAffected() == 0 {
		return Task{}, ErrNotFound
	}
	return t, nil
}

func (r *pgRepository) Delete(ctx context.Context, id int64) error {
	const q = `DELETE FROM tasks WHERE id = $1`
	tag, err := r.pool.Exec(ctx, q, id)
	if err != nil {
		return fmt.Errorf("delete task: %w", err)
	}
	if tag.RowsAffected() == 0 {
		return ErrNotFound
	}
	return nil
}
```

Beberapa perbedaan dari `database/sql` polos yang perlu diperhatikan:
- Placeholder Postgres pakai `$1, $2, $3`, **bukan** `?` seperti SQLite/MySQL.
- `pgxpool.Pool` adalah connection pool **native** milik `pgx` (bukan `sql.DB`) — kalau dipakai dalam mode ini (bukan lewat `pgx/v5/stdlib`), settingan pool dikonfigurasi lewat `pgxpool.Config` saat membuat pool, bukan `SetMaxOpenConns` seperti 18.6 (konsepnya sama, API-nya beda).
- `pgx.ErrNoRows` (bukan `sql.ErrNoRows`) adalah versi `pgx` untuk kasus "baris tidak ditemukan" — inilah titik di mana error dari driver database **diterjemahkan** jadi `ErrNotFound` milik domain `task` kamu sendiri (dari file 17.1), supaya Service/Handler di layer atas tidak perlu tahu apapun soal `pgx` — mereka hanya kenal `task.ErrNotFound`.

Baris berikut (ditaruh di `task.go`, bukan dieksekusi, murni untuk compiler) adalah **jaminan di level compile-time** bahwa `pgRepository` benar-benar memenuhi interface `Repository`:

```go
var _ Repository = (*pgRepository)(nil)
```

Ini idiom umum Go: `_` (blank identifier, dari file 03) menampung nilai yang tidak akan dipakai, tapi **pengecekan tipe** oleh compiler tetap terjadi. Kalau suatu saat kamu mengubah signature salah satu method `Repository` tapi lupa mengubah `pgRepository` senada, baris ini akan gagal compile **seketika** — jauh lebih baik dibanding baru ketahuan saat runtime (atau lebih buruk, lolos ke production).

Sudah diverifikasi: kode `pgRepository` di atas **berhasil di-compile** (`go build`, `go vet` bersih) sebagai implementasi valid dari `Repository`, memakai `github.com/jackc/pgx/v5` versi 5.7.2.

### Wiring di `main.go` — mengganti implementasi tanpa mengubah layer lain

```go
pool, err := pgxpool.New(context.Background(), os.Getenv("DATABASE_URL"))
if err != nil {
	logger.Error("gagal konek database", "error", err)
	os.Exit(1)
}
defer pool.Close()

repo := task.NewPostgresRepository(pool) // <- SATU-SATUNYA baris yang berubah dari file 17.8
svc := task.NewService(repo, logger)
handler := task.NewHandler(svc, logger)
```

Bandingkan dengan `main.go` di file 17.8 yang memakai `task.NewMemoryRepository()`. **Hanya satu baris berubah** — persis seperti yang dijanjikan di 17.2 saat `Repository` didesain sebagai interface. `Service`, `Handler`, semua middleware, semua route — nol perubahan.

## 18.8 Masalah N+1 query

Ini salah satu bug performa paling umum di backend yang berinteraksi dengan database, dan **tidak muncul sama sekali** di CP (yang tidak punya konsep "query berulang untuk data terkait").

**Skenario:** menampilkan daftar task beserta nama pemiliknya (join sederhana antar tabel `tasks` dan `users`).

**Versi bermasalah** — satu query untuk ambil semua task, lalu **satu query tambahan per task** untuk ambil nama user-nya:

```go
func listTasksWithUserNPlusOne(db *sql.DB) (int, error) {
	rows, err := db.Query("SELECT id, title, user_id FROM tasks")
	if err != nil {
		return 0, err
	}
	defer rows.Close()

	queryCount := 1
	for rows.Next() {
		var t Task
		if err := rows.Scan(&t.ID, &t.Title, &t.UserID); err != nil {
			return queryCount, err
		}

		// BUG PERFORMA: query terpisah untuk SETIAP task demi ambil nama user
		var u User
		row := db.QueryRow("SELECT id, name FROM users WHERE id = ?", t.UserID)
		if err := row.Scan(&u.ID, &u.Name); err != nil {
			return queryCount, err
		}
		queryCount++
	}
	return queryCount, rows.Err()
}
```

Namanya "N+1" karena: **1** query untuk ambil daftar utama, ditambah **N** query tambahan (satu per baris hasil). Untuk 5 task, itu 6 query. Untuk 10.000 task (wajar untuk aplikasi yang sudah punya banyak data), itu **10.001 query** — masing-masing punya overhead round-trip network ke database, yang dalam agregat bisa membuat endpoint jadi sangat lambat, walau setiap query individualnya cepat.

**Versi benar** — satu query dengan `JOIN`:

```go
func listTasksWithUserJoin(db *sql.DB) (int, error) {
	rows, err := db.Query(`
		SELECT tasks.id, tasks.title, users.id, users.name
		FROM tasks
		JOIN users ON users.id = tasks.user_id
	`)
	if err != nil {
		return 0, err
	}
	defer rows.Close()

	for rows.Next() {
		var t Task
		var u User
		if err := rows.Scan(&t.ID, &t.Title, &u.ID, &u.Name); err != nil {
			return 1, err
		}
	}
	return 1, rows.Err()
}
```

Sudah diverifikasi dengan data 3 user dan 5 task:
```
versi N+1: 6 query untuk 5 task (1 query utama + 5 query tambahan)
versi JOIN: 1 query untuk 5 task
```

Jumlah query versi JOIN **tidak bertambah** seiring jumlah baris — inilah yang membuatnya scalable. Kalau kebutuhannya terlalu kompleks untuk satu `JOIN` (misalnya data terkait berbentuk array/nested), alternatif lain adalah **batch loading**: kumpulkan semua ID yang dibutuhkan dulu, lalu satu query `WHERE id IN (...)` untuk ambil semuanya sekaligus — tetap jauh lebih baik dibanding query satu-satu dalam loop.

## 18.9 Ringkasan

- `database/sql` adalah interface generik; butuh driver spesifik per database (`pgx` untuk Postgres — direkomendasikan dibanding `lib/pq` yang sudah maintenance mode).
- `Exec` untuk statement tanpa hasil baris, `QueryRow` untuk tepat satu baris (kasus khusus: `sql.ErrNoRows`/`pgx.ErrNoRows` kalau tidak ketemu), `Query` + `Next()`/`Scan()`/`Err()` untuk banyak baris — selalu `defer rows.Close()`.
- **Selalu** pakai placeholder parameter (`?` atau `$1`), **jangan pernah** menggabung input ke string SQL manual — mencegah SQL injection.
- Transaksi (`BeginTx`/`Commit`/`Rollback`) memastikan operasi bertahap atomik; pola `defer tx.Rollback()` segera setelah `BeginTx` adalah standar aman.
- Migration mengelola perubahan skema secara terkontrol dan bisa dibatalkan, terpisah dari siklus hidup aplikasi.
- Connection pool (`MaxOpenConns`, dst) mencegah aplikasi membanjiri database dengan koneksi tak terbatas.
- Repository berbasis database mengimplementasikan interface yang sama dengan Repository in-memory — mengganti storage cukup mengubah satu baris di `main.go`, hasil nyata dari desain layer file 17.
- Masalah N+1 query adalah bug performa yang harus dikenali sejak awal: pakai `JOIN` atau batch loading, bukan query dalam loop.

File berikutnya masuk ke materi inti yang membedakan backend dari CP secara fundamental: bagaimana melayani banyak hal **sekaligus**, bukan berurutan. Lanjut ke [[19-goroutine-dan-channel]].
