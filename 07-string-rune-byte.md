# 7. String, Byte, dan Rune

Ini area yang sering membingungkan programmer C++ karena Go membedakan tiga konsep yang di C++ biasa "dicampur" jadi satu: **string** (urutan byte immutable), **byte** (satu unit 8-bit), dan **rune** (satu code point Unicode, setara "karakter" yang sesungguhnya). Kalau soal CP kamu hanya berurusan dengan ASCII (huruf a-z, A-Z, digit), sebagian besar detail rune bisa diabaikan — tapi tetap penting paham dasarnya supaya tidak salah pilih fungsi.

## 7.1 String immutable — tidak bisa diubah in-place

Beda dari `std::string` C++ yang bisa dimodifikasi langsung (`s[0] = 'H'`), string di Go **immutable** — sekali dibuat, isinya tidak bisa diubah:

```go
s := "hello"
// s[0] = 'H' // COMPILE ERROR: cannot assign to s[0]
```

Kalau butuh "mengubah" string, kamu harus membuat string **baru**, biasanya lewat konversi ke `[]byte` atau `[]rune`, modifikasi di sana, lalu convert balik ke string (dijelaskan 7.4-7.5).

## 7.2 `s[i]` menghasilkan `byte`, bukan karakter

Ini beda konsep dari `std::string::operator[]` C++ yang mengembalikan `char`. Di Go, indexing string mengembalikan tipe **`byte`** (alias `uint8`) — sebuah angka, bukan representasi karakter langsung:

```go
s := "hello"
b := s[0]
fmt.Println(b)          // 104 -- angka, BUKAN 'h'
fmt.Println(string(b))  // "h" -- perlu convert eksplisit untuk lihat sebagai karakter
fmt.Printf("%c\n", b)   // h -- atau pakai format %c
```

Kalau kamu langsung `fmt.Println(s[0])` mengharap keluar `h`, kamu akan kaget lihat `104`. Ini konsisten dengan cara Go memperlakukan string sebagai **urutan byte**, bukan urutan karakter — mirip semantik `char` di C (angka ASCII), bukan semantik `std::string`.

## 7.3 UTF-8: `len(s)` menghitung byte, bukan karakter

Go string di-encode sebagai UTF-8, dan karakter non-ASCII (misalnya huruf beraksen, emoji, karakter Unicode lain) bisa memakan **lebih dari 1 byte**. `len(s)` selalu menghitung **jumlah byte**, bukan jumlah karakter yang tampak:

```go
s := "héllo" // 'é' memakai 2 byte di UTF-8
fmt.Println(len(s)) // 6 -- BUKAN 5!

runeCount := 0
for range s { // range atas string mengiterasi per RUNE, bukan per byte
	runeCount++
}
fmt.Println(runeCount) // 5 -- ini jumlah karakter/rune sesungguhnya
```

**Untuk soal CP yang hanya melibatkan ASCII** (huruf standar, digit, simbol umum), `len(s)` selalu sama dengan jumlah karakter, jadi tidak perlu khawatir. Masalah ini **hanya relevan** kalau soal secara eksplisit menyebutkan input bisa berisi karakter Unicode/multi-byte (relatif jarang di soal easy-medium, tapi baik untuk tahu supaya tidak bingung kalau muncul).

### `range` atas string memberikan rune, dengan index yang bisa "melompat"

```go
s := "héllo"
for i, r := range s {
	fmt.Printf("byte-index=%d rune=%c codepoint=%d\n", i, r, r)
}
```

Output:
```
byte-index=0 rune=h codepoint=104
byte-index=1 rune=é codepoint=233
byte-index=3 rune=l codepoint=108
byte-index=4 rune=l codepoint=108
byte-index=5 rune=o codepoint=111
```

Perhatikan index melompat dari `1` ke `3` — itu karena `é` menghabiskan 2 byte, jadi karakter berikutnya (`l`) dimulai di byte index 3. Sekali lagi: **untuk input ASCII murni, ini tidak akan terjadi** (semua karakter tetap 1 byte), jadi kamu bisa treat `i` seperti index karakter biasa.

## 7.4 Konversi `string` ↔ `[]byte`

```go
s := "abc"
bs := []byte(s) // ini adalah COPY independen, bukan view
bs[0] = 'z'
fmt.Println(string(bs)) // "zbc"
fmt.Println(s)          // "abc" -- s ASLI tidak berubah
```

