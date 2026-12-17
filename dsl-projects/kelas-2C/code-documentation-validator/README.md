# TEMPLATE PROYEK DOMAIN-SPECIFIC LANGUAGE (DSL)

## 1. Identitas Proyek
- Nama DSL: Code Documentation Validator DSL
- Nama Kelompok: (diisi oleh anggota)
- Anggota Kelompok: Muhammad Al Fatih, Muhammad Fadhil Arifin
- Kelas: 2C
- Topik DSL: Code Documentation Validator

## 2. Latar Belakang dan Tujuan
Banyak kode Python pada awalnya tidak dilengkapi docstring yang lengkap dan terstruktur, sehingga sulit dipahami, dipelihara, dan diverifikasi apakah dokumentasi sudah memenuhi standar yang berlaku.

Tujuan pengembangan DSL ini adalah membuat Domain-Specific Language (DSL) kecil yang dapat menulis aturan validasi dokumentasi untuk kode Python, kemudian mengevaluasi apakah class, method, parameter, dan return value sudah memiliki docstring serta bagian `Args:` / `Returns:` yang memadai sesuai standar.

## 3. Praktik atau Standar Acuan
- Nama standar/praktik: Google Python Style Guide, bagian 3.8 (Comments and Docstrings)
- Sumber referensi:
  - https://google.github.io/styleguide/pyguide (3.8 Comments and Docstrings)
  - https://peps.python.org/pep-0257/ (PEP 257 — Docstring Conventions)
- Ketentuan yang digunakan:
  - K1: Docstring adalah string pertama di package, module, class, atau function (3.8.1, 3.8.2, 3.8.3, 3.8.4)
  - K2: Parameter fungsi dijelaskan di bagian `Args:`; `self` tidak ditulis di `Args:` (3.8.3)
  - K3: Nilai kembalian dijelaskan di bagian `Returns:`; tidak wajib jika fungsi hanya mengembalikan `None` (3.8.3)
  - K4: Generator memakai `Yields:` sebagai pengganti `Returns:` (3.8.3)
  - K5: Baris ringkasan diakhiri `.`, `?`, atau `!` (3.8.1)
- Alasan pemilihan acuan:
  1. Google Python Style Guide 3.8 adalah standar yang telah disetujui dosen untuk topik ini, jelas, dan berfokus pada docstring yang dapat diperiksa secara otomatis.
  2. Setiap ketentuan (K1–K5) memiliki struktur yang konsisten (string pertama, bagian `Args:`, bagian `Returns:`) sehingga mudah diterjemahkan menjadi aturan DSL yang dapat dievaluasi oleh program.
  3. PEP 257 digunakan sebagai pendukung untuk konvensi penulisan docstring (format `"""`, ringkasan satu baris, dst.).

## 4. Rancangan DSL
Jelaskan karakteristik, pengguna, dan ruang lingkup DSL.

## 5. Grammar DSL
Tuliskan grammar DSL menggunakan format Lark.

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
