# SkillMatch AI — Sentence Transformer Experiment

## 📌 Deskripsi

Folder ini berisi eksperimen pengembangan lanjutan untuk meningkatkan kualitas sistem rekomendasi karir pada SkillMatch AI menggunakan pendekatan **Sentence Transformer**.

Implementasi saat ini pada SkillMatch AI masih menggunakan:

- TF-IDF Vectorization
- Cosine Similarity
- Content-Based Recommendation

Pendekatan tersebut cukup efektif untuk dataset saat ini, namun masih memiliki keterbatasan karena bergantung pada pencocokan kata secara eksplisit (keyword matching).

Sentence Transformer akan dieksplorasi sebagai solusi untuk memahami hubungan semantik antar skill dan career profile secara lebih baik.

---

## 🎯 Tujuan Eksperimen

Pengembangan ini bertujuan untuk:

1. Memahami makna semantik antar skill.
2. Mengurangi ketergantungan pada exact keyword matching.
3. Meningkatkan kualitas recommendation ranking.
4. Menangani sinonim dan variasi penulisan skill.
5. Menghasilkan recommendation system yang lebih fleksibel dan modern.

---

## ⚠️ Keterbatasan Pendekatan TF-IDF

Model rekomendasi saat ini menggunakan TF-IDF.

Contoh:

```text
User Skill:
machine learning

Career Profile:
artificial intelligence
```

TF-IDF akan menganggap kedua istilah tersebut berbeda karena tidak memiliki token yang sama.

Akibatnya similarity score dapat menjadi rendah meskipun secara makna kedua istilah tersebut sangat berkaitan.

---

## 🧠 Mengapa Sentence Transformer?

Sentence Transformer menghasilkan representasi vektor (embedding) yang menangkap makna suatu kalimat atau teks.

Contoh:

```text
machine learning
artificial intelligence
deep learning
```

Ketiga istilah tersebut akan berada pada posisi embedding yang berdekatan karena memiliki hubungan semantik yang kuat.

Hal ini memungkinkan sistem memberikan rekomendasi yang lebih relevan dibandingkan pendekatan berbasis keyword.

---

## 🏗️ Arsitektur yang Direncanakan

```text
User Profile
      │
      ▼
Sentence Transformer
      │
      ▼
Embedding Vector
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

## 🔬 Rencana Eksperimen

Tahap pengembangan yang direncanakan:

### 1. Dataset Analysis

Analisis ulang dataset untuk memahami:

- distribusi skill
- distribusi career
- hubungan career dan specialization
- semantic overlap antar career

---

### 2. Career Profile Embedding

Mengubah setiap career profile menjadi embedding menggunakan model Sentence Transformer.

Contoh:

```python
career_embedding = model.encode(career_profile)
```

---

### 3. User Profile Embedding

Mengubah input pengguna menjadi embedding.

Contoh:

```python
user_embedding = model.encode(user_profile)
```

---

### 4. Similarity Calculation

Menggunakan cosine similarity pada embedding.

```python
similarity_score =
cosine_similarity(
    user_embedding,
    career_embedding
)
```

---

### 5. Evaluation

Membandingkan performa:

| Metode               | Kelebihan                        |
| -------------------- | -------------------------------- |
| TF-IDF               | Cepat dan ringan                 |
| Sentence Transformer | Lebih memahami konteks dan makna |

Evaluasi dilakukan berdasarkan:

- kualitas ranking
- relevansi recommendation
- kemampuan menangani sinonim
- kualitas semantic matching

---

## 🤖 Kandidat Model

Beberapa model yang akan dieksplorasi:

### all-MiniLM-L6-v2

Keunggulan:

- ringan
- cepat
- ukuran kecil
- cocok untuk deployment

---

### all-mpnet-base-v2

Keunggulan:

- kualitas embedding lebih tinggi
- semantic understanding lebih baik

Kekurangan:

- lebih besar
- inferensi lebih lambat

---

## 📂 Struktur Folder

```text
Sentence_Transformer/
│
├── future_experiment.ipynb
├── artifacts/
└── README.md
```

---

## 🚀 Status Pengembangan

Saat ini folder ini masih berada pada tahap:

```text
Research & Experiment Planning
```

Belum digunakan pada sistem utama.

Implementasi utama SkillMatch AI masih menggunakan:

```text
TF-IDF + Cosine Similarity
```

yang tersedia pada folder:

```text
Recommendation_System/
```

---

## 📈 Target Pengembangan

Pengembangan Sentence Transformer diharapkan mampu:

- meningkatkan kualitas rekomendasi
- mengurangi semantic mismatch
- menangani sinonim skill secara otomatis
- memberikan ranking yang lebih relevan
- menjadi fondasi sistem rekomendasi generasi berikutnya

---

## 📌 Catatan

Eksperimen ini merupakan bagian dari roadmap pengembangan SkillMatch AI dan akan dilakukan setelah sistem rekomendasi berbasis TF-IDF mencapai versi stabil.

Tujuan utama eksperimen ini bukan menggantikan sistem saat ini secara langsung, tetapi mengevaluasi apakah pendekatan semantic embedding dapat memberikan peningkatan kualitas rekomendasi yang signifikan dibandingkan TF-IDF.
