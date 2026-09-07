# 25. Proyek Capstone: Task Manager API Lengkap

Ini titik kumpul semua materi file 15-24. Bukan contoh terpisah lagi — ini **satu proyek utuh**, dibangun dari nol, dijalankan sungguhan, dan diuji end-to-end lewat request HTTP asli. Semua kode di file ini **sudah di-build, dijalankan, dan setiap skenario di bawah sudah dicoba langsung** terhadap server yang benar-benar hidup — termasuk dua bug nyata yang ditemukan dan diperbaiki selama proses itu (diceritakan di 25.7, karena itu bagian penting dari belajar backend sungguhan: kode jarang benar 100% di percobaan pertama, dan proses menemukan-lalu-memperbaikinya adalah skill inti).

## 25.1 Fitur yang dibangun

- **Registrasi & login** (file 23): password di-hash dengan `bcrypt`, sesi diwakili token JWT.
- **CRUD task** (file 16-18): dengan penyimpanan SQL sungguhan (`database/sql`).
- **Kepemilikan data** (file 23.5): setiap task terikat ke user yang membuatnya; user lain yang mencoba akses mendapat `403 Forbidden`.
- **URL health checker konkuren** (file 19-21): endpoint yang mengecek status semua link yang terlampir di task milik user, dijalankan paralel dengan batas konkurensi.
- **Middleware**: request ID, logging terstruktur, panic recovery (file 17), autentikasi (file 23).
- **Graceful shutdown** (file 21.5): server menyelesaikan request yang sedang berjalan sebelum benar-benar berhenti.
- **Konfigurasi tervalidasi** (file 22.4): dibaca dari environment variable dengan default yang wajar.

## 25.2 Struktur folder lengkap

```
taskapi/
├── go.mod
├── cmd/
│   └── api/
│       └── main.go
└── internal/
    ├── config/
    │   └── config.go
    ├── db/
    │   └── db.go
    ├── middleware/
    │   └── middleware.go
    ├── auth/
    │   └── auth.go
    ├── user/
    │   ├── user.go
    │   └── handler.go
    ├── task/
    │   ├── task.go
    │   ├── repository.go
    │   ├── service.go
    │   └── handler.go
    └── healthcheck/
        └── healthcheck.go
```

Setiap folder di `internal/` adalah satu **package** dengan tanggung jawab jelas — pola yang sudah dibangun bertahap sejak file 17. Tidak ada package baru yang konsepnya belum dibahas di file-file sebelumnya; ini murni **perakitan**.

## 25.3 Konfigurasi dan koneksi database

```go
// internal/config/config.go
package config

import (
	"fmt"
	"os"
	"strconv"
	"time"
)

type Config struct {
	Port            int
	DatabaseDSN     string
	JWTSecret       string
	ShutdownTimeout time.Duration
	Debug           bool
}

func Load() (Config, error) {
	cfg := Config{
		Port:            8080,
		DatabaseDSN:     "file:taskapi.db?mode=memory&cache=shared",
		ShutdownTimeout: 5 * time.Second,
		Debug:           false,
	}

	if v := os.Getenv("PORT"); v != "" {
		port, err := strconv.Atoi(v)
		if err != nil {
			return Config{}, fmt.Errorf("config: PORT tidak valid: %w", err)
		}
		cfg.Port = port
	}

	if v := os.Getenv("DATABASE_DSN"); v != "" {
		cfg.DatabaseDSN = v
	}

	cfg.JWTSecret = os.Getenv("JWT_SECRET")
	if cfg.JWTSecret == "" {
		cfg.JWTSecret = "dev-secret-jangan-dipakai-di-produksi"
	}

	if v := os.Getenv("DEBUG"); v != "" {
		debug, err := strconv.ParseBool(v)
		if err != nil {
			return Config{}, fmt.Errorf("config: DEBUG tidak valid: %w", err)
		}
		cfg.Debug = debug
	}

	if err := cfg.validate(); err != nil {
		return Config{}, err
	}
	return cfg, nil
}

func (c Config) validate() error {
	if c.Port < 1 || c.Port > 65535 {
		return fmt.Errorf("config: PORT harus 1-65535, dapat %d", c.Port)
	}
	if c.DatabaseDSN == "" {
		return fmt.Errorf("config: DATABASE_DSN wajib diisi")
	}
	return nil
}
```

