# Rancangan DSL — Code Documentation Validator

Dokumen ini berisi rancangan, standar acuan, grammar, rules, kontrak data, semantic analysis, decision log, dan tracker progres untuk proyek **Code Documentation Validator DSL** (kelompok 2C).

---

## 1. Identitas dan Peran

| Item | Isi |
|---|---|
| Nama kelompok | (diisi oleh anggota) |
| Kelas | 2C |
| Anggota 1 (peran A: DSL) | (nama, NIM, GitHub) |
| Anggota 2 (peran B: analisis kode) | (nama, NIM, GitHub) |
| Pemilik fork | (diisi) |
| Kanal komunikasi | (diisi) |
| Jadwal sinkronisasi rutin | (diisi) |
| Tenggat evaluasi kemajuan | (tanyakan ke dosen) |
| Tenggat pengumpulan akhir | (tanyakan ke dosen) |

---

## 2. Latar Belakang dan Tujuan (Orang B)

### Masalah
Banyak kode Python yang ditulis oleh mahasiswa/pengembang tidak dilengkapi docstring yang lengkap dan terstruktur, sehingga sulit dipahami, dipelihara, dan diverifikasi apakah dokumentasi sudah memenuhi standar yang berlaku.

### Tujuan pengembangan DSL
Membuat Domain-Specific Language (DSL) kecil yang dapat menulis aturan validasi dokumentasi untuk kode Python, kemudian mengevaluasi apakah class, method, parameter, dan return value sudah memiliki docstring serta bagian `Args:` / `Returns:` yang memadai sesuai standar.

### Bahasa yang diperiksa
Python

### Standar acuan
- **Google Python Style Guide, bagian 3.8 (Comments and Docstrings)** — sebagai standar utama
- **PEP 257 (Docstring Conventions)** — sebagai pendukung

---

## 3. Standar Acuan (Orang B, review Orang A)

Sumber yang dibuka dan divalidasi:

| No | Sumber | Bagian | Link | Tanggal akses |
|---|---|---|---|---|
| 1 | Google Python Style Guide | 3.8 Comments and Docstrings | https://google.github.io/styleguide/pyguide | (diisi) |
| 2 | PEP 257 — Docstring Conventions | — | https://peps.python.org/pep-0257/ | (diisi) |

### Ketentuan yang dipakai (K1–K5)

| ID | Ketentuan di standar | Sumber (bagian dan link) | Jadi aturan DSL | Jadi pemeriksaan apa |
|---|---|---|---|---|
| K1 | Docstring adalah string pertama di package, module, class, atau function. | Google Python Style Guide 3.8.1 Docstrings; 3.8.2 Modules; 3.8.3 Functions and Methods; 3.8.4 Classes | `REQUIRE DOCSTRING` | Elemen target harus memiliki docstring (string pertama di dalam body) |
| K2 | Parameter fungsi dijelaskan di bagian `Args:`; `self` tidak ditulis di `Args:`. | Google Python Style Guide 3.8.3 Functions and Methods (*Args:*); contoh `self` tidak muncul dalam daftar parameter yang didokumentasikan | `REQUIRE ARGS DOCUMENTED` | Setiap parameter (kecuali `self`) harus muncul di bagian `Args:` docstring |
| K3 | Nilai kembalian dijelaskan di bagian `Returns:`; tidak wajib jika fungsi hanya mengembalikan `None`. | Google Python Style Guide 3.8.3 Functions and Methods (*Returns:*) | `REQUIRE RETURNS WHEN RETURNING VALUE` | Jika fungsi mengembalikan nilai (bukan `None`), docstring harus punya bagian `Returns:` |
| K4 | Generator memakai `Yields:` sebagai pengganti `Returns:`. | Google Python Style Guide 3.8.3 Functions and Methods (*Returns:* / *Yields:*) | (rencana ke depan) `REQUIRE YIELDS WHEN GENERATOR` | Jika fungsi adalah generator, docstring harus punya bagian `Yields:` |
| K5 | Baris ringkasan diakhiri `.`, `?`, atau `!`. | Google Python Style Guide 3.8.1 Docstrings (format ringkasan) | `REQUIRE SUMMARY PUNCTUATION` | Cek karakter terakhir baris pertama (summary) harus salah satu `.`, `?`, atau `!` |

### Alasan pemilihan standar

1. **Google Python Style Guide 3.8** adalah standar yang telah disetujui dosen untuk topik ini, jelas, dan berfokus pada docstring yang dapat diperiksa secara otomatis.
2. Setiap ketentuan (K1–K5) memiliki struktur yang konsisten (string pertama, bagian `Args:`, bagian `Returns:`, dan tanda baca di baris ringkasan) sehingga mudah diterjemahkan menjadi aturan DSL yang dapat dievaluasi oleh program.
3. PEP 257 digunakan sebagai pendukung untuk konvensi penulisan docstring (format `"""`, ringkasan satu baris, dst.).

