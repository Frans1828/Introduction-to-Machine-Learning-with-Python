# Introduction to Machine Learning with Python

Reproduksi kode, ringkasan, dan penjelasan teori dari buku *Introduction to Machine Learning with Python: A Guide for Data Scientists* karya Andreas C. Müller dan Sarah Guido (O'Reilly).

**Tugas 3 (Enrichment for Machine Learning Classes), Individual Task**

## Identitas Mahasiswa

| Informasi | Keterangan |
|---|---|
| Nama | Fransisco Sitepu |
| NIM | 101032300004 |
| Kelas | TK 47 03 |
| Mata Kuliah | Machine Learning |
| Institusi | Telkom University |

## Daftar Notebook

| # | Chapter | Topik |
|---|---|---|
| 01 | [Introduction](./01.%20Introduction/ch01_introduction.ipynb) | Library dasar, klasifikasi iris dengan k-NN |
| 02 | [Supervised Learning](./02.%20Supervised%20Learning/ch02_supervised_learning.ipynb) | k-NN, model linear, naive Bayes, tree, ensemble, SVM, neural network |
| 03 | [Unsupervised Learning and Preprocessing](./03.%20Unsupervised%20Learning%20and%20Preprocessing/ch03_unsupervised_learning.ipynb) | Scaling, PCA, NMF, t-SNE, clustering |
| 04 | [Representing Data and Engineering Features](./04.%20Representing%20Data%20and%20Engineering%20Features/ch04_feature_engineering.ipynb) | One-hot encoding, binning, interaksi, seleksi fitur |
| 05 | [Model Evaluation and Improvement](./05.%20Model%20Evaluation%20and%20Improvement/ch05_model_evaluation.ipynb) | Cross-validation, grid search, metrik evaluasi |
| 06 | [Algorithm Chains and Pipelines](./06.%20Algorithm%20Chains%20and%20Pipelines/ch06_pipelines.ipynb) | Pipeline, kebocoran data |
| 07 | [Working with Text Data](./07.%20Working%20with%20Text%20Data/ch07_text_data.ipynb) | Bag of words, tf-idf, n-gram, stemming, LDA |
| 08 | [Wrapping Up](./08.%20Wrapping%20Up/ch08_wrapping_up.ipynb) | Dari prototipe ke produksi, A/B testing, estimator sendiri |

## Ringkasan per Chapter

### Chapter 1: Introduction
Membahas kapan machine learning lebih cocok daripada aturan yang ditulis tangan, beda supervised dan unsupervised learning, serta library yang dipakai sepanjang buku. Proyek pertamanya menebak spesies bunga iris. Dengan k-NN dan k=1, 37 dari 38 bunga uji ditebak benar.

### Chapter 2: Supervised Learning
Chapter terpanjang, isinya algoritma klasifikasi dan regresi beserta cara mengatur kerumitannya. Benang merahnya adalah overfitting. Pada data Extended Boston, regresi linear biasa mendapat R² uji 0,61, lalu naik ke 0,77 dengan Ridge atau Lasso. SVM pada data kanker naik dari 0,629 ke 0,972 setelah datanya diskalakan dan `C` disetel.

### Chapter 3: Unsupervised Learning and Preprocessing
Membahas data tanpa label: scaling, pengurangan dimensi (PCA, NMF, t-SNE), dan clustering (k-means, agglomerative, DBSCAN). Pada data berbentuk bulan sabit, DBSCAN menemukan kelompok yang benar tetapi nilai silhouette-nya paling rendah, jadi skor clustering tidak bisa dipercaya begitu saja. Contoh foto wajah di buku diganti dengan data angka tulisan tangan.

### Chapter 4: Representing Data and Engineering Features
Membahas cara menyajikan data ke model. Contoh utamanya penyewaan sepeda Citi Bike: random forest dengan waktu mentah gagal (R² -0,04), sedangkan dengan fitur jam dan hari mencapai 0,84. Model linear pun bisa mencapai 0,85 setelah fiturnya diubah ke one-hot dan diberi interaksi.

### Chapter 5: Model Evaluation and Improvement
Membahas cross-validation, grid search, dan pemilihan metrik. Contoh yang paling jelas adalah mengenali angka 9: model yang selalu menjawab "bukan 9" punya akurasi 0,896 padahal F1-nya 0.

### Chapter 6: Algorithm Chains and Pipelines
Membahas `Pipeline`, yang menggabungkan preprocessing dan model supaya cross-validation tidak bocor. Pada data acak tanpa pola, seleksi fitur di luar cross-validation memberi R² palsu 0,91, sedangkan di dalam pipeline hasilnya -0,25.

### Chapter 7: Working with Text Data
Mengubah 50.000 ulasan film IMDb menjadi angka untuk menebak sentimennya. Hitungan kata sederhana sudah mencapai akurasi uji 0,878, dan tf-idf dengan bigram dan trigram menaikkannya ke 0,904. Membuang stop words justru sedikit menurunkan akurasi. Bagian akhirnya mencari topik ulasan dengan LDA.

### Chapter 8: Wrapping Up
Penutup buku tentang hal di luar algoritma: menentukan tujuan, melibatkan manusia, menguji sistem yang sudah berjalan, dan membuat estimator sendiri. Hampir semua isinya konsep, jadi ada beberapa contoh tambahan, misalnya simulasi berapa banyak pengguna yang dibutuhkan sebuah A/B test.

## Cara Menjalankan

```bash
git clone https://github.com/Frans1828/Introduction-to-Machine-Learning-with-Python.git
cd Introduction-to-Machine-Learning-with-Python
pip install -r requirements.txt
jupyter notebook
```

Notebook dijalankan dengan Python 3.13 dan scikit-learn 1.8.0. Buku ditulis untuk versi yang jauh lebih lama, sehingga beberapa kode disesuaikan dan sebagian angkanya sedikit berbeda dari buku.

Khusus Chapter 7, unduh dulu [aclImdb_v1.tar.gz](http://ai.stanford.edu/~amaas/data/sentiment/) (84 MB) dan simpan di folder `data/` tanpa diekstrak.

## Dataset

| File | Dipakai di |
|---|---|
| `boston_house_prices.csv` | Chapter 2, 4, 6 |
| `ram_price.csv` | Chapter 2 |
| `adult.data`, `citibike.csv` | Chapter 4 |

Dataset lain (iris, breast cancer, digits) sudah tersedia di scikit-learn.

## Referensi

- Müller, A. C., & Guido, S. *Introduction to Machine Learning with Python*. O'Reilly Media.
- Kode resmi buku: https://github.com/amueller/introduction_to_ml_with_python
- Dokumentasi scikit-learn: https://scikit-learn.org/stable/