Default `DatabaseDSN` memakai SQLite in-memory (`modernc.org/sqlite`, driver pure-Go tanpa CGO) — **khusus supaya proyek capstone ini bisa langsung di-`go run` tanpa perlu setup Postgres/Docker dulu**. Untuk proyek produksi sungguhan, `DATABASE_DSN` akan diarahkan ke Postgres lewat `pgx` (file 18.7); ganti implementasi `db.Open` dan `task.NewSQLRepository` tanpa mengubah layer di atasnya, konsisten dengan prinsip Repository-sebagai-interface dari file 17.2.

```go
// internal/db/db.go
package db

import (
	"database/sql"
	"fmt"

	_ "modernc.org/sqlite"
)

func Open(dsn string) (*sql.DB, error) {
	db, err := sql.Open("sqlite", dsn)
	if err != nil {
		return nil, fmt.Errorf("db: open: %w", err)
	}
	if err := db.Ping(); err != nil {
		return nil, fmt.Errorf("db: ping: %w", err)
	}

	db.SetMaxOpenConns(25)
	db.SetMaxIdleConns(25)

	if err := migrate(db); err != nil {
		return nil, fmt.Errorf("db: migrate: %w", err)
	}
	return db, nil
}

func migrate(db *sql.DB) error {
	schema := `
	CREATE TABLE IF NOT EXISTS users (
		id INTEGER PRIMARY KEY AUTOINCREMENT,
		email TEXT NOT NULL UNIQUE,
		password_hash TEXT NOT NULL,
		role TEXT NOT NULL DEFAULT 'member'
	);

	CREATE TABLE IF NOT EXISTS tasks (
		id INTEGER PRIMARY KEY AUTOINCREMENT,
		owner_id INTEGER NOT NULL,
		title TEXT NOT NULL,
		done INTEGER NOT NULL DEFAULT 0,
		link TEXT,
		created_at DATETIME NOT NULL
	);
	`
	_, err := db.Exec(schema)
	return err
}
```

`migrate()` di sini memakai `CREATE TABLE IF NOT EXISTS` langsung dari kode Go — untuk proyek nyata, ini **seharusnya** lewat tool migration terpisah (`golang-migrate`, file 18.5), disederhanakan di sini semata supaya capstone bisa langsung dijalankan tanpa dependency eksternal tambahan.

## 25.4 Autentikasi: `TokenIssuer` dan middleware

```go
// internal/auth/auth.go
package auth

import (
	"context"
	"net/http"
	"strings"
	"time"

	"github.com/golang-jwt/jwt/v5"
)

type Claims struct {
	UserID int64  `json:"user_id"`
	Role   string `json:"role"`
	jwt.RegisteredClaims
}

type TokenIssuer struct {
	secret []byte
	ttl    time.Duration
}

func NewTokenIssuer(secret string, ttl time.Duration) *TokenIssuer {
	return &TokenIssuer{secret: []byte(secret), ttl: ttl}
}

func (i *TokenIssuer) Generate(userID int64, role string) (string, error) {
	claims := Claims{
		UserID: userID,
		Role:   role,
		RegisteredClaims: jwt.RegisteredClaims{
			ExpiresAt: jwt.NewNumericDate(time.Now().Add(i.ttl)),
			IssuedAt:  jwt.NewNumericDate(time.Now()),
		},
	}
	token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
	return token.SignedString(i.secret)
}

func (i *TokenIssuer) Parse(tokenStr string) (*Claims, error) {
	claims := &Claims{}
	token, err := jwt.ParseWithClaims(tokenStr, claims, func(t *jwt.Token) (interface{}, error) {
		return i.secret, nil
	})
	if err != nil {
		return nil, err
	}
	if !token.Valid {
		return nil, jwt.ErrTokenSignatureInvalid
	}
	return claims, nil
}

type ctxKey int

const claimsKey ctxKey = iota

func Middleware(issuer *TokenIssuer) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			authHeader := r.Header.Get("Authorization")
			parts := strings.SplitN(authHeader, " ", 2)
			if len(parts) != 2 || parts[0] != "Bearer" {
				w.WriteHeader(http.StatusUnauthorized)
				w.Write([]byte(`{"error":"header Authorization: Bearer <token> wajib ada"}`))
				return
			}

			claims, err := issuer.Parse(parts[1])
			if err != nil {
				w.WriteHeader(http.StatusUnauthorized)
				w.Write([]byte(`{"error":"token tidak valid atau kedaluwarsa"}`))
				return
			}

			ctx := context.WithValue(r.Context(), claimsKey, claims)
			next.ServeHTTP(w, r.WithContext(ctx))
		})
	}
}

func ClaimsFromContext(ctx context.Context) (*Claims, bool) {
	claims, ok := ctx.Value(claimsKey).(*Claims)
	return claims, ok
}
```