Pola ini yang dipakai kalau kamu butuh "mengubah karakter tertentu" di sebuah string:

```go
func gantiKarakter(s string, idx int, c byte) string {
	bs := []byte(s)
	bs[idx] = c
	return string(bs)
}
```

Padanan C++: `std::string` sudah bisa dimodifikasi langsung tanpa perlu convert, tapi konsepnya (butuh copy kalau string asli tidak boleh berubah) tetap relevan kalau soal butuh immutability.

## 7.5 Konversi `string` ↔ `[]rune` — untuk kasus non-ASCII

Kalau soal melibatkan Unicode dan kamu perlu manipulasi **per karakter** (bukan per byte), convert ke `[]rune`:

```go
s := "héllo"
rs := []rune(s)
fmt.Println(len(rs)) // 5 -- beda dari len(s) yang 6 (byte)
rs[0] = 'H'
fmt.Println(string(rs)) // "Héllo"
```

**Rule of thumb untuk CP:** kalau soal cuma pakai ASCII (99% soal easy-medium), pakai `[]byte`. Kalau soal eksplisit sebut Unicode/karakter internasional, pakai `[]rune`.

## 7.6 Membangun string secara efisien — `strings.Builder`

Concatenation dengan `+` di loop **bekerja**, tapi lambat untuk banyak iterasi karena setiap `+` membuat string baru (string immutable, jadi tiap `+=` = alokasi + copy penuh, mirip masalah performa `std::string` kalau kamu terus-terusan `+=` tanpa `reserve`). Untuk membangun string besar secara iteratif, pakai `strings.Builder`:

```go
var sb strings.Builder
for i := 0; i < 5; i++ {
	sb.WriteString("x")
}
fmt.Println(sb.String()) // "xxxxx"
```

Padanan C++: `std::ostringstream` atau `std::string` dengan `+=`/`append` (yang di C++ modern sudah cukup efisien secara amortized, beda dari Go di mana `+=` string benar-benar re-alokasi setiap kali). Kalau kamu build output dengan banyak baris/token di loop, **selalu** pakai `strings.Builder`, jangan `+=` berulang.

## 7.7 Package `strings` — pengganti sebagian `<algorithm>` dan method `std::string`

Berikut fungsi yang paling sering dipakai di CP (semua sudah diverifikasi):

```go
strings.ToUpper("hello")           // "HELLO"
strings.ToLower("HELLO")           // "hello"
strings.TrimSpace("  hi  ")        // "hi"
strings.Contains("hello world", "world") // true
strings.HasPrefix("hello.go", "hello")   // true
strings.HasSuffix("hello.go", ".go")     // true
strings.Split("a,b,c", ",")        // []string{"a","b","c"}
strings.Fields("  a   b  c ")      // []string{"a","b","c"} -- split by whitespace, buang kosong
strings.Join([]string{"a","b","c"}, "-") // "a-b-c"
strings.Replace("aaaa", "a", "b", 2)     // "bbaa" -- replace 2 kemunculan pertama
strings.ReplaceAll("aaaa", "a", "b")     // "bbbb"
strings.Repeat("ab", 3)             // "ababab"
strings.Index("hello", "ll")        // 2 -- posisi substring pertama, -1 kalau tidak ketemu
strings.Count("cheese", "e")        // 3
```

| C++ | Go |
|-----|-----|
| `s.substr(l, len)` | `s[l:l+len]` |
| `toupper`/`tolower` per char, atau `transform` | `strings.ToUpper(s)` / `strings.ToLower(s)` |
| manual trim whitespace | `strings.TrimSpace(s)` |
| `s.find(sub) != string::npos` | `strings.Contains(s, sub)` |
| manual split by delimiter | `strings.Split(s, delim)` |
| `stringstream >> token` (split by whitespace) | `strings.Fields(s)` |
| manual join loop | `strings.Join(slice, sep)` |

## 7.8 Package `strconv` — konversi string ↔ angka

```go
n, err := strconv.Atoi("42")        // string -> int
s := strconv.Itoa(123)              // int -> string
f, err := strconv.ParseFloat("3.14", 64) // string -> float64

_, err2 := strconv.Atoi("notanumber")
fmt.Println(err2 != nil) // true -- SELALU cek error kalau input bisa invalid
```

