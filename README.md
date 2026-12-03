# Analisis Data Akademik Mahasiswa: Exploratory Data Analysis (EDA)

Proyek EDA untuk memahami faktor yang berkaitan dengan **putus studi (dropout)** dan **keberhasilan akademik** mahasiswa, lalu menguji model prediksi dini. Dikerjakan sebagai tugas mata kuliah (laporan akhir dipakai sebagai UTS).

> **Catatan data:** dataset yang dipakai berasal dari Politeknik Portalegre, Portugal, dan dipakai sebagai studi kasus. Angka dalam proyek ini **bukan** temuan tentang mahasiswa Politeknik TEDC Bandung. Metode dan kodenya dapat dijalankan ulang pada data TEDC yang kolomnya setara.

## Ringkasan

- 4.424 mahasiswa, 35 kolom, tanpa nilai kosong dan tanpa duplikat.
- Status akhir: 2.209 Graduate (49,9%), 1.421 Dropout (32,1%), 794 Enrolled (17,9%).
- Penanda terkuat putus studi adalah jumlah mata kuliah yang lulus di dua semester pertama. Di semester 2, mahasiswa tanpa satu pun mata kuliah lulus berstatus Dropout pada 83,6% kasus.
- Menunggak biaya kuliah: 86,6% Dropout. Penerima beasiswa: 12,2% Dropout.
- Nilai rata-rata 0,00 adalah penanda "tidak ada mata kuliah lulus", bukan nilai ujian (718 mahasiswa di semester 1, 870 di semester 2).
- Model Dropout vs Graduate (3.630 mahasiswa, pipeline tanpa membuang baris): akurasi sekitar 90,5%, F1 kelas Dropout sekitar 0,87, ROC-AUC sekitar 0,955. Logistic Regression, SVM, dan Random Forest tidak berbeda bermakna.

Laporan lengkap (Bab 1 sampai 9) ada di folder `laporan/`.

## Struktur repository

```
.
├── README.md
├── requirements.txt
├── eda_dropout_mahasiswa.py   # skrip analisis (menghasilkan seluruh angka dan gambar)
├── data/
│   └── dataset.csv            # dataset mentah
├── gambar/                    # 12 grafik (dibuat oleh skrip)
├── hasil/                     # tabel statistik dan hasil model (dibuat oleh skrip)
└── laporan/
    └── Laporan_EDA.pdf        # laporan akhir
```

## Dataset

- **Nama:** Predict Students' Dropout and Academic Success
- **Sumber:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/697)
- **Penulis:** Realinho, V., Machado, J., Baptista, L., & Martins, M. V. (2022). [Predicting Student Dropout and Academic Success](https://doi.org/10.3390/data7110146). *Data*, 7(11), 146.
- **Lisensi:** CC BY 4.0 (cantumkan sumber bila dipakai ulang).
- **Versi yang dipakai:** 35 kolom. Dua kolom nilai masuk yang ada di versi UCI (`Previous qualification (grade)` dan `Admission grade`) tidak ada di file ini.

## Cara menjalankan

Butuh Python 3.10 atau lebih baru.

```bash
# 1. Salin repository
git clone https://github.com/<wssilvira>/<eda-data-akademik-mahasiswa>.git
cd <eda-data-akademik-mahasiswa>

# 2. (Opsional) buat lingkungan virtual
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Pasang library
pip install -r requirements.txt

# 4. Jalankan analisis dari folder utama repository
python eda_dropout_mahasiswa.py
```

Keluaran: 12 grafik di `gambar/`, serta `hasil_deskriptif.csv` dan `hasil_analisis.json` di `hasil/`. Seed acak tetap (`random_state=10`), jadi hasilnya dapat diulang.

## Isi analisis (sesuai bab laporan)

| Bab | Isi |
| --- | --- |
| 1 | Latar belakang, tipe masalah (klasifikasi), metrik |
| 2 | Sumber data, kamus data, kualitas data, kesesuaian dengan kebutuhan |
| 3 | Memuat dan memeriksa data |
| 4 | Nilai hilang: tidak ada NaN, tetapi ada nilai 0 struktural |
| 5 | Statistik deskriptif, skewness, kurtosis, histogram dan KDE |
| 6 | Transformasi (Yeo-Johnson), scaling, encoding, fitur baru |
| 7 | Visualisasi univariat, bivariat, dan korelasi Spearman |
| 8 | Pencilan (IQR dan Z-score) dan evaluasi pendekatan notebook awal |
| 9 | Temuan, keterbatasan, perbandingan model, rekomendasi |

## Catatan metodologi

Analisis ini berangkat dari notebook Kaggle *Predicting students dropout, academic success by using Machine Learning*. Hasil notebook (akurasi uji 92,6%) berhasil direplikasi, lalu diperbaiki karena tiga hal:

1. Pencilan dibuang dengan Z-score pada seluruh 35 kolom, termasuk kode kategori. Ini menghapus 887 baris (20,0%), termasuk semua mahasiswa internasional dan semua mahasiswa berkebutuhan khusus.
2. `StandardScaler` dijalankan sebelum data dibagi menjadi data latih dan uji (kebocoran informasi ringan).
3. Kode kategori (program studi, jalur masuk, dan lain-lain) diperlakukan sebagai angka biasa.

Pipeline perbaikan tidak membuang baris, men-*fit* scaler dan One-Hot hanya pada data latih, dan memakai pembagian terstratifikasi. Detailnya ada di Bab 8 dan Bab 9 laporan.

## Keterbatasan

- Data satu institusi di satu negara, tanpa kolom angkatan atau waktu, sehingga model tidak bisa diuji pada angkatan yang lebih baru.
- Fitur terkuat baru diketahui setelah semester 2, jadi peringatan dini muncul di akhir tahun pertama.
- Hasil berupa asosiasi, bukan hubungan sebab-akibat.
- Arti kode kategori tidak tersedia di file.

## Bila memakai data TEDC

1. Ekspor data dari sistem akademik **tanpa nama dan NIM** (ganti dengan ID acak).
2. Samakan nama kolom dengan dataset ini dan tambahkan kolom angkatan.
3. **Jangan unggah data mahasiswa asli ke repository publik.** Simpan di komputer lokal dan tambahkan ke `.gitignore`.

## Penulis

Nama: Silvira Nur Apriani
NIM : 26MA41D018
Mata kuliah: Data Science
Tahun: 2026