`TokenIssuer` membungkus secret + TTL jadi satu struct (bukan variabel global seperti contoh file 23 yang lebih sederhana) — pola ini lebih baik untuk proyek nyata karena `TokenIssuer` bisa di-*inject* ke `Handler` mana pun yang butuh (konsisten dengan dependency injection manual, file 17.8), dan gampang diganti versi mock saat testing (file 24.5).

## 25.5 Domain `user`: registrasi dan login

```go
// internal/user/user.go
package user

import (
	"context"
	"database/sql"
	"errors"
	"fmt"

	"golang.org/x/crypto/bcrypt"
)

type User struct {
	ID           int64
	Email        string
	PasswordHash string
	Role         string
}

var (
	ErrEmailTaken        = errors.New("user: email sudah dipakai")
	ErrInvalidCredential = errors.New("user: email atau password salah")
)

type Repository struct {
	db *sql.DB
}

func NewRepository(db *sql.DB) *Repository {
	return &Repository{db: db}
}

func (r *Repository) Create(ctx context.Context, email, passwordHash, role string) (User, error) {
	res, err := r.db.ExecContext(ctx,
		"INSERT INTO users (email, password_hash, role) VALUES (?, ?, ?)",
		email, passwordHash, role,
	)
	if err != nil {
		return User{}, fmt.Errorf("user repository: create: %w", err)
	}
	id, _ := res.LastInsertId()
	return User{ID: id, Email: email, PasswordHash: passwordHash, Role: role}, nil
}

func (r *Repository) GetByEmail(ctx context.Context, email string) (User, error) {
	var u User
	row := r.db.QueryRowContext(ctx,
		"SELECT id, email, password_hash, role FROM users WHERE email = ?", email)
	err := row.Scan(&u.ID, &u.Email, &u.PasswordHash, &u.Role)
	if errors.Is(err, sql.ErrNoRows) {
		return User{}, ErrInvalidCredential
	}
	if err != nil {
		return User{}, fmt.Errorf("user repository: get by email: %w", err)
	}
	return u, nil
}

type Service struct {
	repo *Repository
}

func NewService(repo *Repository) *Service {
	return &Service{repo: repo}
}

func (s *Service) Register(ctx context.Context, email, password string) (User, error) {
	// Cek dulu apakah email sudah dipakai (detail proses menemukan kebutuhan
	// ini ada di 25.7 -- awalnya baris ini tidak ada, dan bug-nya baru
	// terlihat lewat pengujian nyata, bukan lewat membaca kode).
	if _, err := s.repo.GetByEmail(ctx, email); err == nil {
		return User{}, ErrEmailTaken
	}

	hash, err := bcrypt.GenerateFromPassword([]byte(password), bcrypt.DefaultCost)
	if err != nil {
		return User{}, fmt.Errorf("user service: hash password: %w", err)
	}

	u, err := s.repo.Create(ctx, email, string(hash), "member")
	if err != nil {
		return User{}, err
	}
	return u, nil
}

func (s *Service) Authenticate(ctx context.Context, email, password string) (User, error) {
	u, err := s.repo.GetByEmail(ctx, email)
	if err != nil {
		return User{}, err
	}

	if err := bcrypt.CompareHashAndPassword([]byte(u.PasswordHash), []byte(password)); err != nil {
		return User{}, ErrInvalidCredential
	}
	return u, nil
}
```

Handler-nya (`internal/user/handler.go`) mengikuti pola persis file 23.4: decode JSON, panggil Service, petakan error ke status HTTP (`ErrEmailTaken` → `409 Conflict`, kredensial salah → `401`), lalu keluarkan token lewat `TokenIssuer.Generate` setelah register **maupun** login berhasil (supaya user langsung bisa memakai API tanpa login terpisah setelah mendaftar).

