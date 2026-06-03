# SkillMatch AI - Machine Learning Development

> Sistem Rekomendasi Industri dan Skill Gap Berbasis Artificial Intelligence untuk membantu pengguna menemukan industri yang sesuai, mengidentifikasi keterampilan yang perlu dipelajari, dan menyusun roadmap pembelajaran yang terarah.

---

# 📌 Tentang Project

SkillMatch AI merupakan proyek Capstone yang dikembangkan dalam tema:

```text
AI for Smart Recommendation Systems
```

Tujuan utama project ini adalah membantu pengguna menjawab tiga pertanyaan penting:

### 1. Industri Apa yang Cocok untuk Saya?

Contoh:

Input:

```text
Python, SQL
```

Output:

```text
Software — 81%
Finance — 16%
```

---

### 2. Skill Apa yang Harus Saya Pelajari Selanjutnya?

Contoh:

```text
AWS
React
Machine Learning
```

---

### 3. Bagaimana Urutan Belajarnya?

Contoh:

```text
Intermediate
├── React
└── Java

Advanced
├── AWS
└── Machine Learning
```

---

# 🚀 Evolusi Project

SkillMatch AI mengalami beberapa iterasi penelitian sebelum mencapai arsitektur saat ini.

## Phase 1 — Career Recommendation System

Dataset:

```text
Career Path Recommendation Dataset
```

Pendekatan:

- TF-IDF
- Cosine Similarity
- Content-Based Recommendation

Hasil:

- Sistem mampu menghasilkan rekomendasi karier
- Hubungan antara skill dan career relatif lemah
- Kualitas rekomendasi sangat bergantung pada keterbatasan dataset

---

## Phase 2 — Semantic Recommendation

Pendekatan:

- Sentence Transformers
- Semantic Embedding
- Similarity Search

Model yang dieksplorasi:

```text
all-MiniLM-L6-v2
```

Hasil:

- Pemahaman semantik meningkat
- Kualitas rekomendasi tetap dibatasi struktur dataset
- Similarity score cenderung terlalu tinggi

Kesimpulan:

```text
Sentence Transformer ≈ TF-IDF
```

untuk dataset awal yang digunakan.

---

## Phase 3 — Industry & Skill Gap Recommendation (Saat Ini)

Dataset:

```text
AI-Powered Job Recommendations
```

Fokus baru:

```text
Industry Recommendation
+
Skill Gap Recommendation
```

Alasan:

Hasil EDA menunjukkan bahwa:

```text
Hubungan Skill ↔ Industry sangat kuat
```

sedangkan:

```text
Hubungan Skill ↔ Job Title relatif lemah
```

Sehingga strategi rekomendasi diubah secara menyeluruh.

---

# 🏗️ Arsitektur Sistem Saat Ini

```text
User Skills
      │
      ▼
Industry Recommendation
(Logistic Regression)
      │
      ▼
Skill Gap Recommendation
(Co-occurrence Analysis
 + Association Rules)
      │
      ▼
Learning Path Recommendation
      │
      ▼
Explainable AI Recommendation
```

---

# 📂 Struktur Repository

```text
skillmatch-ml/
│
├── EDA_Preprocessing/
│
├── Recommendation_System/
│
├── Sentence_Transformer/
│
├── New_Dataset/
│   │
│   ├── 01_Data_Understanding.ipynb
│   ├── 02_Feature_Engineering.ipynb
│   ├── 03_Recommendation_Strategy_Design.ipynb
│   ├── 04_Baseline_Model_TFIDF.ipynb
│   ├── 05_Industry_Recommendation_Model.ipynb
│   └── 06_Skill_Gap_Recommendation.ipynb
│
└── README.md
```

---

# 📊 Dataset

## AI-Powered Job Recommendations Dataset

Sumber:

```text
Kaggle - AI-Powered Job Recommendations
```

Ringkasan Dataset:

| Informasi       | Nilai  |
| --------------- | ------ |
| Total Data      | 50.000 |
| Jumlah Industri | 7      |
| Skill Unik      | 29     |

Industri yang tersedia:

- Software
- Finance
- Healthcare
- Education
- Marketing
- Manufacturing
- Retail

---

# 🔍 Temuan Penting dari EDA

## Skill Vocabulary

Dataset memiliki sekitar:

```text
29 skill unik
```

---

## Skill Ecosystem per Industri

### Software

- Python
- SQL
- Java
- React
- AWS
- Machine Learning

### Finance

- Excel
- Financial Modeling
- Risk Analysis
- SQL
- Python

### Healthcare

- Nursing
- Patient Care
- Medical Research
- Pharmaceuticals

### Education

- Teaching
- Curriculum Design
- EdTech
- Research

### Marketing

- SEO
- Google Ads
- Content Writing
- Social Media
- Market Research

### Manufacturing

- Production Planning
- Supply Chain
- Quality Control

### Retail

- Sales
- Customer Service
- Merchandising

---

# 📘 Ringkasan Notebook

## 01_Data_Understanding.ipynb

Tahap eksplorasi dataset.

Aktivitas:

