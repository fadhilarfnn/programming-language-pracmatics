# TEMPLATE PROYEK DOMAIN-SPECIFIC LANGUAGE (DSL)

## 1. Identitas Proyek
- Nama DSL: Code Documentation Validator DSL
- Nama Kelompok: (kosongin dulu aja masih bingung kita)
- Anggota Kelompok:
    - Muhammad Al Fatih (251524075) 
    - Muhammad Fadhil Arifin (251524076)
- Kelas: 2C
- Topik DSL: Memvalidasi kelengkapan dokumentasi class, method, parameter, dan return value.

## 2. Latar Belakang dan Tujuan
Banyak kode Python pada awalnya tidak dilengkapi docstring yang lengkap dan terstruktur, sehingga sulit dipahami, dipelihara, dan diverifikasi apakah dokumentasi sudah memenuhi standar yang berlaku.

Tujuan pengembangan DSL ini adalah membuat Domain-Specific Language (DSL) kecil yang dapat menulis aturan validasi dokumentasi untuk kode Python, kemudian mengevaluasi apakah class, method, parameter, dan return value sudah memiliki docstring serta bagian `Args:` / `Returns:` yang memadai sesuai standar.

## 3. Praktik atau Standar Acuan
- Nama standar/praktik: Google Python Style Guide, bagian 3.8 (*Comments and Docstrings*), dengan PEP 257 (*Docstring Conventions*) sebagai pendukung.
- Sumber referensi:
  - Google Python Style Guide — 3.8 Comments and Docstrings: https://google.github.io/styleguide/pyguide (diakses 17 Desember 2026)
  - PEP 257 — Docstring Conventions: https://peps.python.org/pep-0257/ (diakses 17 Desember 2026)
- Ketentuan yang digunakan:
  - **K1 (3.8.1, 3.8.3, 3.8.4):** Setiap definisi `class` dan `function`/`method` wajib memiliki docstring (string literal pertama pada body).
  - **K2 (3.8.3):** Parameter fungsi/method dijelaskan di bagian `Args:`; parameter `self` tidak ditulis di dalam `Args:`.
  - **K3 (3.8.3):** Nilai kembalian dijelaskan di bagian `Returns:`; bagian ini tidak wajib apabila fungsi hanya mengembalikan `None`.
  - **K4 (3.8.3):** Fungsi generator (yang menggunakan `yield`) wajib menggunakan bagian `Yields:` sebagai pengganti `Returns:`.
  - **K5 (3.8.1):** Baris ringkasan (*summary line*) pada docstring harus diakhiri tanda baca `.`, `?`, atau `!`.
- Alasan pemilihan acuan:
  1. Google Python Style Guide bagian 3.8 merupakan standar dokumentasi Python yang resmi, terbuka, terdokumentasi jelas, dan digunakan secara luas di industri.
  2. Ketentuan K1–K5 memiliki struktur sintaksis yang konsisten (keberadaan docstring, label `Args:`, `Returns:`, `Yields:`, dan tanda baca akhir baris pertama), sehingga dapat diterjemahkan secara langsung menjadi aturan DSL dan diperiksa secara otomatis.
  3. PEP 257 melengkapi acuan utama sebagai standar resmi konvensi dasar penulisan docstring di Python.

## 4. Rancangan DSL
Jelaskan karakteristik, pengguna, dan ruang lingkup DSL.
- **Karakteristik DSL:** Deklaratif dan *case-sensitive*. Pengguna cukup menuliskan target yang diperiksa (`CLASSES` atau `METHODS`) dan daftar aturan `REQUIRE ...` di dalam blok `CHECK ... END` tanpa perlu mengubah kode program pemeriksa.
- **Target Pengguna:** Mahasiswa, pengembang Python, atau pengajar yang ingin memvalidasi kepatuhan dokumentasi kode Python terhadap aturan Google Style Guide secara cepat.
- **Ruang Lingkup:**
  - Target `CLASSES` memeriksa definisi class pada file Python.
  - Target `METHODS` mencakup seluruh definisi `def` pada file Python (baik method di dalam class maupun function di luar class) agar selaras dengan cakupan K1 tanpa duplikasi blok aturan.
  - Ruang lingkup dibatasi pada K1–K5. Dokumentasi tingkat package/module, bagian `Raises:`/`Attributes:`, pengecualian `@override`, serta gaya bahasa kalimat docstring tidak dicakup pada versi ini.

## 5. Grammar DSL
Tuliskan grammar DSL menggunakan format Lark.

```lark
start: check_block+

check_block: "CHECK" TARGET requirement+ "END"

TARGET: "CLASSES" | "METHODS"

requirement: docstring_rule
           | args_rule
           | returns_rule
           | yields_rule
           | summary_rule

docstring_rule: "REQUIRE" "DOCSTRING"
args_rule:      "REQUIRE" "ARGS" "DOCUMENTED"
returns_rule:   "REQUIRE" "RETURNS" "WHEN" "RETURNING" "VALUE"
yields_rule:    "REQUIRE" "YIELDS" "WHEN" "GENERATOR"
summary_rule:   "REQUIRE" "SUMMARY" "PUNCTUATION"

%import common.WS
%ignore WS
```

## 6. Rules dan Semantic Analysis
Jelaskan aturan validasi dan proses semantic analysis yang diterapkan.

## 7. Implementasi
Jelaskan implementasi DSL menggunakan Python dan Lark.

## 8. Pengujian
Sertakan test cases yang valid dan tidak valid beserta hasil pengujiannya.

## 9. Kesimpulan
Jelaskan hasil dan keterbatasan DSL yang dikembangkan.

## 10. Referensi
Cantumkan seluruh sumber yang digunakan.