## 25.6 Domain `task`: CRUD dengan kepemilikan, plus link checker

`task.go` (tipe data + error), `repository.go` (implementasi SQL dari interface `Repository`, mengikuti pola file 18.7 tapi dengan placeholder `?` gaya SQLite) sudah mengikuti pola yang sama seperti file-file sebelumnya. Bagian yang menyatukan konsep otorisasi (file 23.5) ke dalam Service:

```go
// internal/task/service.go (bagian kunci)
func (s *Service) GetOwnedTask(ctx context.Context, id, ownerID int64) (Task, error) {
	t, err := s.repo.Get(ctx, id)
	if err != nil {
		return Task{}, fmt.Errorf("service: get task %d: %w", id, err)
	}
	if t.OwnerID != ownerID {
		return Task{}, ErrForbidden
	}
	return t, nil
}
```

**Ini titik desain paling penting di seluruh proyek ini**: pengecekan kepemilikan dilakukan di **Service**, satu tempat, dipakai ulang oleh `UpdateTask` dan `DeleteTask` (lewat pemanggilan `GetOwnedTask` di awal masing-masing). Kalau pengecekan ini ditaruh di Handler (atau lebih buruk, diulang manual di setiap Handler), risiko lupa menambahkannya di salah satu endpoint baru di masa depan jauh lebih besar.

Fitur link checker menyatukan Service dengan package `healthcheck` (implementasi identik dengan file 21.2):

```go
func (s *Service) CheckLinks(ctx context.Context, ownerID int64, maxConcurrent int) ([]healthcheck.LinkStatus, error) {
	tasks, err := s.ListTasks(ctx, ownerID)
	if err != nil {
		return nil, err
	}

	var urls []string
	for _, t := range tasks {
		if t.Link != "" {
			urls = append(urls, t.Link)
		}
	}
	if len(urls) == 0 {
		return nil, nil
	}

	checkCtx, cancel := context.WithTimeout(ctx, 10*time.Second)
	defer cancel()

	return healthcheck.CheckAll(checkCtx, urls, maxConcurrent), nil
}
```

Handler task (`internal/task/handler.go`) menyatukan semuanya: setiap method mengambil `ownerID` dari `auth.ClaimsFromContext(r.Context())` (disisipkan oleh `auth.Middleware`, file 25.4), lalu meneruskannya ke Service. **Setiap** route task didaftarkan lewat `authMiddleware(...)` di method `Register` — tidak ada satupun endpoint task yang bisa diakses tanpa token valid.

## 25.7 Proses debugging nyata: dua bug yang ditemukan saat verifikasi

Bagian ini sengaja ditulis apa adanya, karena ini **bagian paling jujur** dari belajar backend: kode yang terlihat benar saat ditulis, seringkali punya bug yang hanya kelihatan lewat pengujian sungguhan.

### Bug 1: `ErrEmailTaken` tidak pernah ter-trigger

Implementasi awal `Register` langsung `INSERT` tanpa mengecek dulu:
```go
// versi AWAL, bermasalah
func (s *Service) Register(ctx context.Context, email, password string) (User, error) {
	hash, _ := bcrypt.GenerateFromPassword([]byte(password), bcrypt.DefaultCost)
	return s.repo.Create(ctx, email, string(hash), "member") // langsung INSERT
}
```

Kolom `email` di skema tabel punya constraint `UNIQUE`, jadi asumsinya: kalau email duplikat, `INSERT` akan gagal, error itu bisa dicek dan dipetakan ke `ErrEmailTaken`. Saat dites sungguhan (register dua kali dengan email sama), hasilnya **bukan** `409 Conflict` seperti diharapkan, tapi `500 Internal Server Error`.

