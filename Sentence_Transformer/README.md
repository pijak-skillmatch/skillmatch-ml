# SkillMatch AI — Sentence Transformer Experiment

## Deskripsi

Folder ini berisi eksperimen evaluasi penggunaan Sentence Transformer sebagai alternatif pendekatan TF-IDF pada sistem rekomendasi karir SkillMatch AI.

Eksperimen dilakukan untuk menjawab pertanyaan utama:

> Apakah Sentence Transformer mampu meningkatkan kualitas rekomendasi karir pada dataset SkillMatch AI dibandingkan pendekatan TF-IDF?

---

## Tujuan Eksperimen

Tujuan utama eksperimen ini adalah:

1. Mengevaluasi kemampuan Sentence Transformer dalam memahami hubungan semantik antar profil karir.
2. Membandingkan hasil rekomendasi dengan pendekatan TF-IDF.
3. Mengidentifikasi keterbatasan dataset yang dapat mempengaruhi performa model modern.
4. Menentukan apakah Sentence Transformer layak digunakan pada MVP SkillMatch AI.

---

## Model yang Digunakan

Eksperimen menggunakan model:

### all-MiniLM-L6-v2

Karakteristik:

- Embedding Dimension: 384
- Ringan dan cepat
- Cocok untuk inference real-time
- Salah satu model Sentence Transformer paling populer

Library yang digunakan:

```python
sentence-transformers
```

---

## Struktur Eksperimen

### 1. Dataset Analysis

Dilakukan analisis ulang terhadap dataset hasil preprocessing untuk memahami:

- distribusi career
- distribusi skill
- distribusi specialization
- kualitas semantic signal

---

### 2. Semantic Profile Construction

Setiap profil career diubah menjadi representasi teks yang lebih deskriptif.

Contoh:

```text
Education Level: Bachelor
Specialization: Computer Science
Skills: Python, Machine Learning
Certification: AWS Certified
```

---

### 3. Embedding Generation

Semantic profile kemudian diubah menjadi embedding vector menggunakan Sentence Transformer.

```python
career_embeddings = model.encode(
    semantic_profiles
)
```

Hasil:

```text
Total Profiles      : 4.999
Embedding Dimension : 384
Embedding Shape     : (4999, 384)
```

---

### 4. Similarity Search

Rekomendasi dilakukan menggunakan:

```text
Cosine Similarity
```

antara:

- User Embedding
- Career Embedding

---

## Dataset Forensics

Untuk memahami kualitas hasil rekomendasi, dilakukan analisis lebih mendalam terhadap struktur dataset.

### Temuan 1 — Hanya Memiliki 10 Skill Unik

Dataset hanya memiliki:

```text
10 unique skills
```

yaitu:

- accounting
- communication
- counseling
- data analysis
- financial analysis
- machine learning
- marketing
- ms office
- python
- sql

Jumlah skill yang sangat sedikit menyebabkan banyak career memiliki kombinasi skill yang mirip.

---

### Temuan 2 — Career-Skill Overlap Sangat Tinggi

Analisis Career × Skill menunjukkan bahwa hampir seluruh skill muncul pada semua career.

Contoh:

- Python muncul pada Marketing Executive
- Accounting muncul pada Software Engineer
- Machine Learning muncul pada School Counselor

Akibatnya batas antar career menjadi sangat kabur.

---

### Temuan 3 — Weak Semantic Signal

Meskipun menggunakan model embedding modern, rekomendasi yang dihasilkan sering kali tidak sesuai dengan domain profile pengguna.

Contoh:

#### Profile Machine Learning

Rekomendasi tertinggi:

- Business Analyst
- Marketing Executive
- Financial Analyst

#### Profile Finance

Rekomendasi tertinggi:

- Professor
- ML Engineer
- Software Engineer

Hasil tersebut menunjukkan bahwa masalah utama berasal dari struktur dataset, bukan dari model yang digunakan.

---

## Hasil Evaluasi

### Kelebihan Sentence Transformer

- Memahami makna teks secara semantik
- Tidak bergantung pada exact keyword matching
- Dapat menangani sinonim lebih baik dibanding TF-IDF
- Embedding dapat digunakan untuk berbagai eksperimen lanjutan

### Kekurangan pada Dataset Saat Ini

- Career profile terlalu mirip
- Skill overlap sangat tinggi
- Variasi data rendah
- Semantic signal antar career lemah

Akibatnya peningkatan kualitas rekomendasi belum terlihat signifikan.

---

## Perbandingan dengan TF-IDF

| Aspek                       | TF-IDF       | Sentence Transformer |
| --------------------------- | ------------ | -------------------- |
| Semantic Understanding      | Rendah       | Tinggi               |
| Kecepatan                   | Sangat Cepat | Cepat                |
| Interpretabilitas           | Tinggi       | Sedang               |
| Kebutuhan Komputasi         | Rendah       | Sedang               |
| Hasil pada Dataset Saat Ini | Baik         | Mirip                |

Kesimpulan sementara:

> Sentence Transformer tidak memberikan peningkatan yang signifikan pada dataset SkillMatch AI saat ini.

---

## Artifacts

Eksperimen menghasilkan beberapa artifact:

```text
artifacts/
├── career_embeddings.npy
├── dataset_with_profiles.csv
└── experiment_report.json
```

Keterangan:

- career_embeddings.npy → embedding seluruh profile career
- dataset_with_profiles.csv → dataset yang telah dilengkapi semantic profile
- experiment_report.json → ringkasan metadata eksperimen

---

## Kesimpulan

Eksperimen menunjukkan bahwa Sentence Transformer berhasil menghasilkan representasi semantik yang baik untuk setiap profil career.

Namun kualitas rekomendasi masih dibatasi oleh kualitas dataset yang memiliki:

- jumlah skill sangat sedikit
- overlap skill yang tinggi
- hubungan career-skill yang lemah

Dengan kondisi dataset saat ini, Sentence Transformer belum memberikan peningkatan yang signifikan dibandingkan pendekatan TF-IDF.

---

## Keputusan Tim

Untuk MVP SkillMatch AI, pendekatan utama yang digunakan tetap:

```text
TF-IDF + Cosine Similarity
```

Alasan:

- lebih sederhana
- lebih ringan
- lebih mudah dijelaskan
- memberikan performa yang sebanding pada dataset saat ini

Sentence Transformer tetap disimpan sebagai jalur pengembangan lanjutan apabila di masa depan tersedia dataset yang lebih kaya dan realistis.

---

## Future Work

Beberapa pengembangan yang direkomendasikan:

1. Menggunakan dataset career yang lebih realistis.
2. Menambah jumlah skill dan career domain.
3. Menambahkan job description sebagai sumber informasi tambahan.
4. Fine-tuning Sentence Transformer pada domain career recommendation.
5. Mengembangkan hybrid recommendation system.
6. Menggabungkan semantic similarity dengan rule-based recommendation.

---

## SkillMatch AI — Capstone Project PJK-GM002
