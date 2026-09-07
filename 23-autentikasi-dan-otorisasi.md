# 23. Autentikasi dan Otorisasi

Sampai file 22, siapapun bisa memanggil semua endpoint Task Manager API tanpa identitas apapun. File ini menambahkan lapisan yang belum ada sama sekali: **autentikasi** (membuktikan "kamu siapa") dan **otorisasi** (menentukan "kamu boleh melakukan apa").

**Peringatan keamanan penting sebelum mulai:** materi ini menunjukkan implementasi autentikasi **fungsional** untuk tujuan belajar, dengan semua kode diverifikasi jalan. Untuk sistem produksi sungguhan yang menangani data nyata, pertimbangkan juga hal-hal di luar cakupan modul ini: rotasi secret key, refresh token yang disimpan aman, rate limiting khusus endpoint login (mencegah brute force), audit logging, dan kemungkinan memakai layanan identity provider matang (Auth0, Keycloak, dll) daripada membangun semuanya dari nol. Jangan hardcode secret key seperti contoh di file ini — selalu dari environment variable/secret manager (file 22.4).

## 23.1 Autentikasi vs otorisasi — dua hal yang berbeda

Dua istilah ini sering tertukar:
- **Autentikasi (authentication, "AuthN")**: memverifikasi identitas — "apakah kamu benar-benar user yang kamu klaim?" (lewat email+password, misalnya).
- **Otorisasi (authorization, "AuthZ")**: memverifikasi izin — "user ini (yang identitasnya sudah terbukti) boleh melakukan aksi ini atau tidak?"

Alurnya selalu **berurutan**: otorisasi tidak mungkin dicek sebelum autentikasi berhasil (tidak ada gunanya bertanya "boleh akses apa" kalau belum tahu itu siapa).

## 23.2 Password hashing dengan `bcrypt` — jangan pernah simpan password polos

Prinsip paling fundamental: **password user tidak boleh pernah disimpan dalam bentuk yang bisa dibaca ulang**, baik plain text maupun terenkripsi-tapi-bisa-didekripsi. Kalau database bocor, password yang tersimpan sebagai hash (satu arah, tidak bisa "dibalik") tetap melindungi user — beda dari enkripsi yang **bisa** dibalik kalau kuncinya juga bocor.

`bcrypt` (package `golang.org/x/crypto/bcrypt`) adalah algoritma hashing password yang **sengaja dibuat lambat** (beda dari hash tujuan umum seperti SHA-256 yang sengaja dibuat cepat) — kelambatan ini justru fitur keamanan: membuat serangan brute-force (coba semua kombinasi password) jadi tidak praktis, karena setiap percobaan makan waktu nyata.

```go
password := "supersecret123"

hash, err := bcrypt.GenerateFromPassword([]byte(password), bcrypt.DefaultCost)
if err != nil {
	panic(err)
}
fmt.Println("hash:", string(hash))
```

Sudah diverifikasi, output aktual:
```
waktu hashing: 46.8726ms
hash: $2a$10$Pr6hCteFia3dwzcsImThSO8BpapGhagamGCnorpQ67OnZPu2chpfq
panjang hash: 60
```

Hashing satu password butuh **~47ms** — terasa lambat dibanding operasi lain di modul ini, tapi itu **sengaja**, dan sepenuhnya wajar untuk operasi login yang jarang terjadi per user (dibandingkan, misalnya, query database yang terjadi ribuan kali per detik).

### Salt otomatis — kenapa hash yang sama menghasilkan output berbeda

```go
hash2, _ := bcrypt.GenerateFromPassword([]byte(password), bcrypt.DefaultCost)
fmt.Println("hash kedua beda dari hash pertama:", string(hash) != string(hash2))
```

Sudah diverifikasi: `true` — hash password **yang sama** dipanggil dua kali menghasilkan **string yang berbeda**. Ini bukan bug, ini fitur: `bcrypt` otomatis menyisipkan **salt** (nilai acak) ke dalam proses hashing setiap kali dipanggil, tersimpan sebagai bagian dari hash itu sendiri (bagian awal string hash, terlihat dari format `$2a$10$...` — `2a` adalah versi algoritma, `10` adalah cost factor, sisanya salt + hash sesungguhnya). Ini mencegah serangan *rainbow table* (tabel pre-computed hash untuk password umum) — karena setiap hash unik meski passwordnya sama, satu tabel pre-computed tidak bisa dipakai untuk semua user sekaligus.

