# 🎯 SkillMatch AI — EDA & Data Preprocessing

> **Capstone Project · ID Tim: PJK-GM002**  
> **Tema:** AI for Smart Recommendation Systems  
> **Minggu 2 Deliverable:** Dataset Exploration, Cleaning, Feature Engineering & Preprocessing

---

## 📌 Deskripsi Proyek

SkillMatch AI adalah sistem rekomendasi karir berbasis Machine Learning. User menginput skill yang dimiliki, dan sistem merekomendasikan career path yang paling cocok beserta persentase kecocokannya.

Notebook ini mengerjakan **tahap Data Analyst & Preprocessing** — mulai dari eksplorasi dataset mentah hingga menghasilkan artifact yang siap digunakan oleh tim ML Engineer untuk training model.

---

## 📁 Struktur File

```
SkillMatch-ml/
│
├── Rev_SkillMatch_AI_EDA_Preprocessing.ipynb   ← Notebook utama (jalankan di Google Colab)
│
├── outputs/
│   ├── dataset_clean.csv          ← Dataset bersih (4.999 rows, 8 kolom)
│   ├── filtered_dataset.csv       ← Dataset final untuk training (896 rows, 10 kolom)
│   ├── filtered_tfidf.pkl         ← TF-IDF Vectorizer (fitted)
│   ├── filtered_vectors.npz       ← TF-IDF matrix (sparse, 896 × 378)
│   ├── career_keywords.json       ← Keyword tiap career untuk fallback matching
│   ├── recommendation_assets.json ← Metadata model (jumlah fitur, career, profil)
│   ├── skills_inventory.csv       ← Semua skill unik + frekuensi
│   └── unique_skills.json         ← List skill unik (untuk UI dropdown frontend)
│
└── visualizations/
    ├── eda_career_distribution.png
    ├── eda_education_cgpa.png
    ├── eda_spec_cert.png
    ├── eda_skills_raw.png
    ├── eda_skills_clean.png
    ├── eda_skill_career_heatmap.png
    └── eda_tfidf_terms.png
```

---

## 🗂️ Dataset

