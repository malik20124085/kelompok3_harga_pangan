# 🌶️ ChiliForecast

<a target="_blank" href="https://cookiecutter-data-science.drivendata.org/">
    <img src="https://img.shields.io/badge/CCDS-Project%20template-328F97?logo=cookiecutter" />'
</a>

## 👥 Team Member

| No | NIM | Nama | Role |
|--:|:---------|:--------------------|:------------------|
| 1 | 20124081 | Aldi Riyan Agustin | Software Engineer 2 |
| 2 | 20124085 | Malik Nur Khaerudin | PM & UI/UX Designer |
| 3 | 20124116 | Damia Hasna Difa | Data Analyst 1 |
| 4 | 20124091 | Vina Aulia Melianti | Data Analyst 2 |
| 5 | 20124093 | Najwa Annisa Putri | Software Engineer 1 |
| 6 | 20124077 | Sahmi Padilaturohmah | Data Analyst 3 |


## 📖 Deskripsi

**ChiliForecast** merupakan aplikasi berbasis **Streamlit** yang dikembangkan untuk menganalisis dan memprediksi harga **Cabai Rawit Merah di Provinsi Jawa Barat** menggunakan algoritma **Random Forest Regressor**.

Aplikasi ini menyajikan dashboard interaktif yang memudahkan pengguna untuk melihat perkembangan harga historis, melakukan eksplorasi data, memperoleh prediksi harga beberapa hari ke depan, serta memahami performa model machine learning yang digunakan.

---

## ✨ Fitur Utama

- 📊 Dashboard ringkasan harga Cabai Rawit Merah.
- 📈 Visualisasi tren harga historis.
- 🔍 Exploratory Data Analysis (EDA).
- 🔮 Prediksi harga hingga 30 hari ke depan.
- 🤖 Informasi performa model Machine Learning.
- 📉 Visualisasi feature importance dan evaluasi model.

---

## 📂 Dataset

Dataset yang digunakan merupakan data historis **harga Cabai Rawit Merah di Provinsi Jawa Barat**.

Struktur dataset terdiri dari:

- **data/raw/** → dataset asli hasil pengumpulan data.
- **data/processed/** → dataset yang telah melalui proses cleaning, interpolasi, dan siap digunakan untuk proses machine learning.

Dataset utama memiliki dua atribut utama:

- **Tanggal**
- **Harga**

---

## 🧹 Data Preparation

Sebelum digunakan pada proses machine learning, data melalui beberapa tahapan preprocessing, yaitu:

- Data Cleaning
- Missing Value Handling
- Interpolasi data
- Feature Engineering
- Pembuatan fitur time series

Hasil preprocessing kemudian digunakan sebagai input dalam proses pelatihan model.

---

## 📊 Exploratory Data Analysis

Aplikasi menyediakan halaman EDA yang menampilkan berbagai analisis data, meliputi:

- Statistik deskriptif harga
- Tren harga harian
- Moving Average
- Volatilitas harga
- Distribusi harga
- Korelasi antar fitur
- Insight pola perubahan harga

Visualisasi interaktif membantu pengguna memahami karakteristik data sebelum proses prediksi dilakukan.

---

## 🤖 Machine Learning

ChiliForecast menggunakan algoritma **Random Forest Regressor** sebagai model utama prediksi.

Model dibangun menggunakan berbagai fitur berbasis time series, seperti:

- Lag Features
- Moving Average
- Rolling Standard Deviation
- Calendar Features

Model yang telah dilatih disimpan dalam format **`.pkl`** sehingga dapat langsung digunakan oleh aplikasi tanpa proses training ulang.

---

## 💻 Halaman Aplikasi

| Halaman | Deskripsi |
|----------|-----------|
| Dashboard | Menampilkan ringkasan data, grafik historis, dan informasi harga terbaru. |
| EDA | Menampilkan analisis eksploratif dan visualisasi data. |
| Prediksi | Menampilkan hasil prediksi harga beserta tren perubahannya. |
| Tentang Model | Menampilkan informasi model, evaluasi, dan feature importance. |

---

## 🚀 Cara Menjalankan Aplikasi

Clone repository

```bash
git clone https://github.com/malik20124085/kelompok3-harga-pangan.git
```
<<<<<<< Updated upstream
├── LICENSE            <- Open-source license if one is chosen
├── Makefile           <- Makefile with convenience commands like `make data` or `make train`
├── README.md          <- The top-level README for developers using this project.
├── data
│   ├── external       <- Data from third party sources.
│   ├── interim        <- Intermediate data that has been transformed.
│   ├── processed      <- The final, canonical data sets for modeling.
│   └── raw            <- The original, immutable data dump.
│
├── docs               <- A default mkdocs project; see www.mkdocs.org for details
│
├── models             <- Trained and serialized models, model predictions, or model summaries
│
├── notebooks          <- Jupyter notebooks. Naming convention is a number (for ordering),
│                         the creator's initials, and a short `-` delimited description, e.g.
│                         `1.0-jqp-initial-data-exploration`.
│
├── pyproject.toml     <- Project configuration file with package metadata for 
│                         kelompok3_harga_pangan and configuration for tools like black
│
├── references         <- Data dictionaries, manuals, and all other explanatory materials.
│
├── reports            <- Generated analysis as HTML, PDF, LaTeX, etc.
│   └── figures        <- Generated graphics and figures to be used in reporting
│
├── requirements.txt   <- The requirements file for reproducing the analysis environment, e.g.
│                         generated with `pip freeze > requirements.txt`
│
├── setup.cfg          <- Configuration file for flake8
│
└── kelompok3_harga_pangan   <- Source code for use in this project.
    │
    ├── __init__.py             <- Makes kelompok3_harga_pangan a Python module
    │
    ├── config.py               <- Store useful variables and configuration
    │
    ├── dataset.py              <- Scripts to download or generate data
    │
    ├── features.py             <- Code to create features for modeling
    │
    ├── modeling                
    │   ├── __init__.py 
    │   ├── predict.py          <- Code to run model inference with trained models          
    │   └── train.py            <- Code to train models
    │
    └── plots.py                <- Code to create visualizations
```

--------

=======

Masuk ke folder project

```bash
cd kelompok3-harga-pangan
```

Install dependency

```bash
pip install -r requirements.txt
```

Jalankan aplikasi

```bash
streamlit run app.py
```

---

## 🛠️ Teknologi

| Teknologi | Kegunaan |
|------------|----------|
| Python | Bahasa pemrograman |
| Streamlit | Framework aplikasi web |
| Pandas | Pengolahan data |
| NumPy | Komputasi numerik |
| Scikit-learn | Machine Learning |
| XGBoost | Model pembanding |
| Altair | Visualisasi interaktif |
| Matplotlib | Visualisasi data |
| Joblib | Penyimpanan model |

---

## 📁 Struktur Project

```text
kelompok3-harga-pangan/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── docs/
├── models/
├── notebooks/
│
├── kelompok3_harga_pangan/
│   ├── pages/
│   │   ├── 1_Dashboard.py
│   │   ├── 2_EDA.py
│   │   ├── 3_Prediksi.py
│   │   └── 4_Tentang_Model.py
│   │
│   ├── preprocessing.py
│   ├── training.py
│   ├── predict.py
│   └── cek_data.py
│
├── app.py
├── requirements.txt
└── README.md
```

---

## 📄 Lisensi

Project ini dikembangkan sebagai tugas mata kuliah **Machine Learning** dan menggunakan lisensi **MIT**.
>>>>>>> Stashed changes