**Investigasi:** dicoba langsung insert duplikat ke SQLite dan print error mentahnya:
```go
_, err := db.Exec("INSERT INTO users (email) VALUES ('a@b.com')") // duplikat
fmt.Printf("err: %v\ntype: %T\n", err, err)
```
Hasil aktual: `err: constraint failed: UNIQUE constraint failed: users.email (2067)`, `type: *sqlite.Error`. Errornya **ada**, tapi bertipe `*sqlite.Error` — spesifik untuk driver `modernc.org/sqlite`, **bukan** tipe generik yang bisa dicek portable lintas database (kalau nanti pindah ke Postgres/`pgx`, tipe errornya akan berbeda lagi, misalnya `*pgconn.PgError` dengan `Code == "23505"`). Kode `Service` yang cuma melakukan `fmt.Errorf("...: %w", err)` polos tidak pernah benar-benar **mengenali** error spesifik-driver ini sebagai "email duplikat" — jadi jatuh ke default `500`.

**Perbaikan:** daripada bergantung pada penerjemahan error spesifik-driver yang rapuh dan tidak portable, cek dulu secara eksplisit di level Service sebelum mencoba insert:
```go
if _, err := s.repo.GetByEmail(ctx, email); err == nil {
	return User{}, ErrEmailTaken
}
```

**Trade-off yang jujur diakui:** pendekatan ini punya **race window kecil** — dua request register dengan email yang sama, datang hampir bersamaan, **berpotensi** keduanya lolos dari pengecekan `GetByEmail` (karena email belum ter-insert saat masing-masing mengecek) sebelum salah satu benar-benar melakukan `Create`. Ini konsep race condition yang sama seperti file 20, hanya kali ini antar **request/proses**, bukan antar goroutine dalam satu proses. Constraint `UNIQUE` di skema tabel tetap jadi **pertahanan lapis kedua** yang mencegah data benar-benar terduplikasi walau race ini terjadi (salah satu `Create` akan gagal di level database) — hanya saja pesan errornya ke user tidak akan seindah `409 Conflict` di kasus race yang sangat jarang itu (akan jatuh ke `500` seperti sebelumnya, kasus yang sudah sangat jarang terjadi dibanding tanpa pengecekan sama sekali). Untuk sistem produksi dengan traffic tinggi, penerjemahan kode error spesifik-driver (seperti `pgconn.PgError.Code == "23505"` untuk Postgres) tetap **layak ditambahkan** sebagai pertahanan tambahan yang benar-benar menutup race window ini.

### Bug 2: List kosong menghasilkan JSON `null`, bukan `[]`

Implementasi awal `ListByOwner`:
```go
// versi AWAL
var result []Task // nil kalau tidak ada elemen ditambahkan
for rows.Next() {
	// ...
	result = append(result, t)
}
return result, rows.Err()
```

Saat dites: user baru yang belum punya task sama sekali memanggil `GET /tasks`, respons body-nya `null` (bukan `[]`). Ini **teknis tidak salah** dari sudut pandang Go (`nil` slice memang di-encode `encoding/json` jadi `null` — perilaku yang konsisten dengan yang sudah dibahas di file 16/17), tapi **buruk** dari sudut pandang konsumen API: client yang mengharapkan array (untuk langsung di-*iterate*, misal `for (const t of tasks)` di JavaScript) akan crash atau butuh pengecekan null tambahan yang tidak seharusnya perlu.

**Perbaikan**, satu baris:
```go
result := []Task{} // slice KOSONG (bukan nil) -- agar JSON-nya "[]", bukan "null"
for rows.Next() {
	// ...
}
```

Pelajaran umum dari kedua bug ini: **kode yang lolos `go build` dan `go vet` tidak berarti kode itu berperilaku benar.** Compiler Go memverifikasi kebenaran **tipe**, bukan kebenaran **perilaku**. Keduanya baru ketahuan lewat **menjalankan** skenario sungguhan (persis kenapa file 24 soal testing ada) — dan di proyek nyata, ini akan jadi test case otomatis (`TestRegister_DuplicateEmail_Returns409`, `TestListTasks_Empty_ReturnsEmptyArray`) supaya regresi seperti ini tidak terulang tanpa disadari.

## 25.8 Verifikasi end-to-end lengkap

Server dijalankan (`go run ./cmd/api`) dan diuji dengan request HTTP sungguhan (lewat PowerShell `Invoke-RestMethod`/`Invoke-WebRequest`, sama seperti file 16.8). Semua skenario di bawah **sudah dijalankan dan hasilnya sesuai** kolom "Hasil":

