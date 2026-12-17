# Java Naming Validator

DSL untuk memvalidasi penamaan class, method, variable, dan constant pada kode Java sesuai konvensi penamaan Java.

## 1. Identitas Proyek

- Nama DSL: Java Naming Validator
- Nama Kelompok: _(isi)_
- Anggota Kelompok:
  - Muhamad Akmal Rizqillah - NIM 251524113
  - Muhammad Iqbal - NIM 251524114
- Kelas: 2D - D4 Teknik Informatika, Politeknik Negeri Bandung
- Topik DSL: Java Naming Convention DSL - memvalidasi penamaan class, method, variable, dan constant sesuai konvensi Java.

## 2. Latar Belakang dan Tujuan

### Latar belakang

Compiler Java hanya memeriksa apakah sebuah nama adalah identifier yang sah. Nama seperti `class order_manager`, `void Hitung_Total()`, atau `static final int maxsize` tetap lolos kompilasi, padahal ketiganya melanggar konvensi penamaan Java. Pelanggaran semacam ini membuat kode lebih sulit dibaca, karena pembaca tidak bisa lagi menebak jenis sebuah nama dari bentuknya. Contohnya, nama berawalan huruf kapital biasanya dibaca sebagai tipe, dan nama huruf besar semua dibaca sebagai konstanta.

Saat ini pemeriksaan konvensi biasanya dilakukan manual saat code review, atau dengan aturan yang ditulis langsung (hardcoded) di dalam program pemeriksa. Jika aturan berubah, misalnya sebuah tim memakai standar yang sedikit berbeda, kode pemeriksanya harus ikut diubah.

### Tujuan

1. Menyediakan DSL untuk menuliskan aturan penamaan Java secara deklaratif dan mudah dibaca, terpisah dari kode pemeriksa.
2. Menurunkan setiap aturan DSL langsung dari standar acuan yang jelas (lihat bagian 3), sehingga setiap hasil pemeriksaan dapat ditelusuri ke ketentuan sumbernya.
3. Menghasilkan laporan PASS / FAIL untuk setiap nama yang diperiksa, lengkap dengan ID aturan, lokasi baris, dan alasannya.

## 3. Praktik atau Standar Acuan

- Nama standar/praktik:
  1. **Oracle - Code Conventions for the Java Programming Language, bab 9 "Naming Conventions"** (acuan utama)
  2. **Google Java Style Guide, bab 5 "Naming"** (acuan pelengkap)
  3. **The Java Language Specification (JLS) §3.8 dan §8.8** (aturan bahasa yang menjadi batas bawah)
- Sumber referensi:
  1. https://www.oracle.com/java/technologies/javase/codeconventions-namingconventions.html
  2. https://google.github.io/styleguide/javaguide.html#s5-naming
  3. https://docs.oracle.com/javase/specs/jls/se21/html/index.html
- Ketentuan yang digunakan: konvensi penamaan untuk package, class, interface, enum, method, field, constant, parameter, dan variabel lokal. Daftar lengkap ketentuan dan pemetaannya ke aturan DSL (R01-R15) ada di [docs/rancangan-dsl.md](docs/rancangan-dsl.md).
- Alasan pemilihan acuan:
  - **Oracle Code Conventions** adalah konvensi resmi dari pemilik bahasa Java dan menjadi dasar praktik penamaan Java secara umum. Kelemahannya, dokumen ini sudah diarsipkan (revisi terakhir 1999) dan beberapa ketentuannya kurang rinci.
  - **Google Java Style Guide** masih dipelihara dan lebih presisi. Contohnya, panduan ini mendefinisikan dengan jelas kapan sebuah field dianggap konstanta (`static final` yang isinya tidak dapat diubah), dan mengatur nama parameter, variabel lokal, serta type variable secara terpisah. Karena itu dokumen ini dipakai untuk melengkapi bagian yang tidak dirinci oleh Oracle.
  - **JLS** dipakai untuk ketentuan yang bukan sekadar gaya tetapi aturan bahasa, misalnya nama constructor wajib sama dengan nama class.

## 4. Rancangan DSL

DSL ini bersifat deklaratif: satu blok `rule` mewakili satu aturan R01-R15, dan pola yang dipakai berulang diberi nama lewat `pattern`.

**Pengguna:** mahasiswa, asisten/dosen praktikum, dan developer Java.

**Ruang lingkup:** aturan R01-R15. DSL ini tidak memeriksa format kode, logika program, atau error kompilasi.

**Sintaks:**

```
pattern UpperCamelCase = /^[A-Z][a-zA-Z0-9]*$/

rule R02 for class {
    match UpperCamelCase
    severity error
    message "Class harus UpperCamelCase"
}
```

Kondisi yang tersedia: `match` (harus cocok), `forbid` (tidak boleh cocok), `min_length` (panjang minimum), `allow` (nama pengecualian), dan `same_as class` (khusus constructor). Setiap aturan minimal punya satu kondisi, diikuti `severity` dan `message`. Contoh lengkap R01-R15 ada di `contoh.dsl`.


## 5. Grammar DSL

_(PIC: Muhamad Akmal Rizqillah - lihat `grammar.lark`.)_

## 6. Rules dan Semantic Analysis

Daftar aturan R01-R15 dan sumbernya: [docs/rancangan-dsl.md](docs/rancangan-dsl.md).

_(PIC: Muhammad Iqbal - proses semantic analysis, diisi pada tahap implementasi.)_

## 7. Implementasi

_(Diisi pada tahap implementasi: Python + Lark.)_

## 8. Pengujian

_(Lihat `test_cases/test_cases.md`.)_

## 9. Kesimpulan

_(Diisi di akhir.)_

## 10. Referensi

1. Oracle. *Code Conventions for the Java Programming Language: 9. Naming Conventions*. https://www.oracle.com/java/technologies/javase/codeconventions-namingconventions.html
2. Google. *Google Java Style Guide: 5. Naming*. https://google.github.io/styleguide/javaguide.html#s5-naming
3. Gosling, J., dkk. *The Java Language Specification, Java SE 21 Edition*, §3.8 Identifiers dan §8.8 Constructor Declarations. https://docs.oracle.com/javase/specs/jls/se21/html/index.html
4. Lark - a parsing toolkit for Python. https://github.com/lark-parser/lark
