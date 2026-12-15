# Peramalan Harga Tomat Harian di Kota Surabaya: Perbandingan ARIMA, ETS, dan XGBoost

Proyek analisis deret waktu untuk membandingkan kinerja tiga model peramalan, yaitu ARIMA sebagai *baseline*, ETS, dan XGBoost, pada data harga harian tomat di Kota Surabaya periode 1 Januari 2023 hingga 31 Agustus 2026.

## Daftar Isi

- [Deskripsi Proyek](#deskripsi-proyek)
- [Tujuan Analisis](#tujuan-analisis)
- [Data](#data)
- [Metode Analisis](#metode-analisis)
- [Alur Pengerjaan](#alur-pengerjaan)
- [Tools dan Library](#tools-dan-library)
- [Ringkasan Hasil](#ringkasan-hasil)
- [Struktur Direktori](#struktur-direktori)
- [Cara Menjalankan](#cara-menjalankan)
- [Kesimpulan](#kesimpulan)
- [Daftar Pustaka](#daftar-pustaka)

## Deskripsi Proyek

Harga komoditas pangan di tingkat pasar dapat berubah dari hari ke hari. Peramalan jangka pendek membantu pedagang dan konsumen dalam merencanakan pembelian dan persediaan. Proyek ini memulai analisis dari 71 komoditas yang dicatat di situs resmi Pasar Surya Surabaya, menyeleksi satu komoditas berdasarkan kelayakan data dan volatilitas harga, kemudian membandingkan beberapa model peramalan pada komoditas terpilih, yaitu tomat.

## Tujuan Analisis

1. Menyeleksi komoditas yang datanya layak dianalisis, lalu memilih satu komoditas untuk pemodelan berdasarkan volatilitas harga.
2. Menyiapkan deret waktu harian yang lengkap dan terdokumentasi, termasuk penanganan data hilang.
3. Membandingkan kinerja ARIMA (*baseline*), ETS, dan XGBoost dalam meramalkan harga tomat harian dengan horizon 7 hari, menggunakan MAE, RMSE, MAPE, dan MASE.

## Data

**Sumber.** Data harga bersumber dari situs resmi Pasar Surya Surabaya, halaman *Indeks Harga Bahan Pokok Penting* (Perusahaan Daerah Pasar Surya, n.d.). Skrip pengambilan data dari situs tersebut tidak termasuk dalam repository ini.

**Berkas data mentah:** `data/harga_komoditas.csv`

| Kolom | Keterangan |
|---|---|
| `tanggal` | Tanggal pencatatan harga (harian) |
| `komoditas` | Nama komoditas |
| `satuan` | Satuan harga (misalnya Kg) |
| `harga` | Harga dalam rupiah per satuan |

**Cakupan data mentah**

| Aspek | Nilai |
|---|---|
| Jumlah baris | 85.336 |
| Jumlah komoditas | 71 |
| Periode | 1 Januari 2023 – 31 Agustus 2026 (44 bulan) |
| Duplikat tanggal-komoditas | 0 |
| Nilai kosong | 0 |

**Komoditas terpilih: tomat.** Seleksi dilakukan secara bertahap pada `notebooks/data_exploration.ipynb`:

| Tahap | Jumlah komoditas |
|---|---|
| Seluruh komoditas | 71 |
| Setelah 22 komoditas dikecualikan (daftar pengecualian ditetapkan di notebook) | 49 |
| Lolos gerbang kelayakan | 31 |
| Lolos kriteria kelayakan data (K1–K3) | 31 |
| Bersih dari dugaan salah catat | 31 |
| Terpilih (volatilitas tertinggi) | 1 |

Kriteria gerbang kelayakan adalah kelengkapan harian minimal 90%, panjang deret minimal 36 bulan, satu satuan, masih tercatat pada bulan terakhir, dan harga tidak konstan. Volatilitas diukur dari simpangan baku perubahan harga rata-rata bulanan. Tomat berada di peringkat pertama dengan volatilitas 26,04%, sekitar 1,95 kali komoditas peringkat kedua (Buncis).

**Deret tomat yang dianalisis:** 1.339 hari (1 Januari 2023 – 31 Agustus 2026), satuan Rp/kg, dengan rata-rata Rp11.960, minimum Rp5.000, dan maksimum Rp29.143. Dari 1.339 hari tersebut, 4 hari tidak tercatat di data mentah dan diisi dengan interpolasi linear berbasis waktu (31 Maret 2025, serta 28–30 April 2026). Hari hasil imputasi ditandai dan tidak dihitung dalam metrik evaluasi.

## Metode Analisis

| Komponen | Metode |
|---|---|
| Deteksi anomali | Lonjakan pendek (maksimal 3 hari) yang rasio harganya terhadap median bergulir 15 hari di bawah 0,5 atau di atas 2,0 ditandai tanpa dihapus |
| Dekomposisi | STL, dengan periode mingguan (7) dan tahunan (365) |
| Uji stasioneritas | *Augmented Dickey-Fuller* (ADF) dan KPSS, serta ACF dan PACF pada selisih orde-1 (Hyndman & Athanasopoulos, 2021) |
| ARIMA | Model *baseline* ARIMA(0,1,[2,3]), dengan metodologi Box-Jenkins (Box et al., 2015) |
| ETS | ETS(M,Ad,N): galat multiplikatif, tren aditif teredam, tanpa musiman (Hyndman & Athanasopoulos, 2021) |
| XGBoost | Regresi pohon *gradient boosting* (Chen & Guestrin, 2016) |
| Diagnostik residual | Uji Ljung-Box (Box et al., 2015) |
| Metrik evaluasi | MAE, RMSE, MAPE, dan MASE (Hyndman & Koehler, 2006) |

**Pembagian data (kronologis, 70/15/15)**

| Bagian | Periode | Jumlah hari |
|---|---|---|
| Latih | 1 Jan 2023 – 25 Jul 2025 | 937 |
| Validasi | 26 Jul 2025 – 11 Feb 2026 | 201 |
| Uji | 12 Feb 2026 – 31 Agu 2026 | 201 |

**Pemilihan model**

- **ARIMA:** orde dibandingkan berdasarkan AIC, BIC, dan uji Ljung-Box pada residual. Dipilih ARIMA(0,1,[2,3]) dengan AIC 14.769,4, dua parameter MA yang signifikan, dan residual yang memenuhi kriteria *white noise*.
- **ETS:** enam konfigurasi (kombinasi galat aditif/multiplikatif dan tren tanpa/aditif/aditif teredam) dibandingkan berdasarkan AIC terkecil pada data latih. ETS(M,Ad,N) memiliki AIC terkecil (14.710,8).
- **XGBoost:** dibangun satu model untuk setiap horizon 1–7 hari dengan target perubahan harga `y(t+h) − y(t)`. Fitur berupa selisih terhadap 1, 2, 3, 7, 14, dan 30 hari sebelumnya, posisi relatif terhadap rata-rata bergulir 7, 30, dan 90 hari, volatilitas 7 dan 30 hari, serta hari dan bulan target. Hiperparameter dipilih dengan *grid search* dalam dua babak menggunakan validasi silang deret waktu (3 lipatan × 30 hari) berdasarkan MAE terkecil.

Hiperparameter akhir XGBoost:

| Parameter | Nilai |
|---|---|
| `max_depth` | 1 |
| `learning_rate` | 0,003 |
| `n_estimators` | 50 |
| `min_child_weight` | 5 |
| `reg_lambda` | 1 |
| `subsample` | 0,8 |
| `colsample_bytree` | 0,8 |
| `random_state` | 42 |

**Protokol evaluasi akhir.** Konfigurasi ketiga model dibekukan sebelum hasil uji dilihat. Model dilatih pada gabungan data latih dan validasi (1.138 hari), lalu meramalkan data uji secara bergulir per blok 7 hari. Pada ARIMA dan ETS, parameter dikunci dari data latih dan data aktual ditambahkan setelah setiap blok tanpa estimasi ulang parameter. Evaluasi dilakukan pada 198 dari 201 hari uji, karena 3 hari hasil imputasi dikeluarkan. MASE dihitung sebagai MAE dibagi rata-rata selisih absolut satu langkah pada data latih; nilai di bawah 1 berarti lebih baik daripada peramalan naif satu langkah tersebut.

## Alur Pengerjaan

1. **Eksplorasi data** (`data_exploration.ipynb`): profil kelengkapan, deteksi anomali, seleksi komoditas, dan penyimpanan deret tomat ke `data/processed/tomat_harian.csv`.
2. **Prapemrosesan** (`data_preprocessing.ipynb`): pemeriksaan struktur dan frekuensi, imputasi 4 hari yang hilang, pembagian data latih/validasi/uji, dan penyimpanan hasil ke `data/processed/`.
3. **Analisis deret waktu dan pemodelan** (`time_series_analysis.ipynb`): dekomposisi STL, uji stasioneritas, pemilihan dan penyetelan model, validasi, lalu evaluasi akhir pada data uji dan penyimpanan hasil ke `reports/`.

## Tools dan Library

- Python 3.11, Jupyter Notebook
- `pandas` dan `numpy` untuk pengolahan data
- `matplotlib` untuk visualisasi
- `statsmodels` untuk STL, uji ADF/KPSS, ACF/PACF, ARIMA, ETS, dan uji Ljung-Box
- `xgboost` untuk model XGBoost
- `scikit-learn` (diimpor pada notebook pemodelan)

Repository ini belum memuat berkas `requirements.txt`, sehingga versi *library* tidak dicantumkan.

## Ringkasan Hasil

Hasil evaluasi pada data uji dengan horizon 7 hari (`reports/tables/hasil_uji_final.csv`):

| Model | MAE (Rp/kg) | RMSE (Rp/kg) | MAPE (%) | MASE | MAE terhadap ARIMA |
|---|---:|---:|---:|---:|---:|
| ARIMA(0,1,[2,3]) (*baseline*) | 294,03 | 414,61 | 2,55 | 0,95 | – |
| ETS(M,Ad,N) | 305,06 | 429,06 | 2,64 | 0,99 | +3,75% |
| XGBoost | 289,11 | 413,57 | 2,50 | 0,93 | −1,67% |

Temuan utama:

- Ketiga model menghasilkan galat yang hampir sama. XGBoost memiliki angka galat terendah, tetapi selisih MAE terhadap ARIMA hanya 1,67%.
- Perbedaan tersebut tidak konsisten antarblok. Dari 29 blok peramalan 7 hari, ARIMA paling akurat pada 11 blok, XGBoost pada 10 blok, dan ETS pada 8 blok. Selisih MAE rata-rata XGBoost terhadap ARIMA adalah −4,4 dengan galat baku 4,2.
- Hasil dekomposisi STL tidak menunjukkan pola musiman mingguan maupun tahunan yang konsisten, sehingga ARIMA nonmusiman dipakai sebagai *baseline*.

## Struktur Direktori

```text
tomato-forecasting-analysis/
├── data/
│   ├── harga_komoditas.csv            # Data mentah seluruh komoditas
│   └── processed/
│       ├── tomat_harian.csv           # Deret tomat hasil seleksi
│       ├── tomat_harian_bersih.csv    # Deret harian lengkap (setelah imputasi)
│       ├── tomat_train.csv            # Data latih
│       ├── tomat_val.csv              # Data validasi
│       ├── tomat_test.csv             # Data uji
│       └── prediksi_uji_final.csv     # Prediksi ketiga model pada data uji
├── notebooks/
│   ├── data_exploration.ipynb         # Eksplorasi dan seleksi komoditas
│   ├── data_preprocessing.ipynb       # Prapemrosesan dan pembagian data
│   └── time_series_analysis.ipynb     # Pemodelan dan evaluasi
├── reports/
│   ├── figures/                       # Grafik hasil analisis
│   ├── tables/                        # Tabel hasil seleksi dan evaluasi
│   └── poster/                        # Draf poster
└── .gitignore
```

## Cara Menjalankan

1. Kloning repository dan buat lingkungan Python:

   ```bash
   git clone <url-repository>
   cd tomato-forecasting-analysis
   python -m venv .venv
   source .venv/bin/activate          # Windows: .venv\Scripts\activate
   pip install pandas numpy matplotlib statsmodels scikit-learn xgboost jupyter
   ```

2. Jalankan notebook secara berurutan dari folder `notebooks/` (jalur berkas pada notebook bersifat relatif terhadap folder tersebut):

   ```bash
   cd notebooks
   jupyter notebook
   ```

   Urutan: `data_exploration.ipynb` → `data_preprocessing.ipynb` → `time_series_analysis.ipynb`.

## Kesimpulan

Pada deret harga tomat harian di Surabaya, tidak ada model yang unggul secara meyakinkan di antara ARIMA(0,1,[2,3]), ETS(M,Ad,N), dan XGBoost. Selisih akurasi antarmodel kecil dan tidak konsisten antarblok uji, sehingga ARIMA yang sederhana sudah memadai sebagai *baseline*. Hasil ini terbatas pada satu komoditas, satu kota, horizon peramalan 7 hari, dan satu periode uji (201 hari, 29 blok), sehingga tidak dapat digeneralisasi ke komoditas atau horizon lain.

## Daftar Pustaka

Box, G. E. P., Jenkins, G. M., Reinsel, G. C., & Ljung, G. M. (2015). *Time series analysis: Forecasting and control* (5th ed.). John Wiley & Sons.

Chen, T., & Guestrin, C. (2016). XGBoost: A scalable tree boosting system. In *Proceedings of the 22nd ACM SIGKDD International Conference on Knowledge Discovery and Data Mining* (pp. 785–794). Association for Computing Machinery. https://doi.org/10.1145/2939672.2939785

Hyndman, R. J., & Athanasopoulos, G. (2021). *Forecasting: Principles and practice* (3rd ed.). OTexts. https://otexts.com/fpp3/

Hyndman, R. J., & Koehler, A. B. (2006). Another look at measures of forecast accuracy. *International Journal of Forecasting, 22*(4), 679–688. https://doi.org/10.1016/j.ijforecast.2006.03.001

Perusahaan Daerah Pasar Surya. (n.d.). *Indeks harga bahan pokok penting*. https://pasarsurya.surabaya.go.id/index.php/harga-bahan-bahan-pokok/

---

<p align="center">Analisis Deret Waktu | Data Harian Bahan Pokok Surabaya | Eris Alfionita (24083010032)</p>
