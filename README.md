# SkillMatch AI

> Sistem Rekomendasi Karir Berbasis Artificial Intelligence untuk membantu pengguna menemukan jalur karir yang paling sesuai berdasarkan profil akademik dan keterampilan yang dimiliki.

## 📌 Tentang Project

SkillMatch AI merupakan proyek Capstone yang dikembangkan dalam tema **AI for Smart Recommendation Systems**.

Project ini bertujuan membangun sistem rekomendasi karir yang mampu memberikan beberapa alternatif career path berdasarkan kombinasi:

- Education Level
- Specialization
- Skills
- Certifications
- Academic Performance (CGPA)

Berbeda dengan sistem klasifikasi tradisional yang hanya menghasilkan satu prediksi kelas, SkillMatch AI menggunakan pendekatan rekomendasi berbasis kemiripan profil sehingga mampu memberikan beberapa rekomendasi karir yang relevan beserta tingkat kecocokannya.

---

## 🎯 Tujuan Project

Tujuan utama pengembangan SkillMatch AI adalah:

1. Membantu mahasiswa dan fresh graduate menemukan jalur karir yang sesuai dengan kompetensinya.
2. Mengembangkan sistem rekomendasi karir berbasis Artificial Intelligence.
3. Mengimplementasikan pendekatan Content-Based Recommendation System menggunakan teknik Natural Language Processing (NLP).
4. Menyediakan rekomendasi karir yang lebih fleksibel dibandingkan pendekatan klasifikasi multiclass.
5. Menjadi fondasi untuk pengembangan platform career recommendation berbasis web.

---

## 🏗️ Arsitektur Project

Saat ini SkillMatch AI menggunakan pendekatan:

```text
User Profile
     │
     ▼
Career Profile Builder
     │
     ▼
TF-IDF Vectorization
     │
     ▼
Cosine Similarity
     │
     ▼
Career Ranking
     │
     ▼
Top-N Career Recommendation
```

Komponen utama:

- Weighted Career Profile
- Semantic Consistency Filtering
- TF-IDF Vectorization
- Cosine Similarity Matching
- Top-N Recommendation Engine

---

## 📂 Struktur Repository

```text
skillmatch-ml/
│
├── EDA_Preprocessing/
│   ├── SkillMatch_AI_EDA_Preprocessing.ipynb
│   ├── outputs/
│   └── README.md
│
├── Recommendation_System/
│   ├── SkillMatch_AI_Recommendation.ipynb
│   ├── artifacts/
│   └── README.md
│
├── Sentence_Transformer/
│   ├── future_experiment.ipynb
│   └── README.md
│
└── README.md
```

---

## 📊 Dataset

Dataset yang digunakan berasal dari Kaggle:

### Career Path Recommendations Dataset

Dataset berisi profil akademik dan keterampilan yang dipasangkan dengan career recommendation.

### Ringkasan Dataset

| Informasi              | Nilai |
| ---------------------- | ----- |
| Total Profil           | 5.000 |
| Setelah Cleaning       | 4.999 |
| Total Career           | 12    |
| Total Specialization   | 8     |
| Total Unique Skills    | 10    |
| Missing Certifications | 596   |

### Fitur yang Digunakan

| Feature            | Deskripsi                  |
| ------------------ | -------------------------- |
| Education Level    | Jenjang pendidikan         |
| Specialization     | Bidang studi               |
| Skills             | Keterampilan yang dimiliki |
| Certifications     | Sertifikasi pendukung      |
| CGPA/Percentage    | Performa akademik          |
| Recommended Career | Label karir                |

---

## 🔍 Tahapan Pengembangan

Project dikembangkan dalam beberapa tahap utama.

### 1. Exploratory Data Analysis (EDA)

Tahap eksplorasi data dilakukan untuk:

- memahami distribusi career
- memahami distribusi skill
- menemukan missing values
- menemukan duplicate records
- mengidentifikasi pola antar fitur

Output tahap ini tersedia pada folder:

```text
EDA_Preprocessing/
```

---

### 2. Data Cleaning & Feature Engineering

Tahap preprocessing meliputi:

- Duplicate removal
- Missing value handling
- Skill normalization
- Text standardization
- CGPA categorization
- Career profile generation

Output utama:

- dataset_clean.csv
- skills_inventory.csv
- unique_skills.json

---

### 3. Recommendation System

Tahap ini merupakan inti project.

Sistem rekomendasi dibangun menggunakan:

- Weighted Career Profile
- Semantic Filtering
- TF-IDF Vectorization
- Cosine Similarity

Output:

- Top Career Recommendation
- Similarity Score
- Matching Career Profile

---

### 4. Future Development

Sebagai pengembangan berikutnya, project akan mengeksplorasi pendekatan:

### Sentence Transformer

Tujuan:

- memahami makna semantik antar skill
- meningkatkan kualitas rekomendasi
- mengurangi ketergantungan pada exact keyword matching

Folder pengembangan:

```text
Sentence_Transformer/
```

---

## 🧠 Pendekatan Pengembangan Model

Pada tahap awal pengembangan, dilakukan eksperimen menggunakan beberapa pendekatan klasifikasi multiclass.

Model yang diuji:

- K-Nearest Neighbors (KNN)
- Linear Support Vector Machine (SVM)

Hasil evaluasi menunjukkan bahwa pendekatan klasifikasi menghasilkan performa yang kurang optimal.

Penyebab utama:

- tingginya semantic overlap antar career
- jumlah skill yang terbatas
- karakteristik dataset yang lebih cocok untuk similarity matching
- banyak profil memiliki hubungan career-skill yang kurang konsisten

Berdasarkan hasil tersebut, arah pengembangan project dialihkan menjadi sistem rekomendasi karir berbasis kemiripan profil.

Pendekatan recommendation system terbukti lebih fleksibel dan lebih sesuai dengan karakteristik dataset dibandingkan pendekatan klasifikasi tradisional.

---

## ⚙️ Teknologi yang Digunakan

### Data Processing

- Python
- Pandas
- NumPy

### Visualization

- Matplotlib
- Seaborn

### Machine Learning

- Scikit-learn
- TF-IDF Vectorizer
- Cosine Similarity

### Future Development

- Sentence Transformers
- Hugging Face Transformers

---

## 🚀 Cara Menjalankan

### 1. Clone Repository

```bash
git clone https://github.com/pijak-skillmatch/skillmatch-ml.git
cd skillmatch-ml
```

### 2. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### 3. Jalankan Notebook

Mulai dari:

```text
EDA_Preprocessing/
```

kemudian lanjut ke:

```text
Recommendation_System/
```

---

## 📈 Roadmap Pengembangan

### Current Version

- [x] Data Understanding
- [x] Data Cleaning
- [x] Feature Engineering
- [x] TF-IDF Recommendation System
- [x] Semantic Filtering
- [x] Recommendation Visualization

### Next Version

- [ ] Sentence Transformer Recommendation
- [ ] Explainable Recommendation
- [ ] Career Roadmap Recommendation
- [ ] Skill Gap Analysis
- [ ] REST API Integration
- [ ] Web Application Deployment

---

## 👥 Tim Pengembang

### PJK-GM002

Capstone Project
AI for Smart Recommendation Systems

SkillMatch AI dikembangkan sebagai bagian dari proyek Capstone untuk mengeksplorasi penerapan Artificial Intelligence dalam bidang career recommendation dan personalized learning.
