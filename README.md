# IDS-dengan-Machine-Learning
# Implementasi Ulang : Understanding Intrusion Detection (NSL-KDD)

Implementasi ulang notebook Kaggle [Understanding Intrusion Detection](https://www.kaggle.com/code/anirudh257/understanding-intrusion-detection) (anirudh257) untuk klasifikasi serangan jaringan pada dataset NSL-KDD ke dalam 5 kelas : `normal`, `dos`, `probe`, `r2l`, `u2r`.

Eksperimen dijalankan pada **subset berstrata** : 17.000 baris latih dan 5.000 baris uji. Ukurannya bisa diubah lewat `N_TRAIN` dan `N_TEST` di sel konfigurasi notebook.

## Isi repositori

```
.
├── IDS dengan ML.ipynb   # notebook utama (sudah berisi output)
└── README.md
```

Notebook membaca CSV dari folder yang sama dengan notebook (`DATA_DIR = '.'`).

## Cara menjalankan

**Google Colab**
1. Upload `IDS dengan ML.ipynb` ke Colab (atau buka dari GitHub).
2. Atur Runtime Type : Python 3, Hardware accelerator : T4 GPU, Runtime version : Latest
3. Jalankan sel dari atas. Jika `Train_data.csv` dan `test_data.csv` belum ada, Colab akan meminta Anda meng-upload keduanya.

**Lokal**
```bash
pip install -r requirements.txt
jupyter notebook IDS dengan ML.ipynb
```
Seluruh notebook berjalan sekitar 5-6 menit; bagian terlama adalah MLP (1 sampai 2 menit).

## Alur

1. Memuat data dan mengambil subset berstrata (`random_state=42`; kelas langka `u2r` diambil minimal 50 baris pada data latih).
2. Encoding fitur kategorikal dan label.
3. Feature selection tiga tahap : standar deviasi, ensemble feature importance (AdaBoost, Random Forest, Extra Trees, Gradient Boosting), dan korelasi. Fitur berkurang dari 40 menjadi 20.
4. PemodelanF : Linear Regression (baseline, skor R²), AdaBoost, Random Forest, Extra Trees, Gradient Boosting, MLP.
5. Evaluasi  akurasi, recall per kelas, F1 makro, confusion matrix, waktu latih, dan perbandingan dengan notebook asli.

## Hasil ringkas (akurasi pada data uji subset, %)

| Model | 40 fitur | 31 fitur | 20 fitur (final) |
|---|---|---|---|
| Linear Regression (R²) | 36,22 | - | 30,68 |
| AdaBoost | 75,64 | 76,58 | 76,84 |
| Random Forest | 76,36 | 73,64 | 75,82 |
| Extra Trees | 75,70 | 75,64 | 75,42 |
| Gradient Boosting | 76,42 | 74,74 | 76,58 |
| MLP | - | - | 70,94 |

Catatan penting : akurasi sekitar 77% menyembunyikan kegagalan pada kelas langka. Recall kelas `r2l` hanya 0 sampai 5% dan `u2r` 0 sampai 2,3% pada semua model. Pembahasan lengkap ada di laporan.

## Perubahan dari kode asli

- Parameter usang diganti (`base_estimator` ke `estimator`, `max_features='auto'` ke `'sqrt'`, `loss='deviance'` ke `'log_loss'`).
- `LabelEncoder` di-fit pada data latih lalu dipakai untuk data uji.
- `Series.ravel()` diganti `.values.ravel()`; skor dicetak dalam persen.
- Ditambahkan subset berstrata, `random_state=42`, waktu latih, confusion matrix, dan classification report.

## Referensi

- anirudh257, [Understanding Intrusion Detection](https://www.kaggle.com/code/anirudh257/understanding-intrusion-detection), Kaggle.
