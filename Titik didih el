# 🧪 Kalkulator Titik Didih Larutan

Aplikasi web sederhana untuk menghitung **kenaikan titik didih (ΔTb)** dan **titik didih larutan (Tb)** berdasarkan sifat koligatif larutan. Dibuat dalam satu file HTML, tanpa instalasi dan tanpa koneksi internet.

## ✨ Fitur

- Pilihan pelarut (air, etanol, benzena, asam asetat, kloroform, karbon tetraklorida) dengan nilai Kb dan titik didih murni otomatis.
- Pilihan zat terlarut umum (glukosa, urea, sukrosa, NaCl, KCl, MgCl₂, CaCl₂, Al₂(SO₄)₃) dengan Mr otomatis, atau isi manual.
- Mendukung larutan **nonelektrolit** dan **elektrolit** (faktor van't Hoff dari jumlah ion dan derajat ionisasi).
- Menampilkan hasil ΔTb, Tb larutan, molalitas, mol zat terlarut, dan faktor van't Hoff.
- Langkah penyelesaian ditampilkan secara rinci.
- Tampilan responsif (HP, tablet, laptop) dan ada validasi input.

## 🚀 Cara Menggunakan

1. Simpan file `kalkulator-titik-didih.html`.
2. Buka file tersebut dengan browser (Chrome, Firefox, Edge, Safari).
3. Pilih pelarut dan zat terlarut.
4. Isi massa zat terlarut (gram) dan massa pelarut (gram).
5. Untuk elektrolit, atur jumlah ion (n) dan derajat ionisasi (α).
6. Klik **Hitung** atau tekan **Enter**.
7. Klik **Reset** untuk mengulang.

## 📐 Rumus yang Digunakan

| Besaran | Rumus |
|---|---|
| Mol zat terlarut | n = massa / Mr |
| Molalitas | m = n × (1000 / massa pelarut dalam gram) |
| Faktor van't Hoff | i = 1 + (n − 1)α (nonelektrolit: i = 1) |
| Kenaikan titik didih | ΔTb = Kb × m × i |
| Titik didih larutan | Tb = Tb pelarut + ΔTb |

Keterangan:
- Kb = tetapan kenaikan titik didih molal pelarut (°C kg/mol)
- n (pada i) = jumlah ion hasil ionisasi
- α = derajat ionisasi (0 sampai 1)

## 🧮 Contoh Perhitungan

**Contoh 1 (nonelektrolit)**
18 g glukosa (Mr = 180) dalam 500 g air.

- Mol = 18 / 180 = 0,1 mol
- Molalitas = 0,1 × 1000 / 500 = 0,2 m
- ΔTb = 0,52 × 0,2 = 0,104 °C
- Tb = 100 + 0,104 = **100,104 °C**

**Contoh 2 (elektrolit)**
5,85 g NaCl (Mr = 58,5; n = 2; α = 1) dalam 200 g air.

- Mol = 5,85 / 58,5 = 0,1 mol
- Molalitas = 0,1 × 1000 / 200 = 0,5 m
- i = 1 + (2 − 1) × 1 = 2
- ΔTb = 0,52 × 0,5 × 2 = 0,52 °C
- Tb = 100 + 0,52 = **100,52 °C**

## 📊 Data Pelarut

| Pelarut | Titik didih murni (°C) | Kb (°C kg/mol) |
|---|---|---|
| Air | 100 | 0,52 |
| Etanol | 78,4 | 1,22 |
| Benzena | 80,1 | 2,53 |
| Asam asetat | 118,1 | 3,07 |
| Kloroform | 61,2 | 3,63 |
| Karbon tetraklorida | 76,7 | 5,03 |

Nilai diambil dari data umum pada tekanan 1 atm. Kb dapat diubah manual jika soal memberikan nilai yang berbeda.

## ⚠️ Catatan

- Massa pelarut harus diisi dalam **gram**.
- Untuk zat di luar daftar, pilih "Lainnya (isi manual)" lalu isi Mr, jenis zat, dan data ionnya sendiri.
- Hasil bersifat pendekatan untuk larutan encer ideal.

## 🛠️ Teknologi

HTML, CSS, dan JavaScript murni (tanpa library tambahan).

## 📄 Lisensi

Bebas digunakan dan dimodifikasi untuk keperluan belajar dan pengajaran.