Padanan C++: `stoi`, `to_string`, `stod`. Beda pentingnya: fungsi Go **selalu** mengembalikan `error` sebagai nilai kedua (bukan exception seperti `std::invalid_argument` C++), jadi kamu **harus** cek `err` secara eksplisit kalau ada kemungkinan parsing gagal — kalau diabaikan (`n, _ := strconv.Atoi(...)`), kegagalan parsing akan senyap mengembalikan `0` tanpa program crash.

Untuk parsing input soal CP yang **dijamin valid** (angka pasti berformat benar sesuai constraint soal), kamu bisa aman mengabaikan error dengan `_`:
```go
n, _ := strconv.Atoi(token) // aman kalau token dijamin format angka valid
```

## 7.9 Aritmatika karakter — masih bisa seperti C++

Karena `byte`/`rune` pada dasarnya angka, operasi aritmatika ASCII klasik tetap bekerja sama seperti `char` di C++:

```go
c := byte('a')
c2 := c + 1
fmt.Println(string(c2)) // "b"

digit := byte('7')
num := digit - '0'
fmt.Println(num) // 7 (sebagai angka)

isUpper := func(c byte) bool { return c >= 'A' && c <= 'Z' }
```

Ini identik dengan idiom C++ (`c - '0'` untuk digit ke int, `c + 1` untuk karakter berikutnya, dll) — mental model kamu soal ASCII arithmetic **tidak perlu berubah**, cuma perlu ingat tipe hasilnya `byte`/`rune`, bukan `int`, jadi kadang butuh convert eksplisit kalau dipakai bersama variabel `int`.

## 7.10 Perbandingan string

String bisa dibandingkan langsung dengan operator `< > == <= >=`, secara **lexicographic byte-wise** (mirip `std::string::compare` / operator perbandingan bawaan `std::string`):

```go
fmt.Println("apple" < "banana")  // true
fmt.Println("apple" == "apple")  // true
fmt.Println("Apple" < "apple")   // true -- karena 'A' (65) < 'a' (97) di ASCII
```

Ini sama seperti C++, jadi kalau soal butuh sorting alfabetis dan sensitif huruf besar/kecil, perilakunya identik dengan yang biasa kamu andalkan di C++.

## 7.11 Slicing string (untuk ASCII, aman seperti substring)

```go
s := "hello"
fmt.Println(s[1:4]) // "ell"
```

Untuk string ASCII, slicing `s[low:high]` bekerja seperti `s.substr(low, high-low)` di C++. **Peringatan:** untuk string yang berisi karakter multi-byte (non-ASCII), slicing berdasarkan index byte bisa memotong di tengah karakter dan menghasilkan string yang corrupt — tapi sekali lagi, ini hanya relevan kalau soal melibatkan Unicode.

## 7.12 Ringkasan mapping cepat C++ → Go

| C++ | Go |
|-----|-----|
| `std::string s = "hi";` | `s := "hi"` |
| `s[0] = 'H';` (mutable) | tidak bisa langsung; convert ke `[]byte`, modif, convert balik |
| `char c = s[0];` | `b := s[0]` (tipe `byte`, angka) |
| `s.length()` / `s.size()` | `len(s)` (byte count) |
| `s.substr(l, len)` | `s[l:l+len]` |
| `s1 + s2` | `s1 + s2` (sama, tapi lambat kalau banyak di loop) |
| `ostringstream` untuk build string | `strings.Builder` |
| `stoi(s)` | `strconv.Atoi(s)` (return error, bukan exception) |
| `to_string(n)` | `strconv.Itoa(n)` |
| `c - '0'` untuk digit ke int | sama persis, `c - '0'` |

**Checklist sebelum submit kalau pakai string:**
- [ ] Apakah saya butuh modifikasi string di loop banyak kali? Kalau ya, pakai `strings.Builder`, jangan `+=`.
- [ ] Apakah soal melibatkan karakter non-ASCII? Kalau ya, hati-hati dengan `len()` dan indexing — pertimbangkan `[]rune`.
- [ ] Apakah saya selalu cek `err` dari `strconv.Atoi`/`ParseFloat` kalau input tidak dijamin valid?

Lanjut ke [08-struct-pointer-interface-generics.md](08-struct-pointer-interface-generics.md).