### Verifikasi password

```go
err = bcrypt.CompareHashAndPassword(hash, []byte(password))
fmt.Println("password benar, err:", err)

err = bcrypt.CompareHashAndPassword(hash, []byte("passwordsalah"))
fmt.Println("password salah, err:", err)
```

Sudah diverifikasi:
```
password benar, err: <nil>
password salah, err: crypto/bcrypt: hashedPassword is not the hash of the given password
```

Perhatikan: kamu **tidak pernah** "mendekripsi" hash untuk membandingkan — `CompareHashAndPassword` menghitung ulang hash dari password yang diberikan (memakai salt yang tersimpan di dalam `hash`) dan membandingkan **hasil hash**-nya, bukan password aslinya. Ini konsisten dengan sifat satu-arah hashing.

### Cost factor — trade-off keamanan vs performa

```go
cost, _ := bcrypt.Cost(hash)
fmt.Println("cost tersimpan dalam hash:", cost, "| DefaultCost:", bcrypt.DefaultCost)
```

Sudah diverifikasi: `cost tersimpan dalam hash: 10 | DefaultCost: 10`. **Cost factor** menentukan berapa banyak "putaran" komputasi internal dilakukan — makin tinggi, makin lambat (lebih aman dari brute-force), tapi juga makin lambat untuk user asli yang login normal. `bcrypt.DefaultCost` (10) adalah titik seimbang yang direkomendasikan untuk kebanyakan kasus; menaikkannya (misalnya ke 12) masuk akal untuk sistem dengan kebutuhan keamanan lebih tinggi, dengan trade-off waktu hashing yang naik signifikan (setiap +1 cost melipatgandakan waktu komputasi, karena `bcrypt` didesain berbasis faktor eksponensial).

## 23.3 JWT — JSON Web Token

Setelah password terverifikasi benar, server butuh cara memberi tahu client "kamu sudah login, ini buktinya" untuk dipakai di request-request berikutnya — tanpa harus kirim ulang email+password setiap kali. **JWT** (JSON Web Token) adalah format token yang **self-contained**: berisi data (disebut *claims*) dan **ditandatangani secara kriptografis**, sehingga server bisa memverifikasi keasliannya tanpa perlu menyimpan session state di server (beda dari session cookie tradisional yang butuh lookup ke storage server setiap request).

Struktur JWT: tiga bagian dipisah titik, `header.payload.signature` — semuanya encoded base64 (bisa "dibaca" siapapun, **tidak** dienkripsi, hanya ditandatangani — jangan pernah taruh data sensitif seperti password di dalam claims).

