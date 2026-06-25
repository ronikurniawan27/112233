# Auto EDA Analytics Dashboard
**Final Exam — SD-1306 Data Science Programming**
Dosen: Bakti Siregar, M.Sc.
Institut Teknologi Sains Bandung (ITSB)
Kota Deltamas Lot-A1 CBD, Jl. Ganesha Boulevard No.1, Pasirranji, Kec. Cikarang Pusat, Kabupaten Bekasi, Jawa Barat 17530.

---

## Deskripsi Proyek

Dashboard ini merupakan Intelligent Data Analytics Platform yang dikembangkan sebagai Mini Project UAS mata kuliah SD-1306 Data Science Programming. Dashboard tidak hanya menampilkan statistik dasar, tetapi berfungsi sebagai platform analitik cerdas yang mampu melakukan eksplorasi data otomatis (Automated EDA) serupa dengan tools profesional seperti Tableau dan Microsoft Power BI.

Sistem dibangun sepenuhnya secara mandiri menggunakan Python (Flask) untuk backend server dan HTML/CSS/JavaScript untuk antarmuka pengguna.

---

## Struktur Folder

```
auto_eda_project/
|
|-- app.py                   <- Backend utama Flask (semua logika server dan data)
|-- requirements.txt         <- Daftar library Python yang dibutuhkan
|-- README.md                <- Dokumentasi proyek ini
|
|-- templates/
|   `-- index.html           <- Halaman HTML utama dashboard (Jinja2 template)
|
|-- static/
|   |-- css/
|   |   `-- style.css        <- Semua styling dan tampilan visual dashboard
|   `-- js/
|       `-- script.js        <- Semua logika JavaScript (upload, render, navigasi)
|
|-- backend/                 <- Modul backend (akan diintegrasikan Meeting 15-16)
|   |-- data_loader.py
|   |-- preprocessing.py
|   |-- descriptive_stats.py
|   |-- categorical_analysis.py
|   |-- visualization.py
|   |-- time_series.py
|   |-- insight_generator.py
|   `-- export_report.py
|
|-- data/
|   |-- raw/                 <- Data mentah yang diupload
|   |-- processed/           <- Data setelah proses cleaning
|   `-- sample_dataset/      <- Dataset contoh untuk pengujian
|
|-- outputs/
|   |-- charts/              <- Output chart/visualisasi
|   |-- reports/             <- Output laporan PDF/HTML
|   `-- exported_files/      <- Output export Excel/CSV
|
|-- models/
|   `-- forecasting_model/   <- Model forecasting Time Series (Meeting 16)
|
|-- docs/
|   |-- project_report.docx
|   |-- presentation.pptx
|   `-- dashboard_screenshot/
|
`-- tests/
    |-- test_upload.py
    |-- test_statistics.py
    `-- test_visualization.py
