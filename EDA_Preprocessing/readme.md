# SkillMatch AI — EDA, Data Cleaning & Preprocessing

**Capstone Project · ID Tim: PJK-GM002**  
**Tema:** AI for Smart Recommendation Systems  
**Repositori:** [`skillmatch-ml`](https://github.com/pijak-skillmatch/skillmatch-ml)   
**Organisasi:** [pijak-skillmatch](https://github.com/pijak-skillmatch)

---

## Deskripsi

Notebook ini mengerjakan tahap awal pipeline Machine Learning untuk sistem **SkillMatch AI** — sebuah sistem rekomendasi karir berbasis AI yang merekomendasikan career path paling cocok berdasarkan skill yang dimiliki user.

Tiga tahap yang dikerjakan di notebook ini:

1. **Exploratory Data Analysis (EDA)** : memahami distribusi, pola, dan karakteristik dataset sebelum modeling
2. **Data Cleaning** : memastikan data bebas dari noise, inkonsistensi, dan nilai yang hilang
3. **Preprocessing & Feature Engineering** : mengubah data mentah menjadi representasi numerik yang siap digunakan model ML

Output dari notebook ini menjadi input langsung untuk tahap Model Training.

---

## 📁 Lokasi di Repository

```
skillmatch-ml/
├── EDA_Preprocessing/
│   ├── README.md                              ← file ini
|   ├── SkillMatch_AI_EDA_Preprocessing.ipynb  ← notebook utama
|   └── outputs/
|       ├── dataset_clean.csv          ← Dataset bersih (4.999 rows, 7 kolom)
|       ├── tfidf_matrix.npz           ← TF-IDF matrix (sparse)
|       ├── X_train.npz                ← Feature matrix training
|       ├── X_test.npz                 ← Feature matrix testing
|       ├── y_train.npy                ← Label training (integer encoded)
|       ├── y_test.npy                 ← Label testing (integer encoded)
|       ├── tfidf_vectorizer.pkl       ← TF-IDF Vectorizer (fitted)
|       ├── label_encoder.pkl          ← Label Encoder (fitted)
|       ├── career_mapping.json        ← Mapping integer → nama career
|       ├── skills_inventory.csv       ← Semua skill unik + frekuensi
|       ├── unique_skills.json         ← List skill unik (untuk UI dropdown frontend)
|       └── dataset_report.json        ← Ringkasan statistik pipeline    
```

---

## 🗂️ Dataset

**Sumber:** [Career Path Recommendations Dataset — Kaggle](https://www.kaggle.com/datasets/ahsanneural/career-path-recommendations-dataset/data)  
**File:** `career_dataset_large.xlsx`

| Atribut | Nilai |
|---|---|
| Total baris | 5.000 |
| Total kolom | 6 |
| Tipe data | 5 object, 1 int64 |

### Kolom Dataset

| Kolom | Tipe | Deskripsi |
|---|---|---|
| `Education Level` | object | Jenjang pendidikan: Matric, Intermediate, Bachelor's, Master's, PhD |
| `Specialization` | object | Bidang studi: 8 kategori |
| `Skills` | object | Skill yang dimiliki, format comma-separated, 1–3 skill per baris |
| `Certifications` | object | Sertifikasi yang dimiliki — **596 nilai kosong** |
| `CGPA/Percentage` | int64 | Nilai akademik, skala 60–95 |
| `Recommended Career` | object | Target label — career yang direkomendasikan, 12 kelas |

---

## 🔍 Hasil Data Understanding

### 1. Distribusi Career (Target Label)

Dataset memiliki **12 kelas career** dengan distribusi sangat seimbang.

| Career | Jumlah | Proporsi |
|---|---|---|
| Clerk | 432 | 8.6% |
| Marketing Executive | 432 | 8.6% |
| ML Engineer | 429 | 8.6% |
| Research Scientist | 419 | 8.4% |
| Software Engineer | 417 | 8.3% |
| School Counselor | 417 | 8.3% |
| Financial Analyst | 413 | 8.3% |
| Sales Assistant | 413 | 8.3% |
| Junior Accountant | 413 | 8.3% |
| Data Entry Operator | 413 | 8.3% |
| Professor | 407 | 8.1% |
| Business Analyst | 395 | 7.9% |

**Insight:** Distribusi yang sangat seimbang ini menguntungkan dan model tidak akan bias ke kelas mayoritas dan selisih antara kelas terbanyak dan tersedikit hanya 37 baris (< 1%). Tidak perlu teknik balancing seperti SMOTE atau class weighting.

---

### 2. Distribusi Education Level

| Education Level | Jumlah |
|---|---|
| Master's | 1.028 |
| Bachelor's | 1.021 |
| Matric | 1.014 |
| Intermediate | 973 |
| PhD | 964 |

**Insight:** Semua jenjang pendidikan terwakili merata dari Matric hingga PhD. Tidak ada dominasi satu jenjang tertentu, artinya education level tidak cukup informatif jika digunakan sebagai satu-satunya fitur.

---

### 3. Distribusi Specialization

| Specialization | Jumlah |
|---|---|
| Engineering | 668 |
| Finance | 659 |
| Psychology | 657 |
| Business | 634 |
| Computer Science | 609 |
| Arts | 604 |
| Commerce | 601 |
| Science | 568 |

**Insight:** 8 bidang studi dengan distribusi yang juga relatif seimbang. CGPA terdistribusi normal di range 60–95 dengan mean 77. Engineering sedikit lebih dominan (+100 dari terkecil). Specialization adalah fitur diskriminatif. Psychology sangat berkorelasi dengan School Counselor, Engineering/Computer Science dengan ML Engineer & Software Engineer.

---

### 4. Distribusi Certifications

| Certification | Jumlah |
|---|---|
| Mental Health Basics | 674 |
| Tally ERP | 644 |
| AWS Certified | 638 |
| Google Data Analytics | 634 |
| Digital Marketing | 630 |
| CFA Level 1 | 616 |
| Creative Writing | 568 |
| *Missing (kosong)* | *596* |

**Insight:** Terdapat **596 baris tanpa sertifikasi** (11.9% dari dataset). Hanya ada 7 jenis sertifikasi yang sangat spesifik per domain. Masing-masing berkorelasi kuat dengan 1–2 career tertentu. Kolom ini merupakan fitur penting meski banyak yang kosong.

---

### 5. Distribusi CGPA / Percentage

| Statistik | Nilai |
|---|---|
| Minimum | 60 |
| Q1 (25%) | 68 |
| Median (50%) | 77 |
| Q3 (75%) | 87 |
| Maximum | 95 |
| Mean | 77.48 |
| Std Dev | 10.40 |

CGPA per career hampir identik dan semua career memiliki mean di kisaran 76–78, min 60, max 95.

| Career | Mean CGPA |
|---|---|
| Marketing Executive | 78.56 |
| Sales Assistant | 77.90 |
| Professor | 77.81 |
| Business Analyst | 77.78 |
| ML Engineer | 77.51 |
| Research Scientist | 77.45 |
| Data Entry Operator | 77.24 |
| Financial Analyst | 77.23 |
| Junior Accountant | 77.21 |
| Clerk | 77.20 |
| School Counselor | 77.08 |
| Software Engineer | 76.77 |

**Insight:** CGPA **tidak membedakan** antar career secara signifikan. Selisih mean tertinggi dan terendah hanya 1.79 poin. CGPA bukan fitur diskriminatif untuk rekomendasi career dalam dataset ini.

---

### 6. Skills Inventory

Dataset hanya memiliki **10 skill unik** dengan distribusi merata (~10% masing-masing).

| Rank | Skill | Frekuensi | Proporsi |
|---|---|---|---|
| 1 | Python | 1.031 | 10.4% |
| 2 | Accounting | 1.013 | 10.2% |
| 3 | Data Analysis | 1.007 | 10.1% |
| 4 | MS Office | 1.005 | 10.1% |
| 5 | Financial Analysis | 997 | 10.0% |
| 6 | SQL | 993 | 10.0% |
| 7 | Marketing | 992 | 10.0% |
| 8 | Counseling | 986 | 9.9% |
| 9 | Communication | 970 | 9.8% |
| 10 | Machine Learning | 951 | 9.6% |

**Total entri skill:** 9.945 (setiap profil memiliki 1–3 skill dari 10 pilihan ini)

> ⚠️ **Catatan:** Dataset ini bersifat sintetik dan terbatas pada 10 skill generik. Skill teknikal modern seperti JavaScript, Docker, React, atau Kubernetes **tidak ada** dalam dataset ini. Sistem rekomendasi yang dibangun dibatasi pada 10 skill di atas.

---

### 7. Pola Career × Specialization

Dari cross-tabulation ditemukan pola korelasi yang konsisten antara career dan specialization:

| Career | Specialization Dominan |
|---|---|
| ML Engineer | Engineering, Business, Computer Science |
| Software Engineer | Engineering (68 profil), Computer Science |
| School Counselor | Finance (64), Business (61) |
| Marketing Executive | Finance (67), Engineering (68) |
| Financial Analyst | Psychology (66), Engineering (55) |
| Business Analyst | Computer Science (59), Finance (60) |

**Insight:** Distribusi Specialization per career cukup merata (tidak ada yang benar-benar dominan) yang berarti kombinasi beberapa fitur diperlukan, bukan hanya specialization saja untuk menghasilkan rekomendasi yang akurat.

---

## 🧹 Data Cleaning

### Proses & Alasan Setiap Langkah

#### Step 0 — Buat Working Copy (`df_raw.copy()`)

Sebelum melakukan perubahan apapun, dibuat salinan `df = df_raw.copy()`. Tujuannya agar `df_raw` tetap utuh sebagai referensi untuk perbandingan dan validasi di tahap EDA maupun debugging. Prinsip ini penting dalam pipeline data science karena data mentah tidak boleh dimodifikasi langsung.

---

#### Step 1 — Hapus Duplikat
Baris duplikat akan membuat model belajar dari sampel yang sama dua kali, yang dapat menyebabkan overfitting ringan dan bias evaluasi (data yang sama bisa masuk ke train dan test set sekaligus jika tidak dihapus sebelum split). Ditemukan **1 baris duplikat** dari hasil pengecekan `df.duplicated().sum()`.

```
Sebelum : 5.000 baris
Sesudah : 4.999 baris
```

---

#### Step 2 — Handle Missing Values

Kolom `Certifications` memiliki **596 nilai kosong** (11.9%). Kolom lain tidak ada yang kosong.

Strategi yang digunakan:
- **Kolom kategorikal** → diisi `'Unknown'`
- **Kolom numerik** → diisi dengan median

**Alasan memilih `'Unknown'` untuk kategorikal:** Mengisi dengan modus (nilai terbanyak) berisiko menciptakan bias karena akan membuat satu sertifikasi tertentu terlihat jauh lebih sering dari yang sebenarnya. `'Unknown'` mempertahankan informasi bahwa profil tersebut tidak memiliki sertifikasi, yang merupakan sinyal valid.

**Alasan memilih median untuk numerik:** Median lebih robust terhadap outlier dibandingkan mean. Untuk distribusi CGPA yang normal (60–95), keduanya menghasilkan nilai serupa, namun median adalah pilihan yang lebih aman.

---

#### Step 3 — Skill Synonym Normalization

Dibuat mapping dari variasi penulisan ke bentuk kanonik yang sudah ada di dataset:

| Variasi Input | Bentuk Kanonik |
|---|---|
| `ml`, `ai`, `artificial intelligence` | `machine learning` |
| `excel`, `ms excel`, `microsoft excel`, `word`, `powerpoint` | `ms office` |
| `data analytics`, `analytics`, `data analyst` | `data analysis` |
| `bookkeeping`, `finance` | `accounting` |
| `financial modeling`, `financial reporting` | `financial analysis` |
| `communication skills`, `public speaking` | `communication` |
| `digital marketing`, `social media` | `marketing` |
| `mysql`, `postgresql` | `sql` |
| `psychology`, `guidance` | `counseling` |
| `py`, `python programming` | `python` |

**Alasan:** TF-IDF adalah algoritma berbasis exact string matching. Tanpa normalisasi, `"ml"` dan `"machine learning"` akan dianggap sebagai dua fitur berbeda meski maknanya sama. Normalisasi synonym memastikan konsistensi antara data training dan input user — ketika user mengetik `"ml"`, sistem tetap bisa mencocokkannya dengan profil yang menggunakan `"machine learning"`.

**Teknis implementasi:** Menggunakan regex whole-word match (`(?<![a-z0-9])pattern(?![a-z0-9])`) untuk menghindari false positive — misalnya kata `"sql"` tidak akan menggantikan karakter `"sql"` yang ada di tengah kata lain.

---

#### Step 4 — Standardisasi Text

Dua perlakuan berbeda diterapkan:

- **Kolom non-skill** (`Education Level`, `Specialization`, `Certifications`, `Recommended Career`) → `.title()` untuk tampilan yang rapi dan konsisten
- **Kolom `Skills`** → `.lower()` tanpa `.title()`

**Alasan kolom Skills tidak pakai `.title()`:** Beberapa skill bersifat case-sensitive atau memiliki konvensi penulisan tertentu. Misalnya `.title()` akan mengubah `SQL → Sql`, `HTML → Html`, `API → Api` — yang meskipun tidak ada di dataset ini, akan bermasalah jika dataset diperluas. Menggunakan `.lower()` adalah pilihan yang lebih aman dan konsisten untuk text processing sebelum vectorization.

---

#### Step 5 — Validasi CGPA Range

Pengecekan outlier menggunakan metode IQR (Interquartile Range):

```
Q1        : 68
Q3        : 87
IQR       : 19
Lower bound: 68 - (1.5 × 19) = 39.5
Upper bound: 87 + (1.5 × 19) = 115.5
Outlier   : 0 baris
```

**Alasan:** Meskipun CGPA bukan fitur diskriminatif utama, nilai yang di luar batas wajar (misalnya CGPA 110 atau CGPA -5) akan memasukkan noise ke combined_features. Hasil validasi menunjukkan tidak ada outlier — semua nilai berada di range 60–95 yang masuk akal.

### Ringkasan Hasil Cleaning

```
Baris raw          : 5.000
Baris setelah clean: 4.999  (1 duplikat dihapus)
Missing values     : 0      (596 Certifications diisi 'Unknown')
Duplikat           : 0
Unique skills raw  : 10
Unique skills clean: 10     (sinonim berhasil dinormalisasi)
```

---

## ⚙️ Preprocessing & Feature Engineering

### 1. Combined Features

Semua kolom teks digabung menjadi satu string `combined_features` per baris:

```python
combined_features = Education Level + Specialization
                  + Skills          # diulang 1×
                  + Skills          # diulang 2× (boost)
                  + Certifications
```

**Alasan menggabungkan semua kolom:** TF-IDF bekerja pada satu teks per dokumen. Dengan menggabungkan semua kolom, model bisa menangkap kombinasi fitur — misalnya profil dengan `"engineering"` + `"python"` + `"machine learning"` akan memiliki representasi vektor yang berbeda dari profil dengan `"finance"` + `"accounting"` + `"financial analysis"`.

**Alasan Skills diulang 2×:** Bobot default TF-IDF memperlakukan semua kata secara proporsional berdasarkan frekuensi. Dengan mengulang skill, frekuensi kata-kata skill meningkat, sehingga TF-IDF memberikan bobot lebih tinggi pada fitur skill dibanding education atau specialization — yang memang paling relevan untuk rekomendasi career.

---

### 2. Label Encoding

Kolom target `Recommended Career` (string) dikonversi ke integer menggunakan `LabelEncoder`:

| Kode | Career |
|---|---|
| 0 | Business Analyst |
| 1 | Clerk |
| 2 | Data Entry Operator |
| 3 | Financial Analyst |
| 4 | Junior Accountant |
| 5 | ML Engineer |
| 6 | Marketing Executive |
| 7 | Professor |
| 8 | Research Scientist |
| 9 | Sales Assistant |
| 10 | School Counselor |
| 11 | Software Engineer |

**Alasan:** Algoritma ML (Scikit-learn) membutuhkan target label dalam format numerik. LabelEncoder dipilih karena ini adalah masalah multiclass classification dengan label nominal (tidak ada hubungan ordinal antar career). Mapping disimpan ke `career_mapping.json` untuk decode prediksi kembali ke nama career saat inferensi.

---

### 3. TF-IDF Vectorization

| Parameter | Nilai | Alasan |
|---|---|---|
| `ngram_range` | (1, 2) | Menangkap frasa bermakna seperti `machine learning`, `data analysis`, `financial analysis` — bigram jauh lebih informatif dari unigram untuk dataset ini |
| `min_df` | 2 | Mengabaikan term yang hanya muncul 1 kali — kemungkinan typo atau noise |
| `max_df` | 0.95 | Mengabaikan term yang muncul di > 95% dokumen karena tidak diskriminatif |
| `sublinear_tf` | True | Menerapkan log normalization `(1 + log(tf))` — mengurangi dominasi term yang terlalu sering muncul agar fitur lebih seimbang |

Tidak menggunakan `max_features` karena dataset kecil (5.000 baris, 10 skill) — membatasi fitur tidak diperlukan dan justru berisiko memotong term yang informatif.

**Hasil vectorization:**

| Metrik | Nilai |
|---|---|
| Baris (profil) | 4.999 |
| Kolom (fitur) | *dihitung saat runtime* |
| Format | Scipy sparse matrix |

**Alasan TF-IDF bukan Count Vectorizer:** TF-IDF memberikan bobot lebih rendah pada kata yang umum di semua dokumen dan lebih tinggi pada kata yang spesifik per dokumen. Untuk sistem rekomendasi berbasis konten, ini menghasilkan representasi yang lebih diskriminatif.

---

### 4. Train-Test Split

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)
```

| Split | Jumlah | Proporsi |
|---|---|---|
| Train | ~3.999 | 80% |
| Test | ~1.000 | 20% |

**Alasan rasio 80:20:** Cukup umum untuk dataset berukuran ~5.000. Train set cukup besar untuk model belajar pola, test set cukup besar untuk evaluasi yang representatif.

**Alasan `stratify=y`:** Tanpa stratify, distribusi kelas di train dan test bisa tidak proporsional secara acak. Dengan stratify, setiap kelas career dijamin memiliki proporsi yang sama di train dan test — penting untuk evaluasi yang fair pada multiclass classification.

**Alasan `random_state=42`:** Untuk reprodusibilitas — hasil split akan selalu sama setiap kali notebook dijalankan, memudahkan debugging dan perbandingan eksperimen.

---

## 📦 Output Artifacts

Semua file dihasilkan di Section 7 dan tersedia dalam folder [`outputs`](https://github.com/pijak-skillmatch/skillmatch-ml/blob/main/EDA_Preprocessing/outputs):

| File | Format | Deskripsi |
|---|---|---|
| `dataset_clean.csv` | CSV | Dataset setelah cleaning (4.999 baris, 8 kolom termasuk `combined_features` dan `career_encoded`) |
| `tfidf_matrix.npz` | Sparse NPZ | Seluruh TF-IDF matrix — representasi vektor semua profil |
| `X_train.npz` / `X_test.npz` | Sparse NPZ | Feature matrix untuk training dan evaluasi model |
| `y_train.npy` / `y_test.npy` | NumPy | Label encoded untuk training dan evaluasi |
| `tfidf_vectorizer.pkl` | Pickle | TF-IDF Vectorizer yang sudah di-fit — wajib digunakan saat inferensi untuk transform input user |
| `label_encoder.pkl` | Pickle | LabelEncoder — untuk decode output model kembali ke nama career |
| `career_mapping.json` | JSON | Mapping integer → nama career (human-readable) |
| `skills_inventory.csv` | CSV | 10 skill unik beserta frekuensinya setelah cleaning |
| `unique_skills.json` | JSON | List 10 skill unik — untuk dropdown/autocomplete di UI frontend |
| `dataset_report.json` | JSON | Ringkasan metadata: jumlah baris, fitur, kelas, ukuran split |

---

## 🚀 Cara Menjalankan

**Prasyarat:**

```bash
# Semua library sudah tersedia di Google Colab
pandas, numpy, matplotlib, seaborn, scikit-learn, openpyxl, wordcloud
```

1. Buka [`SkillMatch_AI_EDA_Preprocessing.ipynb`](./SkillMatch_AI_EDA_Preprocessing.ipynb) di [Google Colab](https://colab.research.google.com/)
2. Upload `kaggle.json` — dapatkan dari [kaggle.com/settings](https://www.kaggle.com/settings) → API → *Create New Token*
3. Jalankan semua cell secara berurutan: **Runtime → Run All**
4. Download output dari Section 7

> ⚠️ **Penting:** Jalankan cell dari atas ke bawah secara berurutan. Variabel seperti `df`, `skill_counter_clean`, dan `tfidf` bersifat stateful — cell berikutnya bergantung pada hasil cell sebelumnya.

*SkillMatch AI · Capstone Project PJK-GM002 · [pijak-skillmatch](https://github.com/pijak-skillmatch)*
