
# Supermarket Sales Analysis & Modeling Strategy

Proyek ini bertujuan untuk melakukan analisis mendalam terhadap data transaksi supermarket untuk memahami perilaku pelanggan, tren penjualan, dan menyusun strategi pemodelan prediktif untuk optimalisasi bisnis.

## Deskripsi Proyek

Proyek ini mencakup seluruh alur kerja data, mulai dari pembersihan data, eksplorasi (EDA), hingga perancangan strategi model machine learning. Dataset yang dianalisis terdiri dari 1.000 catatan transaksi yang diambil dari Kaggle.

### Struktur Repositori:

* `SuperMarket Analysis.csv`: Dataset utama proyek.
* `SF-7_Konstruksi&Dokumentasi.ipynb`: Dokumentasi teknis mengenai konstruksi data, pembersihan, transformasi, dan visualisasi.
* `SF-8_StrategiPerancanganModel.ipynb`: Strategi perancangan fitur dan peta jalan pemodelan machine learning.

## Analisis Data (EDA & Preprocessing)

Tahap pengolahan data dilakukan secara sistematis untuk memastikan kualitas model:

1. **Pembersihan Data**
2. **Feature Engineering & Transformasi**:
* **Encoding**: Variabel kategorikal seperti `Branch`, `City`, dan `Payment` dikonversi menjadi format numerik menggunakan *dummy variables*.
* **Pelabelan Penjualan**: Mengategorikan transaksi ke dalam tingkat *Low*, *Medium*, dan *High* berdasarkan kuartil penjualan.
* **Ekstraksi Waktu**: Mengonversi kolom `Date` menjadi nama bulan dan kolom `Time` ke dalam kategori waktu (Pagi, Siang, Sore, Malam).
3. **Visulisasi Insight**



## Strategi Pemodelan

Strategi pemodelan dirancang untuk memberikan wawasan prediktif dengan metrik evaluasi sebagai berikut:

* **Model Regresi**: Digunakan untuk memprediksi nilai kontinu seperti `Sales` atau `gross income`.
* **Metrik Evaluasi**: **-squared ()** untuk mengukur sejauh mana varians data dapat dijelaskan oleh model, dan **Mean Absolute Error (MAE)** untuk mengukur besarnya kesalahan prediksi rata-rata.


* **Model Klasifikasi**: Dirancang untuk memprediksi kepuasan pelanggan atau kategori penjualan.
* **Metrik Evaluasi**: *Accuracy* dan *F1-score*.


* **Validasi**: Menggunakan metode *cross-validation* untuk memastikan stabilitas dan generalisasi model.

## Teknologi yang Digunakan

* **Python**: Bahasa pemrograman utama.
* **Pandas & NumPy**: Manipulasi dan analisis data numerik.
* **Matplotlib & Seaborn**: Visualisasi data statistik.
* **Jupyter Notebook**: Lingkungan pengembangan eksperimen.

## Cara Menjalankan

1. Clone repositori ini.
2. Instal pustaka yang diperlukan: `pip install pandas numpy matplotlib seaborn`.
3. Jalankan `SF-7_Konstruksi&Dokumentasi.ipynb` untuk melihat proses pembersihan dan visualisasi data.
4. Jalankan `SF-8_StrategiPerancanganModel.ipynb` untuk meninjau strategi perancangan model yang diusulkan.

**Sumber Data:** Supermarket Sales Dataset.