| # | Skenario | Hasil |
|---|----------|-------|
| 1 | `GET /healthz` | `200`, `{"status":"ok"}` |
| 2 | `POST /register` (alice, email baru) | `201`, token JWT diterima |
| 3 | `POST /register` (bob, email baru) | `201`, token JWT diterima |
| 4 | `POST /register` (email alice, duplikat) | `409 Conflict` |
| 5 | `POST /login` (alice, password salah) | `401 Unauthorized` |
| 6 | `POST /login` (alice, password benar) | `200`, token JWT diterima |
| 7 | `POST /tasks` tanpa header Authorization | `401 Unauthorized` |
| 8 | `POST /tasks` (alice, dengan token) | `201`, task tersimpan dengan `owner_id` alice |
| 9 | `GET /tasks` (bob, belum punya task) | `200`, body `[]` (bukan `null`) |
| 10 | `GET /tasks/{id}` (bob mengakses task milik alice) | `403 Forbidden` |
| 11 | `DELETE /tasks/{id}` (alice, task miliknya sendiri) | `204 No Content` |
| 12 | `GET /tasks/{id}` (task yang baru dihapus) | `404 Not Found` |
| 13 | `POST /tasks` x4 (1 tanpa link, 3 dengan link ke server uji lokal: normal/lambat/error) | Semua `201` |
| 14 | `GET /tasks/check-links` | `200`, total durasi **~204ms** (mendekati durasi link paling lambat 200ms, bukan penjumlahan semua), hasil per-link: `200`, `200`, `500` sesuai target masing-masing |

Baris ke-14 adalah pembuktian nyata bahwa fitur concurrency (file 19-21) benar-benar terintegrasi dan bekerja lewat jalur HTTP asli, bukan cuma contoh terisolasi — 3 link dicek **bersamaan**, total waktu mendekati durasi link **paling lambat** (200ms), bukan akumulasi ketiganya (yang seharusnya >200ms kalau sequential).

## 25.9 Menjalankan proyek ini sendiri

```powershell
mkdir taskapi
cd taskapi
go mod init taskapi
go get github.com/golang-jwt/jwt/v5@v5.2.1
go get golang.org/x/crypto/bcrypt@v0.31.0
go get modernc.org/sqlite@v1.34.4
go get github.com/google/uuid@v1.6.0
# ... salin semua file sesuai struktur 25.2 ...
go run ./cmd/api
```

Secara default jalan di port 8080 dengan database SQLite in-memory (data hilang saat restart — ingat 18.1, ini kelemahan storage in-memory, sengaja dipakai di sini demi kemudahan menjalankan tanpa setup eksternal). Untuk override:
```powershell
$env:PORT="9090"
$env:JWT_SECRET="ganti-dengan-secret-yang-panjang-dan-acak"
go run ./cmd/api
```

## 25.10 Ringkasan

Proyek ini membuktikan bahwa materi file 15-24 bukan potongan-potongan lepas — semuanya **saling bergantung dan saling memperkuat** dalam satu sistem nyata:
- Layer Handler/Service/Repository (file 17) memberi tempat yang jelas untuk setiap potongan logika baru (autentikasi, otorisasi, link checker) tanpa mengacaukan struktur yang sudah ada.
- `context.Context` (file 17.5) mengalir dari HTTP request sampai ke query database (file 18) dan pengecekan link konkuren (file 21), membawa kemampuan cancellation/timeout di sepanjang jalan.
- Desain Repository sebagai interface (file 17.2) membuat proyek ini bisa berjalan dengan SQLite untuk demo, dan **hanya butuh ganti satu baris** untuk pindah ke Postgres di produksi.
- Concurrency (file 19-21) bukan fitur terpisah — dia terintegrasi natural ke satu endpoint (`check-links`) yang butuhnya secara organik.
- Bug yang ditemukan (25.7) menunjukkan kenapa testing (file 24) dan verifikasi nyata bukan langkah opsional — keduanya bug yang **lolos type-check** tapi salah secara perilaku.

File berikutnya kembali ke format latihan soal (seperti file 13 di modul CP), kali ini dengan fokus khusus pada concurrency dan pola backend — kesempatan buat kamu mempraktikkan sendiri sebelum lihat solusi. Lanjut ke [[26-latihan-soal-backend-dan-concurrency]].