**Sumber:** [Career Path Recommendations Dataset — Kaggle](https://www.kaggle.com/datasets/ahsanneural/career-path-recommendations-dataset/data)  
**File:** `career_dataset_large.xlsx`

### Spesifikasi Awal

| Atribut | Nilai |
|---------|-------|
| Total baris | 5.000 |
| Total kolom | 6 |
| Missing values | 0 |
| Tipe data | Mixed (object + float) |

### Kolom Dataset

| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `Education Level` | object | Tingkat pendidikan (Matric, Intermediate, Bachelor's, Master's, PhD) |
| `Specialization` | object | Jurusan/bidang studi (8 kategori) |
| `Skills` | object | Skill yang dimiliki (comma-separated, maks 3 skill per baris) |
| `Certifications` | object | Sertifikasi yang dimiliki |
| `CGPA/Percentage` | float64 | Nilai akademik (skala 60–95) |
| `Recommended Career` | object | Target label — career yang direkomendasikan (12 kelas) |

---

## 🔍 Hasil Data Understanding (EDA)

### 1. Distribusi Career (Target Label)

Dataset raw memiliki **12 kelas career** dengan distribusi yang relatif seimbang:

| Career | Jumlah | Proporsi |
|--------|--------|----------|
| Clerk | 432 | 8.64% |
| Marketing Executive | 432 | 8.64% |
| Ml Engineer | 428 | 8.56% |
| Research Scientist | 419 | 8.38% |
| Software Engineer | 417 | 8.34% |
| School Counselor | 417 | 8.34% |
| Financial Analyst | 413 | 8.26% |
| Sales Assistant | 413 | 8.26% |
| Junior Accountant | 413 | 8.26% |
| Data Entry Operator | 413 | 8.26% |
| Professor | 407 | 8.14% |
| Business Analyst | 395 | 7.90% |

> ✅ **Insight:** Distribusi antar kelas sangat seimbang (selisih maksimal ~37 baris). Tidak ada class imbalance yang perlu ditangani.

---

### 2. Distribusi Education Level

| Education Level | Jumlah |
|-----------------|--------|
| Master's | 1.027 |
| Bachelor's | 1.021 |
| Matric | 1.014 |
| Intermediate | 973 |
| PhD | 964 |

> ✅ **Insight:** Semua jenjang pendidikan terwakili secara merata. Dataset mencakup profil dari Matric (SMA) hingga PhD.

---

### 3. Distribusi CGPA / Percentage

| Statistik | Nilai |
|-----------|-------|
| Min | 60.00 |
| Max | 95.00 |
| Mean | 77.48 |
| Median | 77.00 |
| Std Dev | 10.40 |

> ✅ **Insight:** CGPA terdistribusi normal di range 60–95 dengan mean 77. Tidak ada nilai ekstrem (outlier) yang mencurigakan.

---

### 4. Distribusi Specialization (Top 8)

| Specialization | Jumlah |
|----------------|--------|
| Engineering | 668 |
| Finance | 659 |
| Psychology | 657 |
| Business | 634 |
| Computer Science | 608 |
| Arts | 604 |
| Commerce | 601 |
| Science | 568 |

---

### 5. Skills Inventory — Temuan Penting

> ⚠️ **Temuan kritis:** Dataset ini hanya memiliki **10 skill unik**. Ini adalah dataset sintetik yang sangat terbatas, dirancang untuk demonstrasi konsep, bukan representasi dunia kerja teknologi modern.

| Rank | Skill | Frekuensi |
|------|-------|-----------|
| 1 | Python | 1.031 |
| 2 | Accounting | 1.013 |
| 3 | Data Analysis | 1.007 |
| 4 | MS Office | 1.005 |
| 5 | Financial Analysis | 997 |
| 6 | SQL | 993 |
| 7 | Marketing | 992 |
| 8 | Counseling | 986 |
| 9 | Communication | 970 |
| 10 | Machine Learning | 951 |

**Implikasi:** Skill teknikal modern seperti `JavaScript`, `React`, `Docker`, `AWS`, `CI/CD`, `Kubernetes`, `TensorFlow` **tidak ada** di dataset ini. Sistem rekomendasi dibatasi pada 10 skill di atas.

---

## 🧹 Data Cleaning

### Langkah-langkah Cleaning

| Step | Aksi | Sebelum | Sesudah |
|------|------|---------|---------|
| Hapus duplikat | `drop_duplicates()` | 5.000 baris | 4.999 baris |
| Handle missing values | Kategorikal → `"Unknown"`, Numerik → median | 0 missing | 0 missing |
| Standardisasi text | Kolom non-skill → `.title()`, Kolom `Skills` → `.lower()` | Mixed case | Konsisten |
| Synonym normalization | Singkatan → bentuk penuh (`ml` → `machine learning`) | Variasi tidak konsisten | Standar |
| Validasi CGPA | Deteksi outlier dengan IQR method | — | Range 60–95 valid |

### Hasil Akhir Cleaning

```
Raw dataset    : 5.000 baris
Setelah clean  : 4.999 baris
Baris dihapus  : 1 (duplikat)
Missing values : 0
Duplikat       : 0
```

---

### Skill Synonym Normalization

Untuk menjaga konsistensi antara input user dan data training, dibuat mapping **3-tier pipeline**:

```
Input teks  →  [Tier 1] Compound terms → placeholder
            →  [Tier 2] Single token synonyms → bentuk penuh
            →  [Tier 3] Resolve placeholder → bentuk final
```

**Contoh mapping:**

| Input (Singkatan) | Output (Bentuk Penuh) |
|-------------------|-----------------------|
| `ml` | `machine learning` |
| `ai` | `artificial intelligence` |
| `ui/ux` | `ui ux design` |
| `js` | `javascript` |
| `aws` | `amazon web services` |
| `k8s` | `kubernetes` |
| `ci/cd` | `ci cd` |
| `dl` | `deep learning` |
| `nlp` | `natural language processing` |

> **Catatan:** Tier 1 (compound terms) diproses sebelum Tier 2 (single tokens) untuk mencegah double-replacement. Contoh: `ui/ux` harus diproses sebelum `ui` dan `ux` diproses secara terpisah.

---

## ⚙️ Feature Engineering & Preprocessing

### 1. Combined Features

Semua kolom teks digabung menjadi satu string `combined_features`. Kolom `Skills` diberi bobot 2× (diulang) agar TF-IDF lebih sensitif terhadap skill:

```python
combined_features = Education Level
                  + Specialization
                  + Skills          # 1×
                  + Skills          # 2× (boost)
                  + Certifications
```

### 2. Feature Engineering Tambahan (Filtered Dataset)

Kolom-kolom baru yang ditambahkan di `filtered_dataset.csv`:

| Kolom Baru | Keterangan |
|------------|------------|
| `cgpa_category` | Kategori CGPA: `average` / `good` / `very_good` / `excellent` |
| `semantic_profile` | Profil semantik ringkas dari kombinasi skill, spesialisasi, dan sertifikasi |
| `career_profile` | Profil lengkap untuk TF-IDF — gabungan seluruh fitur dengan pengulangan |
| `is_consistent` | Flag boolean — hanya profil yang konsisten antara skill & career yang dipertahankan |

**Distribusi CGPA Category (filtered):**

| Kategori | Jumlah |
|----------|--------|
| Average (60–69) | 267 |
| Good (70–79) | 242 |
| Very Good (80–89) | 230 |
| Excellent (90–95) | 157 |

### 3. Data Filtering

Dataset difilter hanya mengambil profil yang `is_consistent = True` — yaitu baris di mana kombinasi skill, spesialisasi, dan sertifikasi benar-benar relevan dan konsisten dengan career yang direkomendasikan.

```
Dataset clean   : 4.999 baris (12 career)
Dataset filtered: 896 baris   (8 career)
```

**Career yang tersisa setelah filtering:**

| Career | Jumlah |
|--------|--------|
| Financial Analyst | 204 |
| School Counselor | 152 |
| ML Engineer | 148 |
| Software Engineer | 97 |
| Data Entry Operator | 86 |
| Business Analyst | 76 |
| Junior Accountant | 76 |
| Marketing Executive | 57 |

> **Catatan:** 4 career (Clerk, Research Scientist, Professor, Sales Assistant) tidak masuk filtered dataset karena profilnya tidak cukup konsisten untuk dijadikan training data yang berkualitas.

### 4. TF-IDF Vectorization

| Parameter | Nilai | Alasan |
|-----------|-------|--------|
| `max_features` | 5.000 | Coverage luas, hindari terpotongnya kata penting |
| `ngram_range` | (1, 2) | Tangkap unigram + bigram (`machine learning`, `data analysis`) |
| `min_df` | 1 | Pertahankan semua term (dataset kecil) |
| `max_df` | 0.90 | Buang term yang terlalu umum (>90% dokumen) |
| `sublinear_tf` | True | Log normalization — reduksi dominasi term yang sangat sering |
| `stop_words` | `english` | Hapus stopwords bahasa Inggris |

**Hasil Vectorization:**

| Metrik | Nilai |
|--------|-------|
| Shape matrix | 896 × 378 |
| Total fitur aktif | 378 |
| Sparsity | 95.03% |

---

## 📦 Output Artifacts

Semua file berikut dihasilkan oleh notebook dan siap digunakan oleh tim ML Engineer:

| File | Format | Kegunaan |
|------|--------|----------|
| `dataset_clean.csv` | CSV | Dataset bersih — untuk analisis lanjutan |
| `filtered_dataset.csv` | CSV | Dataset final untuk training model (896 profil berkualitas) |
| `filtered_tfidf.pkl` | Pickle | TF-IDF Vectorizer yang sudah di-fit — untuk transform input user saat inferensi |
| `filtered_vectors.npz` | Sparse NPZ | TF-IDF matrix (896 × 378) — siap jadi input model |
| `career_keywords.json` | JSON | Keyword representatif per career — untuk fallback/rule-based matching |
| `recommendation_assets.json` | JSON | Metadata model: jumlah fitur (378), total profil (896), total career (8) |
| `skills_inventory.csv` | CSV | Semua skill unik + frekuensi (post-cleaning) |
| `unique_skills.json` | JSON | List skill unik — untuk dropdown UI frontend |

---

## 🧪 Baseline Recommendation Test

Fungsi `recommend_career_baseline()` diimplementasikan sebagai quick-test Content-Based Filtering menggunakan cosine similarity. Pipeline input user:

```
Input user  →  lowercase  →  normalize_skill_synonyms()  →  TF-IDF transform  →  cosine similarity
```

Mendukung input sinonim secara langsung:

```python
# Input sinonim → otomatis di-expand
recommend_career_baseline(['ml', 'sql', 'python'])
# ml → machine learning, sisanya tetap

recommend_career_baseline(['python', 'machine learning', 'data analysis'])
# → ML Engineer, Business Analyst, ...
```

---

## 📊 Ringkasan Pipeline Lengkap

```
[Raw Dataset]          5.000 baris × 6 kolom
      ↓
[Data Understanding]   EDA: distribusi career, education, CGPA, skills
      ↓
[Skills Inventory]     10 skill unik teridentifikasi
      ↓
[Data Cleaning]        4.999 baris (1 duplikat dihapus, text standardized)
      ↓
[Synonym Normalization] 3-tier pipeline (compound → single → resolve)
      ↓
[Feature Engineering]  combined_features, cgpa_category, semantic_profile
      ↓
[Consistency Filter]   896 baris (is_consistent=True, 8 career)
      ↓
[TF-IDF Vectorization] Matrix 896 × 378, sparsity 95.03%
      ↓
[Artifacts Export]     .csv + .pkl + .npz + .json → siap untuk ML Engineer
```

---

## 🚀 Cara Menjalankan

### Prasyarat

```bash
# Semua library sudah tersedia di Google Colab
pandas, numpy, matplotlib, seaborn, scikit-learn, openpyxl, wordcloud
```

### Langkah

1. Buka notebook `Rev_SkillMatch_AI_EDA_Preprocessing.ipynb` di [Google Colab](https://colab.research.google.com/)
2. Upload `kaggle.json` (API token dari [kaggle.com/settings](https://www.kaggle.com/settings))
3. Jalankan semua cell dari atas secara berurutan (**Runtime → Run All**)
4. Download output files dari Section 8

> ⚠️ **Penting:** Jalankan semua cell secara berurutan. Beberapa variabel (`skill_counter`, `tfidf`, `df`) bersifat stateful dan bergantung pada cell sebelumnya.

---

## 🔜 Next Step — ML Engineer (Minggu 3)

1. Load artifacts dari Minggu 2 (`filtered_vectors.npz`, `filtered_tfidf.pkl`, `filtered_dataset.csv`)
2. Training model — KNN / Random Forest / SVM / Naive Bayes
3. Evaluasi — Accuracy, F1-score, Precision@K
4. Export model → `model.pkl` untuk backend API
5. Integrasi dengan sistem rekomendasi hybrid (ML + cosine similarity)

---

## 👥 Tim

| Role | Deliverable |
|------|-------------|
| Data Analyst | EDA, Cleaning, Skills Inventory ← **notebook ini** |
| ML Engineer | Model Training & Evaluation (Minggu 3) |
| Backend | REST API (Minggu 4) |
| Frontend | Web UI (Minggu 4–5) |

---

> *SkillMatch AI — Capstone Project PJK-GM002*