- Pemeriksaan dataset
- Analisis distribusi industri
- Analisis distribusi skill
- Analisis vocabulary
- Eksplorasi hubungan antar fitur

Output:

- Pemahaman struktur dataset
- Identifikasi skill ecosystem

---

## 02_Feature_Engineering.ipynb

Tahap preprocessing dan feature engineering.

Fitur yang dihasilkan:

```text
skill_list
skill_count
profile_text
classification_text
```

Contoh:

```text
python sql software entry_level
```

Output:

- Dataset siap modeling
- Feature untuk klasifikasi dan rekomendasi

---

## 03_Recommendation_Strategy_Design.ipynb

Perancangan strategi sistem rekomendasi.

Aktivitas:

- Problem formulation
- Strategy comparison
- Recommendation architecture design

Keputusan:

```text
Industry Recommendation
+
Skill Gap Recommendation
```

menggantikan pendekatan Job Title Recommendation.

---

## 04_Baseline_Model_TFIDF.ipynb

Eksperimen baseline recommendation.

Metode:

- TF-IDF
- Cosine Similarity

Temuan:

- Similarity profile bekerja dengan baik
- Job title recommendation tidak cukup kuat

Kesimpulan:

```text
Job Title Recommendation dihentikan
```

---

## 05_Industry_Recommendation_Model.ipynb

Model klasifikasi industri.

Input:

```text
Skills + Experience
```

Target:

```text
Industry
```

Metode:

- TF-IDF
- Logistic Regression

Hasil:

```text
Accuracy: 99.59%
```

Output:

- Prediksi industri
- Ranking probabilitas industri

Artifact:

```text
industry_tfidf.pkl
industry_classifier.pkl
```

---

## 06_Skill_Gap_Recommendation.ipynb

Engine rekomendasi skill.

Komponen:

### Skill Co-occurrence Analysis

Menganalisis skill yang sering muncul bersama.

---

### Association Discovery

Menggunakan:

- Support
- Confidence
- Lift

untuk menemukan hubungan antar skill.

---

### Skill Gap Recommendation

Mengidentifikasi skill penting yang belum dimiliki pengguna.

Contoh:

Input:

```text
Python
SQL
```

Output:

```text
AWS
React
Machine Learning
```

---

### Learning Path Recommendation

Menyusun roadmap pembelajaran.

Contoh:

```text
Intermediate
├── React
└── Java

Advanced
├── AWS
└── Machine Learning
```

---

### Explainable Recommendation

Menjelaskan alasan di balik rekomendasi.

Contoh:

```text
AWS direkomendasikan karena:

• Muncul pada mayoritas profil Software
• Berasosiasi kuat dengan Python
• Berasosiasi kuat dengan SQL
```

Artifact:

```text
skill_gap_engine.pkl
metadata.pkl
```

---

# 🤖 Machine Learning Artifacts

Artifact yang dihasilkan:

```text
artifacts/

industry_tfidf.pkl
industry_classifier.pkl

skill_gap_engine.pkl
metadata.pkl
```

Digunakan untuk:

- Model Serving
- Integrasi API
- Deployment

---

# 📈 Evaluasi

## Industry Recommendation

Menggunakan:

- Accuracy
- Precision
- Recall
- F1-Score

---

## Skill Gap Recommendation

Menggunakan:

- HitRate@K
- Coverage
- Leave-One-Out Evaluation
- Qualitative Evaluation

---

# ✅ Status Project Saat Ini

## Selesai

- Data Understanding
- Feature Engineering
- Recommendation Strategy Design
- Baseline Recommendation
- Industry Recommendation Model
- Skill Co-occurrence Analysis
- Association Discovery
- Skill Gap Recommendation
- Learning Path Recommendation
- Explainable Recommendation
- Evaluation Strategy
- Deployment Artifacts

---

## Tahap Selanjutnya

### Backend

- FastAPI Development
- Model Serving
- REST API Integration

### Frontend

- Next.js Integration
- Recommendation Dashboard
- Interactive Visualization

### Deployment

- Vercel
- Railway / Render
- Production Model Hosting

---

# 🛠️ Tech Stack

## Data Processing

- Python
- Pandas
- NumPy

## Machine Learning

- Scikit-learn
- TF-IDF
- Logistic Regression

## Recommendation System

- Co-occurrence Analysis
- Association Rules
- Explainable Recommendation

## Deployment

- FastAPI
- Next.js
- Railway
- Render
- Vercel

---

# 🔮 Pengembangan Selanjutnya

Rencana pengembangan:

- Real-time labor market insights
- Course recommendation system
- Personalized career coaching
- User profile history
- Industry trend analytics
- Interactive dashboard visualization
- Advanced recommendation ranking

---

# 👥 Tim

## PJK-GM002

Tema:

## AI for Smart Recommendation Systems

SkillMatch AI dikembangkan untuk mengeksplorasi bagaimana Artificial Intelligence dapat digunakan untuk membangun sistem rekomendasi yang transparan, mudah dipahami, dan mampu membantu pengguna mengambil keputusan karier serta pembelajaran secara lebih terarah.
