# SkillMatch AI — Machine Learning Development

> Sistem Rekomendasi Industri dan Skill Gap Berbasis Artificial Intelligence untuk membantu pengguna menemukan industri yang sesuai, mengidentifikasi keterampilan yang perlu dipelajari, dan menyusun roadmap pembelajaran yang terarah.

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange)
![Status](https://img.shields.io/badge/Status-ML%20Completed-success)
![Capstone](https://img.shields.io/badge/Project-Capstone-purple)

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

# 🎯 Key Results

## Industry Recommendation

| Metric    | Score  |
| --------- | ------ |
| Accuracy  | 99.59% |
| Precision | >99%   |
| Recall    | >99%   |
| F1-Score  | >99%   |

---

## Skill Gap Recommendation

Metode yang digunakan:

- Skill Co-occurrence Analysis
- Association Discovery
- Industry Skill Frequency Analysis

Output yang dihasilkan:

- Personalized Skill Recommendation
- Learning Path Recommendation
- Explainable Recommendation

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

# 🏗️ Arsitektur Sistem

```text
User Skills + Experience
            │
            ▼
      TF-IDF Vectorizer
            │
            ▼
 Logistic Regression Model
            │
            ▼
 Industry Recommendation
            │
            ▼
 Skill Gap Recommendation
 (Co-occurrence + Association Rules)
            │
            ▼
 Learning Path Engine
            │
            ▼
 Explainable AI Recommendation
```

---

# 📂 Struktur Repository

```text
skillmatch-ml/New_Dataset/

01_Data_Understanding.ipynb
02_Feature_Engineering.ipynb
03_Recommendation_Strategy_Design.ipynb
04_Baseline_Model_TFIDF.ipynb
05_Industry_Recommendation_Model.ipynb
06_Skill_Gap_Recommendation.ipynb
README.md
```

---

# 📊 Dataset

## AI-Powered Job Recommendations Dataset

Source:

https://www.kaggle.com/datasets/sheemazain/ai-powered-job-recommendations-by-sheema-zain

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

## Job Title Limitation

Eksperimen awal menunjukkan bahwa hubungan antara skill dan job title relatif lemah dan tidak konsisten.

Karena itu arah project diubah dari:

```text
Job Title Recommendation
```

menjadi:

```text
Industry Recommendation
+
Skill Gap Recommendation
```

---

# 📘 Ringkasan Notebook

## 01_Data_Understanding.ipynb

Eksplorasi dataset dan analisis distribusi data.

Output:

- Pemahaman struktur dataset
- Distribusi industri
- Distribusi skill
- Skill ecosystem

---

## 02_Feature_Engineering.ipynb

Preprocessing dan feature engineering.

Fitur yang dihasilkan:

```text
skill_list
skill_count
profile_text
classification_text
```

---

## 03_Recommendation_Strategy_Design.ipynb

Perancangan strategi sistem rekomendasi.

Output:

- Problem formulation
- Recommendation architecture
- Industry Recommendation Design
- Skill Gap Recommendation Design

---

## 04_Baseline_Model_TFIDF.ipynb

Baseline recommendation menggunakan:

- TF-IDF
- Cosine Similarity

Temuan:

- Similarity profile bekerja dengan baik
- Job title recommendation kurang optimal

---

## 05_Industry_Recommendation_Model.ipynb

Model klasifikasi industri.

Metode:

- TF-IDF
- Logistic Regression

Input:

```text
Skills + Experience
```

Target:

```text
Industry
```

Hasil:

```text
Accuracy: 99.59%
```

Artifact:

```text
industry_tfidf.pkl
industry_classifier.pkl
```

---

## 06_Skill_Gap_Recommendation.ipynb

Explainable Skill Recommendation Engine.

Komponen:

### Skill Co-occurrence Analysis

Menganalisis skill yang sering muncul bersama.

### Association Discovery

Menggunakan:

- Support
- Confidence
- Lift

### Skill Gap Recommendation

Mengidentifikasi skill yang belum dimiliki pengguna.

### Learning Path Recommendation

Membangun roadmap pembelajaran.

### Explainable Recommendation

Menjelaskan alasan di balik rekomendasi.

Artifact:

```text
skill_gap_engine.pkl
metadata.pkl
```

---

# 💡 Example Usage

Input:

```json
{
  "skills": ["Python", "SQL"],
  "experience": "Entry Level"
}
```

Output:

```json
{
  "industry_predictions": [
    {
      "industry": "Software",
      "probability": 0.8135
    },
    {
      "industry": "Finance",
      "probability": 0.159
    }
  ],
  "recommended_skills": ["AWS", "React", "Machine Learning"],
  "learning_path": [
    {
      "level": "Intermediate",
      "skills": ["React", "Java"]
    },
    {
      "level": "Advanced",
      "skills": ["AWS", "Machine Learning"]
    }
  ]
}
```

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

- Leave-One-Out Evaluation
- HitRate@K
- Coverage Analysis
- Qualitative Evaluation

---

## Explainability Evaluation

Memastikan bahwa:

- Skill sesuai industri target
- Skill memiliki asosiasi yang kuat
- Learning path konsisten dengan skill ecosystem industri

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
- FastAPI Backend
- Recommendation Engine
- Deployment

---

# 📊 Progress Project

| Phase                          | Status |
| ------------------------------ | ------ |
| Data Understanding             | ✅     |
| Feature Engineering            | ✅     |
| Recommendation Strategy Design | ✅     |
| Baseline Modeling              | ✅     |
| Industry Recommendation Model  | ✅     |
| Skill Gap Recommendation       | ✅     |
| Learning Path Recommendation   | ✅     |
| Explainable Recommendation     | ✅     |
| Evaluation Strategy            | ✅     |
| Deployment Artifacts           | ✅     |
| API Development                | ⏳     |
| Frontend Integration           | ⏳     |
| Dashboard & Visualization      | ⏳     |
| Deployment                     | ⏳     |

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
- Railway / Render
- Vercel

---

# 🔮 Pengembangan Selanjutnya

Rencana pengembangan:

- FastAPI Backend Development
- Next.js Frontend Integration
- Recommendation Dashboard
- Interactive Data Visualization
- Real-time Labor Market Insights
- Course Recommendation System
- Personalized Career Roadmap
- Industry Trend Analytics

---

# 👥 Tim

## PJK-GM002

Tema:

## AI for Smart Recommendation Systems

SkillMatch AI dikembangkan untuk mengeksplorasi bagaimana Artificial Intelligence dapat digunakan untuk membangun sistem rekomendasi yang transparan, mudah dipahami, dan mampu membantu pengguna mengambil keputusan karier serta pembelajaran secara lebih terarah.
