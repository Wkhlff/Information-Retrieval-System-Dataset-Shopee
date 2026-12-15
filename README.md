# Sistem Information Retrieval Produk Elektronik Shopee

Proyek ini mengimplementasikan sistem **Information Retrieval (IR)** sederhana untuk mencari produk elektronik berdasarkan judul produk dari dataset Shopee. Sistem menyediakan dua pendekatan pencarian, yaitu **Boolean Retrieval** dan **Vector Space Model (VSM)** menggunakan pembobotan **TF-IDF** serta perhitungan **Cosine Similarity**.

Implementasi dan demonstrasi sistem tersedia dalam notebook `InformationRetrievalSystem.ipynb`.

## Fitur Utama

- Persiapan dataset produk elektronik.
- Preprocessing teks berbahasa Indonesia.
- Pencarian menggunakan Boolean Retrieval.
- Pencarian berbasis kemiripan menggunakan TF-IDF dan Cosine Similarity.
- Pengurutan hasil pencarian dan penampilan Top-5 atau Top-10.
- Penanganan hasil dengan skor yang sama (*tie-breaking*).
- Validasi perhitungan manual TF-IDF dan Cosine Similarity terhadap hasil program.

## Metode yang Digunakan

### 1. Dataset Preparation

Dataset dibaca dari file `Elektronik.csv`. Kolom `ProductName` digunakan sebagai judul sekaligus konten dokumen yang dicari. Baris tanpa nama produk dan judul produk duplikat dihapus. Setiap dokumen kemudian diberi ID, misalnya `D001`, `D002`, dan seterusnya.

Informasi harga, rating, lokasi, diskon, dan jumlah produk terjual juga disiapkan sebagai metadata. Metadata jumlah terjual dan rating digunakan sebagai kriteria tambahan ketika terdapat hasil dengan skor kemiripan yang sama.

### 2. Text Preprocessing

Teks judul produk diproses melalui tahapan berikut:

1. **Case folding** — mengubah teks menjadi huruf kecil dan menormalkan karakter Unicode.
2. **Normalisasi** — menyeragamkan variasi ejaan, istilah, satuan, dan beberapa penulisan yang berbeda. Contohnya, `vacum` menjadi `vacuum` dan `camera` menjadi `kamera`.
3. **Tokenisasi** — memecah teks menjadi token atau kata.
4. **Stopword removal** — menghapus kata umum dan kata domain yang dianggap kurang membantu pencarian. Kata `tanpa` tetap dipertahankan karena dapat mengubah makna, misalnya pada frasa “tanpa kabel”.
5. **Stemming** — mengubah kata berbahasa Indonesia ke bentuk dasarnya menggunakan pustaka Sastrawi. Angka dan kode model tidak di-stem.

Notebook juga menampilkan contoh perubahan teks pada setiap tahap dan pengaruh preprocessing terhadap jumlah kosakata serta total token.

### 3. Boolean Retrieval

Boolean Retrieval menggunakan *inverted index* untuk menyimpan hubungan antara term dan dokumen yang memuat term tersebut.

Operator yang didukung:

| Operator | Fungsi |
|---|---|
| `AND` | Mengambil dokumen yang memenuhi kedua kondisi. |
| `OR` | Mengambil dokumen yang memenuhi salah satu kondisi. |
| `NOT` | Mengecualikan dokumen yang memenuhi kondisi. |
| `( ... )` | Mengelompokkan ekspresi menggunakan tanda kurung. |

Contoh query:

```text
setrika AND uap
pompa OR antena
stop AND kontak AND NOT kabel
(blender AND philips) OR miyako
```

Dokumen hasil Boolean Retrieval tidak diberi peringkat berdasarkan tingkat relevansi. Hasil ditampilkan berdasarkan ID dokumen.

### 4. Vector Space Model (TF-IDF + Cosine Similarity)

VSM merepresentasikan query dan dokumen sebagai vektor berbobot. Bobot term dihitung menggunakan:

- **TF (Term Frequency):** frekuensi kemunculan term dalam dokumen.
- **IDF (Inverse Document Frequency):** mengukur tingkat kelangkaan term dalam koleksi dokumen.
Semakin tinggi skor Cosine Similarity, semakin mirip dokumen dengan query berdasarkan term yang digunakan.

### 5. Ranking dan Top-k Retrieval

Hasil pencarian VSM diurutkan berdasarkan kriteria berikut:

1. Skor Cosine Similarity tertinggi.
2. Jumlah term query yang cocok terbanyak.
3. Jumlah produk terjual terbanyak.
4. Rating tertinggi.
5. ID dokumen menaik sebagai urutan terakhir.

Sistem menyediakan pilihan hasil **Top-5** dan **Top-10**.

## Struktur Proyek

```text
.
├── InformationRetrievalSystem.ipynb
├── Elektronik.csv
├── requirements.txt
└── README.md
```

# Sumber Dataset
Dataset: https://www.kaggle.com/datasets/alifiaganjaraharja/shopee-indonesian-e-commerce-mall-category