```

---

## Cara Menjalankan

### 1. Install semua library yang dibutuhkan

```bash
pip install -r requirements.txt
```

### 2. Jalankan server Flask

```bash
python app.py
```

### 3. Buka di browser

```
http://localhost:5000
```

> Catatan: File index.html menggunakan Jinja2 template milik Flask. Tidak bisa dibuka langsung di browser tanpa menjalankan app.py terlebih dahulu.

---

## Penjelasan Tiap File

### app.py — Backend Flask

File Python utama yang menjalankan server web, memproses data, menghitung statistik, dan menghasilkan visualisasi. Semua logika backend ada di satu file ini untuk kemudahan Meeting 14.

| Fungsi / Route | Keterangan |
|----------------|-----------|
| `standardize_nulls()` | Mengubah nilai kosong (NA, null, -, dll) menjadi NaN standar |
| `remove_duplicates()` | Menghapus baris yang duplikat |
| `fix_dtypes()` | Mendeteksi dan mengkonversi tipe data secara otomatis |
| `impute_missing()` | Mengisi nilai kosong: median untuk numerik, modus untuk kategorik |
| `cap_outliers()` | Membatasi outlier menggunakan metode IQR (Q1 - 1.5*IQR sampai Q3 + 1.5*IQR) |
| `auto_clean()` | Pipeline gabungan 5 langkah cleaning di atas secara berurutan |
| `detect_types()` | Mendeteksi tipe kolom: numeric / categorical / datetime / boolean |
| `numeric_stats()` | Menghitung statistik deskriptif numerik lengkap |
| `categorical_stats()` | Menghitung statistik deskriptif kategorik |
| `make_histogram()` | Membuat chart Histogram |
| `make_boxplot()` | Membuat chart Boxplot |
| `make_density()` | Membuat chart Density Plot |
| `make_qqplot()` | Membuat chart QQ Plot |
| `make_violin()` | Membuat chart Violin Plot |
| `make_barchart()` | Membuat chart Bar Chart |
| `make_piechart()` | Membuat chart Pie Chart |
| `make_countplot()` | Membuat chart Count Plot |
| `make_pareto()` | Membuat chart Pareto Chart |
| `make_scatter()` | Membuat chart Scatter Plot |
| `make_heatmap()` | Membuat Correlation Heatmap |
| `make_pairplot()` | Membuat Pair Plot |
| `make_regression()` | Membuat Regression Plot |
| `make_bubble()` | Membuat Bubble Chart |
| `make_boxplot_by_cat()` | Membuat Boxplot per Kategori |
| `make_violin_by_cat()` | Membuat Violin Plot per Kategori |
| `make_grouped_bar()` | Membuat Grouped Bar Chart |
| `make_strip()` | Membuat Strip Plot |
| `/upload` (POST) | Endpoint menerima file dari browser, menjalankan cleaning dan statistik |
| `/visualize` (POST) | Endpoint menghasilkan semua visualisasi dari data yang sudah diupload |

---

### templates/index.html — Halaman HTML

Struktur halaman dashboard menggunakan Jinja2 template. Terdiri dari:

- Sidebar — navigasi menu kiri (Upload, Preview, Stats, Type Detection, Quality, Visualizations)
- Topbar — judul dashboard dan status data
- Section Upload — area drag and drop file + hasil ringkasan setelah upload
- Section Preview — tabel preview data (100 baris pertama)
- Section Stats — tabel statistik deskriptif numerik dan kategorik
- Section Types — deteksi dan ringkasan tipe kolom
- Section Quality — laporan kualitas data per kolom + log auto cleaning
- Section Visualizations — semua chart otomatis (Numerical, Categorical, Bivariate, Cat vs Num)

---

### static/css/style.css — Styling

Semua tampilan visual dashboard. Diorganisir per bagian dengan komentar:

| Bagian CSS | Keterangan |
|------------|-----------|
| `:root {}` | Variabel warna dan ukuran utama (ubah di sini untuk ganti tema) |
| `.sidebar` | Styling sidebar navigasi kiri |
| `.topbar` | Styling bar atas |
| `.upload-zone` | Area drag and drop file |
| `.kpi-card` | Card statistik ringkasan (total rows, columns, missing cells, dll) |
| `.table-wrapper` | Tabel data preview dan statistik |
| `.stats-card` | Card statistik deskriptif |
| `.type-grid` | Grid deteksi tipe kolom |
| `.viz-card` | Card visualisasi chart |
| `.viz-grid` | Layout grid chart visualisasi |
| `@media` | Responsive untuk layar kecil |

---

### static/js/script.js — JavaScript

Semua logika interaktif frontend. Diorganisir per bagian dengan komentar:

| Fungsi | Keterangan |
|--------|-----------|
| `handleFile()`, `handleDrop()` | Upload file ke backend Flask via FormData |
| `renderDashboard()` | Render KPI cards, file info, quality bar setelah upload |
| `renderPreview()` | Render tabel preview data dengan tipe kolom |
| `renderStats()` | Render tabel statistik numerik dan kategorik |
| `renderTypes()` | Render kartu deteksi tipe kolom |
| `renderQuality()` | Render laporan kualitas per kolom dan log cleaning |
| `loadVisualizations()` | Memanggil endpoint /visualize dan render semua chart |
| `renderVisualizations()` | Menyusun HTML chart dari data base64 yang diterima |
| `imgCard()` | Membuat elemen card chart dari data gambar base64 |
| `showSection()` | Navigasi antar section/halaman |
| `showLoading()`, `hideLoading()` | Overlay loading saat proses berjalan |

---

## Library yang Digunakan

| Library | Versi Minimum | Kegunaan |
|---------|--------------|---------|
| Flask | 2.3.0 | Web framework Python untuk server backend |
| Pandas | 2.0.0 | Manipulasi dan analisis data tabular |
| NumPy | 1.24.0 | Komputasi numerik dan array |
| SciPy | 1.11.0 | Uji statistik normalitas dan regresi |
| Matplotlib | 3.7.0 | Library dasar pembuatan chart/visualisasi |
| Seaborn | 0.12.0 | Visualisasi statistik (heatmap, dll) |
| OpenPyXL | 3.1.0 | Membaca dan menulis file Excel (.xlsx) |
| xlrd | 2.0.1 | Membaca file Excel format lama (.xls) |

---

## Fitur yang Sudah Selesai (Meeting 14)

**1. Data Management**
- Upload file Excel (.xlsx / .xls), CSV (.csv), Text (.txt)
- Automatic data reading dengan deteksi separator otomatis untuk file TXT
- Automatic data type detection: numeric, categorical, datetime, boolean
- Data preview 100 baris pertama dengan informasi tipe kolom

**2. Auto Data Cleaning Pipeline**
- Standardisasi nilai null (NA, N/A, null, none, -, -- diubah jadi NaN)
- Penghapusan baris duplikat
- Konversi tipe data otomatis (string angka ke numeric, string tanggal ke datetime)
- Imputasi nilai kosong: median untuk kolom numerik, modus untuk kolom kategorik
- Pembatasan outlier menggunakan metode IQR

**3. Advanced Descriptive Statistics — Numerical Variables**
- Mean, Median, Minimum, Maximum
- Standard Deviation, Variance
- Mode
- Skewness, Kurtosis
- Missing Value Count dan Missing Value Percentage (%)
- Normal Distribution Test (Normal / Not Normal berdasarkan skewness dan kurtosis)
- Number of Outliers (metode IQR)

**4. Advanced Descriptive Statistics — Categorical Variables**
- Unique Categories
- Mode
- Mode Frequency
- Mode Percentage (%)
- Missing Value Count
- Missing Value Percentage (%)

**5. Automated Visualization Analytics**

Numerical Visualization (per kolom numerik, max 6 kolom):
- Histogram
- Boxplot
- Density Plot
- QQ Plot
- Violin Plot

Categorical Visualization (per kolom kategorik, max 4 kolom):
- Bar Chart
- Pie Chart
- Count Plot
- Pareto Chart

Bivariate dan Multivariate Analysis:
- Scatter Plot
- Correlation Heatmap
- Pair Plot
- Regression Plot
- Bubble Chart

Categorical vs Numerical Analysis:
- Boxplot by Category
- Violin Plot by Category
- Grouped Bar Chart
- Strip Plot

**6. Data Quality Report**
- Laporan kualitas per kolom: tipe, jumlah data, missing count dan persentase, unique values
- Log hasil auto cleaning yang ditampilkan di dashboard
- Quality score keseluruhan dataset (%)

**7. HTML UI Dashboard Layout**
- Sidebar navigasi dengan 6 section
- KPI cards ringkasan dataset
- Tabel data preview interaktif
- Tabel statistik deskriptif numerik dan kategorik
- Grid deteksi tipe kolom
- Laporan kualitas data
- Grid visualisasi chart otomatis

---

## Roadmap Pengembangan

**Meeting 15 — Advanced Analytics & Visualization**
- Advanced descriptive statistics (akan dipindah ke modul backend/)
- Peningkatan visualisasi dan interaktivitas
- Correlation dan multivariate analysis yang lebih lengkap
- Categorical vs numerical analysis lebih mendalam
- Initial intelligent insight generation

**Meeting 16 — Final Integration & Reporting System**
- Time Series auto-detection dan analytics (Trend Line, Moving Average, Rolling Mean)
- Intelligent insight interpretation otomatis
- Reporting dan export: Download PDF, Download HTML Dashboard, Export Excel/CSV
- Final dashboard refinement dan optimasi performa

---

## Informasi Kelompok

| Nama | NIM |
|------|-----|
| ... | ... |
| ... | ... |
| ... | ... |
| ... | ... |
| ... | ... |

---

*Auto EDA Analytics — SD-1306 Data Science Programming — ITSB*