---

## 4. Rancangan DSL (draft, dikembangkan bersama Orang A)

### Karakteristik
- Bahasa kecil (DSL) untuk menulis aturan pemeriksaan dokumentasi kode Python.
- Setiap blok diawali dengan `CHECK <TARGET>` dan diakhiri dengan `END`.
- Di dalam blok terdapat satu atau lebih `REQUIRE <RULE>`.

### Ruang lingkup target (D6)
- `CLASSES` — semua class
- `METHODS` — semua method dalam class
- `FUNCTIONS` — semua fungsi di luar class

### Bentuk kalimat DSL awal (D3)

```
CHECK CLASSES
    REQUIRE DOCSTRING
END

CHECK METHODS
    REQUIRE DOCSTRING
    REQUIRE ARGS DOCUMENTED
    REQUIRE RETURNS WHEN RETURNING VALUE
END
```

### Rencana semantic analysis (minimal 2 pemeriksaan)
1. Aturan `ARGS DOCUMENTED` tidak valid untuk target `CLASSES` (class tidak memiliki parameter fungsi yang perlu didokumentasikan di `Args:`).
2. Blok `CHECK` yang sama tidak boleh duplikat dalam satu file `.dsl`.
3. Aturan `RETURNS WHEN RETURNING VALUE` hanya bermakna untuk target `METHODS` dan `FUNCTIONS`, bukan `CLASSES`.

---

## 5. Kontrak Data (D4 dan D5)

### Format `program_info` (keluaran extractor, Orang B)

```python
[
    {
        "kind": "class",            # "class" | "function" | "method"
        "name": "Persegi",
        "line": 3,
        "has_docstring": True,
        "params": [],               # untuk class: kosong
        "documented_params": [],
        "returns_value": False,     # apakah ada 'return <nilai>' di body
        "has_returns_section": False,
        "is_generator": False,
        "has_yields_section": False,
    },
    {
        "kind": "method",
        "name": "hitung_luas",
        "line": 7,
        "has_docstring": True,
        "params": ["panjang", "lebar"],   # tanpa 'self'
        "documented_params": ["panjang"],
        "returns_value": True,
        "has_returns_section": False,
        "is_generator": False,
        "has_yields_section": False,
    },
]
```

### Format `rules` (keluaran interpreter, Orang A)

```python
[
    {"type": "require_docstring", "target": "class"},
    {"type": "require_docstring", "target": "method"},
    {"type": "require_args_documented", "target": "method"},
    {"type": "require_returns_when_returning_value", "target": "method"},
    {"type": "require_summary_punctuation", "target": "method"},
]
```

### Aturan kontrak
- Nama field persis sama di kedua sisi (huruf kecil, garis bawah).
- Perubahan kontrak harus diumumkan di chat dan dicatat di Decision Log sebelum kode diubah.
- `self`/`cls` tidak dihitung sebagai parameter yang harus didokumentasikan.
- Apakah function di luar class dianggap target, diputuskan bersama (D6).

---

## 6. Decision Log (D1–D12)

| No | Tanggal | Keputusan | Alasan | Disepakati oleh |
|---|---|---|---|---|
| D1 | | Pembagian peran A dan B | | |
| D2 | | Ketentuan standar yang dipakai (K1–K5) | | |
| D3 | | Bentuk kalimat DSL (sintaks aturan) | | |
| D4 | | Format `program_info` | | |
| D5 | | Format `rules` | | |
| D6 | | Target yang diperiksa | | |
| D7 | | Kasus khusus (`__init__`, private, `*args`, `**kwargs`, `None`) | | |
| D8 | | Bentuk laporan | | |
| D9 | | Nomor baris di laporan | | |
| D10 | | Daftar test case minimal | | |
| D11 | | Fork yang dipakai | | |
| D12 | | Pembuat Pull Request | | |

---

## 7. Tracker Progres

| Tahap | Penanggung jawab | Status | Tanggal selesai | Bukti (link commit) |
|---|---|---|---|---|
| 0. Persiapan | Berdua | belum | | |
| 1. Standar acuan | B (review A) | proses | | |
| 2. Rancangan dan grammar | A (review B) | belum | | |
| 3. Implementasi terpisah | A dan B | belum | | |
| 4. Integrasi | Berdua | belum | | |
| 5. Pengujian | Berdua | belum | | |
| 6. Finalisasi dan PR | Berdua | belum | | |

---

## 8. Referensi

| No | Sumber | Link | Tanggal akses |
|---|---|---|---|
| 1 | Google Python Style Guide, bagian 3.8 | https://google.github.io/styleguide/pyguide | |
| 2 | PEP 257, Docstring Conventions | https://peps.python.org/pep-0257/ | |
| 3 | Dokumentasi Lark | (isi) | |
| 4 | Dokumentasi py-tree-sitter dan tree-sitter-python | (isi) | |