Library yang dipakai: `github.com/golang-jwt/jwt/v5`. **Penting soal versi:** paket ini punya versi `v4` dan versi lama `dgrijalva/jwt-go` yang sudah **tidak dirawat lagi** dan disarankan pindah — pastikan selalu memakai `golang-jwt/jwt/v5` (versi mayor terbaru per penulisan modul ini), yang membawa desain ulang signifikan dibanding v4 termasuk cara validasi claims ([migration guide resmi](https://github.com/golang-jwt/jwt/blob/main/MIGRATION_GUIDE.md)).

### Membuat token

```go
var secretKey = []byte("kunci-rahasia-jangan-hardcode-di-produksi")

type AppClaims struct {
	UserID int64  `json:"user_id"`
	Role   string `json:"role"`
	jwt.RegisteredClaims
}

func generateToken(userID int64, role string, ttl time.Duration) (string, error) {
	claims := AppClaims{
		UserID: userID,
		Role:   role,
		RegisteredClaims: jwt.RegisteredClaims{
			ExpiresAt: jwt.NewNumericDate(time.Now().Add(ttl)),
			IssuedAt:  jwt.NewNumericDate(time.Now()),
		},
	}
	token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
	return token.SignedString(secretKey)
}
```

`AppClaims` **meng-embed** `jwt.RegisteredClaims` (struct embedding, file 08) — ini claims standar JWT (`exp` untuk waktu kedaluwarsa, `iat` untuk waktu dibuat, dll, sesuai [spesifikasi RFC 7519](https://datatracker.ietf.org/doc/html/rfc7519)) digabung dengan field custom milikmu sendiri (`UserID`, `Role`). `jwt.SigningMethodHS256` adalah algoritma tanda tangan **simetris** (kunci yang sama dipakai untuk membuat **dan** memverifikasi tanda tangan) — cocok untuk kasus server yang membuat dan memverifikasi token-nya sendiri (beda dari algoritma asimetris seperti RS256, yang lebih relevan kalau ada pihak lain yang perlu memverifikasi token tanpa memegang kunci pembuatnya).

### Memverifikasi token

```go
func parseToken(tokenStr string) (*AppClaims, error) {
	claims := &AppClaims{}
	token, err := jwt.ParseWithClaims(tokenStr, claims, func(t *jwt.Token) (interface{}, error) {
		return secretKey, nil
	})
	if err != nil {
		return nil, err
	}
	if !token.Valid {
		return nil, fmt.Errorf("token tidak valid")
	}
	return claims, nil
}
```

Fungsi callback (`func(t *jwt.Token) (interface{}, error) { return secretKey, nil }`) memberitahu library **kunci mana** yang dipakai untuk verifikasi — bentuk callback ini (bukan langsung parameter) memungkinkan skenario lanjutan seperti memilih kunci berdasarkan informasi di header token (relevan untuk RS256 dengan banyak kunci, di luar cakupan modul ini).

### Empat skenario yang sudah diverifikasi

```
--- kasus 1: token valid ---
parsed -> UserID=42 Role=admin | err=<nil>

--- kasus 2: token EXPIRED ---
parse token expired, err: token has invalid claims: token is expired

--- kasus 3: token DIUBAH (tampering) ---
parse token tampered, err: token signature is invalid: signature is invalid

--- kasus 4: secret key BEDA (simulasi orang lain mencoba forge token) ---
parse token dengan secret salah, err: token signature is invalid: signature is invalid
```

Tiga kasus terakhir adalah **inti keamanan JWT**: token yang sudah lewat waktu kedaluwarsa (`exp`) ditolak otomatis oleh `ParseWithClaims` (kamu tidak perlu mengecek `exp` manual). Token yang **isinya diubah sedikit pun** (bahkan cuma mengganti beberapa karakter di bagian akhir, seperti simulasi kasus 3) akan gagal validasi signature — karena signature dihitung dari **seluruh** isi header+payload, mengubah satu karakter saja membuat signature tidak lagi cocok. Dan token yang dibuat dengan **secret key berbeda** dari yang dipakai server untuk verifikasi juga otomatis ditolak — inilah yang mencegah siapapun memalsukan token tanpa mengetahui secret key server.

## 23.4 Middleware autentikasi dan otorisasi

Menyatukan `bcrypt` + JWT ke dalam middleware HTTP (pola middleware dari file 17.7).

### Login handler

```go
func loginHandler(w http.ResponseWriter, r *http.Request) {
	var req struct {
		Email    string `json:"email"`
		Password string `json:"password"`
	}
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
		w.WriteHeader(http.StatusBadRequest)
		fmt.Fprintln(w, `{"error":"body tidak valid"}`)
		return
	}

	u, ok := users[req.Email]
	if !ok {
		w.WriteHeader(http.StatusUnauthorized)
		fmt.Fprintln(w, `{"error":"email atau password salah"}`)
		return
	}

	if err := bcrypt.CompareHashAndPassword([]byte(u.PasswordHash), []byte(req.Password)); err != nil {
		w.WriteHeader(http.StatusUnauthorized)
		fmt.Fprintln(w, `{"error":"email atau password salah"}`)
		return
	}

	token, err := generateToken(u)
	// ... kirim token sebagai JSON response ...
}
```

**Detail keamanan penting:** pesan error untuk "email tidak ketemu" dan "password salah" **sengaja dibuat identik** (`"email atau password salah"`). Kalau pesannya beda (misalnya "email tidak ditemukan" vs "password salah"), penyerang bisa memakai perbedaan itu untuk **enumerasi** — mencoba banyak email dan melihat mana yang "ada" di sistem berdasarkan pesan errornya, sebelum lanjut mencoba brute-force password untuk email yang dikonfirmasi ada. Menyamakan pesan menutup celah informasi ini.

### Middleware autentikasi

```go
func AuthMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		authHeader := r.Header.Get("Authorization")
		if authHeader == "" {
			w.WriteHeader(http.StatusUnauthorized)
			fmt.Fprintln(w, `{"error":"header Authorization wajib ada"}`)
			return
		}

		parts := strings.SplitN(authHeader, " ", 2)
		if len(parts) != 2 || parts[0] != "Bearer" {
			w.WriteHeader(http.StatusUnauthorized)
			fmt.Fprintln(w, `{"error":"format header harus: Bearer <token>"}`)
			return
		}

		claims := &Claims{}
		token, err := jwt.ParseWithClaims(parts[1], claims, func(t *jwt.Token) (interface{}, error) {
			return secretKey, nil
		})
		if err != nil || !token.Valid {
			w.WriteHeader(http.StatusUnauthorized)
			fmt.Fprintf(w, `{"error":"token tidak valid: %s"}`+"\n", err)
			return
		}

		ctx := context.WithValue(r.Context(), claimsKey, claims)
		next.ServeHTTP(w, r.WithContext(ctx))
	})
}
```

Format standar header adalah `Authorization: Bearer <token>` — "Bearer" (pembawa) berarti siapapun yang **membawa** token ini dianggap berhak, tanpa pembuktian tambahan (makanya sangat penting token tidak pernah "bocor" ke pihak yang salah — selalu lewat HTTPS di produksi, tidak pernah di-log). Setelah tervalidasi, `claims` disisipkan ke `context.Context` (pola yang sama dari file 17.5, 17.7) — supaya handler-handler berikutnya di chain bisa **membaca** identitas user tanpa perlu parsing token lagi.

### Middleware otorisasi berbasis role (RBAC dasar)

```go
func RequireRole(role string) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			claims, ok := r.Context().Value(claimsKey).(*Claims)
			if !ok {
				w.WriteHeader(http.StatusInternalServerError)
				return
			}
			if claims.Role != role {
				w.WriteHeader(http.StatusForbidden)
				fmt.Fprintln(w, `{"error":"akses ditolak, butuh role `+role+`"}`)
				return
			}
			next.ServeHTTP(w, r)
		})
	}
}
```

**RBAC** (Role-Based Access Control) adalah model otorisasi paling umum: setiap user punya satu (atau lebih) **role** (misalnya `"admin"`, `"member"`), dan setiap endpoint menentukan role mana yang diizinkan. `RequireRole("admin")` **wajib** dipasang **setelah** `AuthMiddleware` dalam urutan chain — dia butuh `claims` yang sudah disisipkan `AuthMiddleware` ke context, kalau dipasang sendirian tanpa `AuthMiddleware` di depannya, `r.Context().Value(claimsKey)` tidak akan ketemu apapun.

Penting dibedakan status code yang dipakai: **401 Unauthorized** berarti "identitas kamu belum terbukti/tidak valid" (dipakai `AuthMiddleware`), sedangkan **403 Forbidden** berarti "identitas kamu sudah terbukti valid, tapi kamu **tidak berhak**" (dipakai `RequireRole`) — dua makna yang secara teknis berbeda dan sebaiknya tidak disamakan begitu saja.

### Menyusun route dengan kombinasi middleware berbeda per endpoint

```go
mux := http.NewServeMux()
mux.HandleFunc("POST /login", loginHandler) // publik, tanpa middleware apapun
mux.Handle("GET /profile", chain(http.HandlerFunc(profileHandler), AuthMiddleware))
mux.Handle("GET /admin-only", chain(http.HandlerFunc(adminOnlyHandler), AuthMiddleware, RequireRole("admin")))
```

Beda dari file 17.8 yang memasang middleware **global** (semua route kena `Chain` yang sama), di sini setiap route bisa punya **kombinasi middleware sendiri** — `/login` publik total, `/profile` butuh login (role apapun), `/admin-only` butuh login **dan** role admin. Ini pola umum karena tidak semua endpoint API butuh proteksi yang sama.

### Verifikasi end-to-end — 6 skenario

Sudah diverifikasi dengan server HTTP sungguhan (dua user seed: `admin@example.com` role `admin`, `user@example.com` role `member`):

| Skenario | Status aktual |
|---|---|
| Login dengan email+password benar | `200`, token JWT diterima |
| Login dengan password salah | `401` |
| Akses `/profile` tanpa header Authorization | `401` |
| Akses `/profile` dengan token valid (user role member) | `200`, body `{role:member, user_id:2}` |
| Akses `/admin-only` sebagai member (role salah) | `403` |
| Login sebagai admin, akses `/admin-only` | `200` |

Keenam hasil ini **sesuai persis** dengan yang diharapkan — bukti bahwa alur autentikasi (login → dapat token → pakai token) dan otorisasi (role member ditolak dari endpoint admin, role admin diterima) bekerja end-to-end, bukan cuma benar secara teori.

## 23.5 Menyatukan ke Task Manager API

Untuk proyek Task Manager API (file 15-22), autentikasi ini berarti setiap task punya **pemilik** (`UserID`), dan `TaskHandler` perlu memastikan user hanya bisa mengakses task miliknya sendiri:

```go
func (h *Handler) get(w http.ResponseWriter, r *http.Request) {
	claims := r.Context().Value(claimsKey).(*Claims) // dari AuthMiddleware

	id, err := strconv.ParseInt(r.PathValue("id"), 10, 64)
	if err != nil {
		writeError(w, http.StatusBadRequest, "id harus berupa angka")
		return
	}

	t, err := h.svc.GetTask(r.Context(), id)
	if err != nil {
		mapError(w, err)
		return
	}

	// Otorisasi di level DATA, bukan cuma di level endpoint:
	// task ADA, tapi kalau bukan milik user ini, tetap ditolak.
	if t.OwnerID != claims.UserID {
		writeError(w, http.StatusForbidden, "kamu tidak berhak mengakses task ini")
		return
	}

	writeJSON(w, http.StatusOK, t)
}
```

Ini contoh **otorisasi di level data** (bukan cuma di level endpoint seperti `RequireRole`) — dua user yang sama-sama role `"member"` tetap harus dicegah mengakses task milik satu sama lain. Pola `RequireRole` (23.4) cukup untuk membedakan "kelas" akses (admin vs member), tapi untuk kepemilikan data individual, pengecekan tambahan seperti ini di level Handler (atau lebih baik lagi, di level Service supaya konsisten dipakai dari jalur manapun) tetap diperlukan.

## 23.6 Perbandingan mental model untuk yang familiar C++ competitive programming

| Konsep | Analoginya |
|---|---|
| `bcrypt` hash satu-arah | Mirip fungsi hash yang dipakai di hash map/hash set CP — tapi versi yang **sengaja dibuat lambat** dan tahan brute-force, bukan dioptimalkan untuk kecepatan |
| JWT signature | Mirip checksum/hash untuk memverifikasi data tidak diubah — bedanya JWT pakai kriptografi dengan kunci rahasia, bukan cuma checksum biasa |
| Middleware chain untuk auth | Sama seperti pola middleware file 17 — cuma kali ini kontennya soal identitas, bukan logging |
| RBAC | Tidak ada analogi langsung di CP — paling dekat adalah "precondition checking" sebelum menjalankan operasi tertentu |

## 23.7 Ringkasan

- **Autentikasi** membuktikan identitas, **otorisasi** menentukan izin — selalu berurutan, autentikasi dulu.
- `bcrypt.GenerateFromPassword`/`CompareHashAndPassword` untuk password: satu arah, otomatis bersalt (hash sama menghasilkan output berbeda tiap kali), sengaja lambat untuk menahan brute-force.
- JWT (`golang-jwt/jwt/v5`) membawa claims yang ditandatangani; otomatis menolak token expired, token yang isinya diubah (signature tidak cocok), dan token yang ditandatangani dengan kunci berbeda.
- Middleware auth memvalidasi token dari header `Authorization: Bearer <token>`, menyisipkan claims ke context untuk dibaca handler berikutnya.
- RBAC (`RequireRole`) membedakan level akses berdasarkan role; **401** untuk identitas tidak valid, **403** untuk identitas valid tapi tidak berhak — dua makna berbeda.
- Otorisasi di level endpoint (role) tidak cukup untuk data yang punya kepemilikan individual — perlu pengecekan tambahan (misalnya `OwnerID != claims.UserID`) di level Handler/Service.

File berikutnya memastikan semua yang sudah dibangun **benar** lewat automated testing — karena "sudah dicoba manual sekali dan jalan" tidak cukup untuk kode yang akan terus berubah. Lanjut ke [[24-testing-di-go]].
