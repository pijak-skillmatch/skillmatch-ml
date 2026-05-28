# SkillMatch AI — Recommendation System

## 📌 Deskripsi

Folder ini berisi implementasi utama sistem rekomendasi karir pada project SkillMatch AI.

Berbeda dengan pendekatan klasifikasi yang hanya menghasilkan satu prediksi career, sistem ini menggunakan pendekatan **Content-Based Recommendation System** untuk memberikan beberapa alternatif career yang paling relevan berdasarkan profil pengguna.

Rekomendasi dihasilkan dengan membandingkan profil pengguna terhadap seluruh career profile pada dataset menggunakan teknik kemiripan teks (text similarity).

---

## 🎯 Tujuan

Sistem rekomendasi ini dirancang untuk:

- Mengidentifikasi career yang paling sesuai dengan profil pengguna.
- Memberikan beberapa alternatif career yang relevan.
- Menghasilkan similarity score sebagai indikator tingkat kecocokan.
- Mengurangi pengaruh noisy profile melalui semantic filtering.

---

## 🏗️ Arsitektur Recommendation System

```text
User Profile
     │
     ▼
Profile Builder
     │
     ▼
Semantic Filtering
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
Top-N Recommendation
```

---

## 📊 Input Features

Sistem menggunakan lima fitur utama:

| Feature         | Deskripsi                  |
| --------------- | -------------------------- |
| Education Level | Jenjang pendidikan         |
| Specialization  | Bidang studi               |
| Skills          | Keterampilan yang dimiliki |
| Certifications  | Sertifikasi yang dimiliki  |
| CGPA Category   | Kategori performa akademik |

---

## ⚙️ Feature Engineering

### Weighted Career Profile

Setiap profil career diubah menjadi representasi teks terstruktur.

Bobot fitur yang digunakan:

| Feature         | Bobot |
| --------------- | ----- |
| Education Level | 1×    |
| Specialization  | 2×    |
| Skills          | 4×    |
| Certifications  | 2×    |
| CGPA Category   | 1×    |

Contoh profile:

```text
bachelor
computer science computer science
python machine learning sql python machine learning sql
python machine learning sql python machine learning sql
aws certified aws certified
excellent
```

Strategi ini digunakan untuk memberikan pengaruh lebih besar pada skill dan sertifikasi dibandingkan fitur lainnya.

---

## 🔍 Semantic Filtering

Sebelum proses rekomendasi dilakukan, dataset terlebih dahulu melalui proses semantic filtering.

Tujuan:

- Menghapus profile yang tidak konsisten.
- Mengurangi semantic noise.
- Meningkatkan kualitas recommendation.

Contoh profile yang dianggap tidak konsisten:

| Career            | Profile                   |
| ----------------- | ------------------------- |
| School Counselor  | Machine Learning, Python  |
| Financial Analyst | TensorFlow, Deep Learning |
| Sales Assistant   | SQL, Machine Learning     |

Filtering dilakukan menggunakan rule-based keyword matching yang disusun berdasarkan karakteristik masing-masing career.

---

## 🧠 TF-IDF Vectorization

Career profile yang telah dibangun kemudian diubah menjadi representasi numerik menggunakan TF-IDF Vectorizer.

Parameter utama:

| Parameter    | Nilai   |
| ------------ | ------- |
| max_features | 5000    |
| ngram_range  | (1, 2)  |
| min_df       | 1       |
| max_df       | 0.90    |
| stop_words   | english |
| sublinear_tf | True    |

TF-IDF digunakan karena:

- ringan dan cepat
- mudah diinterpretasikan
- efektif untuk content-based recommendation

---

## 📈 Similarity Calculation

Setelah vectorization selesai, sistem menghitung kemiripan antara profil pengguna dan seluruh profil career menggunakan Cosine Similarity.

Nilai similarity berada pada rentang:

```text
0.0 → tidak mirip
1.0 → identik
```

Semakin tinggi similarity score maka semakin relevan career tersebut terhadap profil pengguna.

---

## 🎯 Recommendation Output

Sistem menghasilkan:

- Top-N Career Recommendation
- Similarity Score
- Confidence Level
- Matching Career Profile

Contoh output:

| Career             | Similarity Score | Confidence |
| ------------------ | ---------------- | ---------- |
| Research Scientist | 62.54            | Medium     |
| Software Engineer  | 60.06            | Medium     |
| ML Engineer        | 57.46            | Medium     |

---

## 📂 Artifacts

Folder `artifacts/` berisi seluruh model dan aset yang diperlukan saat deployment.

```text
artifacts/
│
├── filtered_dataset.csv
├── filtered_tfidf.pkl
├── filtered_vectors.npz
├── career_keywords.json
├── recommendation_assets.json
└── SkillMatch_AI_Artifacts.zip
```

### Deskripsi Artifacts

| File                       | Fungsi                               |
| -------------------------- | ------------------------------------ |
| filtered_dataset.csv       | Dataset hasil semantic filtering     |
| filtered_tfidf.pkl         | TF-IDF vectorizer yang telah dilatih |
| filtered_vectors.npz       | Sparse matrix hasil vectorization    |
| career_keywords.json       | Rule semantic filtering              |
| recommendation_assets.json | Metadata recommendation system       |

---

## 🚀 Cara Menjalankan

Buka notebook:

```text
SkillMatch_AI_Recommendation.ipynb
```

Lalu jalankan seluruh cell secara berurutan.

Output yang dihasilkan:

- Recommendation Engine
- Visualization
- Saved Artifacts
- ZIP Export

---

## 🔬 Pengembangan Selanjutnya

Versi saat ini masih menggunakan pendekatan TF-IDF.

Pengembangan berikutnya yang direncanakan:

- Sentence Transformer
- Semantic Embedding Recommendation
- Explainable Recommendation
- Skill Gap Analysis
- Career Roadmap Recommendation
- API Integration

---

## 📌 Kesimpulan

Recommendation System pada SkillMatch AI berhasil mengimplementasikan pendekatan Content-Based Recommendation menggunakan TF-IDF dan Cosine Similarity.

Pendekatan ini mampu memberikan rekomendasi career yang lebih fleksibel dibandingkan klasifikasi tradisional serta dapat menjadi fondasi untuk pengembangan sistem rekomendasi karir yang lebih cerdas pada tahap berikutnya.
