# Klasifikasi Ujaran Kebencian terhadap Kelompok Rentan di Media Sosial Menggunakan Metode Long Short-Term Memory (LSTM) untuk Mendukung SDGs 10

## Identitas Kelompok

**Nama Kelompok: KELOMPOK SDGs 10**

**Program Studi:** Ilmu Komputer  
**Fakultas:** Ilmu Komputer  
**Universitas:** Universitas Halu Oleo

### Anggota Kelompok

| No. | Nama Anggota | NIM | Tanggung Jawab |
|---|---|---|---|
| 1 | Muh Azriel Fabian | F1G125064 | Pengembangan dan optimasi model LSTM |
| 2 | Muh Aimar Razak | F1G125013 | Pengumpulan dataset dan preprocessing |
| 3 | Padia | F1G125070 | Evaluasi model dan dokumentasi hasil |

---

## 1. Deskripsi Proyek

Proyek ini merupakan penelitian di bidang Natural Language Processing (NLP) yang bertujuan mengembangkan model klasifikasi ujaran kebencian (*hate speech*) terhadap kelompok rentan di media sosial menggunakan metode **Long Short-Term Memory (LSTM)**.

Media sosial menjadi sarana komunikasi dan penyampaian pendapat bagi masyarakat. Namun, penggunaannya juga dapat menjadi tempat penyebaran ujaran kebencian yang berpotensi menimbulkan diskriminasi terhadap kelompok tertentu.

Melalui penelitian ini, dikembangkan model pembelajaran mendalam (*deep learning*) yang mampu mempelajari pola teks dan mengklasifikasikan unggahan berdasarkan kategori ujaran kebencian terhadap kelompok.

Penelitian ini diharapkan dapat mendukung terciptanya lingkungan digital yang lebih inklusif, aman, dan bebas diskriminasi.

## 2. Tujuan Penelitian

Tujuan penelitian ini adalah:

1. Mengembangkan model klasifikasi ujaran kebencian menggunakan algoritma Long Short-Term Memory (LSTM).
2. Melakukan preprocessing terhadap data teks agar dapat digunakan dalam proses pelatihan model.
3. Mengidentifikasi pola bahasa yang berkaitan dengan ujaran kebencian terhadap kelompok rentan.
4. Mengevaluasi kinerja model berdasarkan data pengujian.
5. Mendukung pencapaian Sustainable Development Goals (SDGs) 10, yaitu Berkurangnya Kesenjangan.

## 3. Keterkaitan dengan SDGs 10

Penelitian ini mendukung **SDGs 10: Reduced Inequalities (Berkurangnya Kesenjangan)**.

Fokus penelitian adalah membantu mengidentifikasi ujaran kebencian yang ditujukan kepada kelompok rentan di media sosial. Pengembangan model klasifikasi ini diharapkan menjadi salah satu pendekatan teknologi untuk meningkatkan kesadaran terhadap diskriminasi dan mendorong terciptanya ruang digital yang lebih inklusif.

## 4. Dataset

Dataset yang digunakan adalah **Indonesian Abusive and Hate Speech Twitter Text**, yaitu kumpulan data teks berbahasa Indonesia yang berasal dari media sosial Twitter.

Dataset memiliki beberapa atribut, antara lain:

| Atribut | Keterangan |
|---|---|
| Tweet | Teks unggahan atau komentar |
| HS_Group | Label ujaran kebencian terhadap kelompok |
| HS_Individual | Label ujaran kebencian terhadap individu |
| HS_Religion | Label ujaran kebencian terkait agama |
| HS_Race | Label ujaran kebencian terkait ras |
| HS_Physical | Label ujaran kebencian terkait kondisi fisik |
| HS_Gender | Label ujaran kebencian terkait gender |

**Target klasifikasi:** `HS_Group`

**Jumlah data awal:** 13.169 baris.

File pendukung dataset:

- `data.csv`: Dataset utama.
- `abusive.csv`: Daftar kata kasar.
- `new_kamusalay.csv`: Kamus normalisasi kata tidak baku.
- `citation.bib`: Informasi referensi dataset.

## 5. Tahapan Penelitian

Penelitian dilakukan melalui beberapa tahapan berikut:

1. **Pengumpulan Dataset**  
   Menggunakan dataset ujaran kebencian berbahasa Indonesia.

2. **Pembersihan Data**  
   Menghapus data duplikat, menangani data dengan label yang bertentangan, dan memeriksa data kosong.

3. **Preprocessing Teks**  
   Melakukan normalisasi teks, mengubah huruf menjadi lowercase, menghapus URL, mention, karakter yang tidak diperlukan, serta merapikan spasi.

4. **Tokenisasi**  
   Mengubah teks menjadi urutan angka menggunakan Tokenizer.

5. **Padding**  
   Menyamakan panjang setiap urutan teks agar dapat diproses oleh model.

6. **Pembagian Dataset**  
   Membagi data menjadi training, validation, dan testing dengan perbandingan 80:10:10.

7. **Pembangunan Model**  
   Mengembangkan model klasifikasi menggunakan arsitektur LSTM.

8. **Pelatihan Model**  
   Melatih model menggunakan data training dan memantau performanya melalui validation.

9. **Evaluasi Model**  
   Mengukur kinerja model menggunakan data testing.

## 6. Arsitektur Model LSTM

Model yang dikembangkan menggunakan beberapa lapisan utama:

| Lapisan | Fungsi |
|---|---|
| Input | Menerima urutan angka hasil tokenisasi dan padding |
| Embedding | Mengubah indeks kata menjadi representasi vektor |
| SpatialDropout1D | Mengurangi ketergantungan model terhadap fitur tertentu |
| LSTM | Mempelajari pola dan hubungan antarurutan kata |
| Dropout | Membantu mengurangi overfitting |
| Dense | Menghasilkan nilai prediksi klasifikasi |
| Sigmoid | Menghasilkan probabilitas untuk klasifikasi biner |

### Konfigurasi Model

- Embedding Dimension: 64
- LSTM Units: 32
- Spatial Dropout: 0.4
- Dropout: 0.4
- Optimizer: Adam
- Learning Rate: 0.001
- Loss Function: Binary Crossentropy
- Output Activation: Sigmoid

Model menggunakan dua kelas target:

- `0`: Bukan ujaran kebencian terhadap kelompok.
- `1`: Ujaran kebencian terhadap kelompok.

## 7. Evaluasi Model

Evaluasi dilakukan menggunakan data testing yang tidak digunakan selama proses pelatihan.

Metrik evaluasi yang digunakan:

- **Accuracy:** Mengukur proporsi prediksi yang benar.
- **Precision:** Mengukur ketepatan prediksi kelas positif.
- **Recall:** Mengukur kemampuan model menemukan data kelas positif.
- **F1-Score:** Menggabungkan precision dan recall.
- **Confusion Matrix:** Menampilkan perbandingan hasil prediksi dengan label sebenarnya.

Hasil evaluasi akan ditambahkan berdasarkan pengujian model pada data testing.

## 8. Struktur Repository

```text
klasifikasi-hate-speech-lstm/
│
├── Model-LSTM/
│   ├── Klasifikasi_Hate_Speech_LSTM.ipynb
│   ├── optimized_lstm_model.keras
│   └── tokenizer.pickle
│
├── Dataset-Preprocessing/
│   ├── data.csv
│   ├── abusive.csv
│   ├── new_kamusalay.csv
│   ├── preprocessing.ipynb
│   ├── README.md
│   └── citation.bib
│
├── Evaluasi-Dokumentasi/
│   ├── evaluasi_model.ipynb
│   ├── classification_report.txt
│   ├── confusion_matrix.png
│   ├── hasil_prediksi.csv
│   └── dokumentasi-hasil.md
│
└── README.md
```

*Catatan: Struktur tersebut merupakan struktur target repository. File pada folder Dataset-Preprocessing dan Evaluasi-Dokumentasi disesuaikan dengan hasil pekerjaan anggota masing-masing.*

## 9. Teknologi yang Digunakan

| Teknologi | Kegunaan |
|---|---|
| Python | Bahasa pemrograman utama |
| Google Colab / Jupyter Notebook | Lingkungan pengembangan dan eksperimen |
| Pandas | Pengolahan dataset |
| NumPy | Operasi numerik |
| Scikit-learn | Pembagian data dan evaluasi |
| TensorFlow / Keras | Pembangunan dan pelatihan model LSTM |
| Matplotlib | Visualisasi hasil evaluasi |
| Git & GitHub | Pengelolaan kode dan kolaborasi |

## 10. Pembagian Tugas Anggota

| Anggota | Tanggung Jawab |
|---|---|
| Muh Azriel Fabian | Pengembangan dan optimasi model LSTM |
| Muh Aimar Razak | Pengumpulan dataset dan preprocessing |
| Padia | Evaluasi model dan dokumentasi hasil |

## 11. Cara Menggunakan Model

1. Clone repository:

   ```bash
   git clone https://github.com/elwaa27/klasifikasi-hate-speech-lstm.git
   ```

2. Masuk ke folder proyek:

   ```bash
   cd klasifikasi-hate-speech-lstm
   ```

3. Buka folder `Model-LSTM`.

4. Jalankan notebook `Klasifikasi_Hate_Speech_LSTM.ipynb` menggunakan Google Colab atau Jupyter Notebook.

5. Ikuti urutan proses pada notebook untuk memahami preprocessing, pelatihan, dan penggunaan model.

## 12. Batasan Penelitian

Penelitian ini memiliki beberapa batasan:

- Dataset yang digunakan berfokus pada teks berbahasa Indonesia.
- Target klasifikasi yang digunakan adalah `HS_Group`.
- Model melakukan klasifikasi berdasarkan pola yang dipelajari dari dataset.
- Hasil klasifikasi merupakan prediksi model dan bukan penilaian hukum atau keputusan final mengenai suatu pernyataan.
- Kualitas prediksi bergantung pada kualitas dan karakteristik dataset yang digunakan.

## 13. Referensi

Dataset: **Indonesian Abusive and Hate Speech Twitter Text**.

Informasi referensi lebih lanjut dapat dilihat pada file `citation.bib` yang terdapat dalam folder `Dataset-Preprocessing`.

---

**KELOMPOK SDGs 10**  
Program Studi Ilmu Komputer  
Universitas Halu Oleo

**Topik:** Klasifikasi Ujaran Kebencian terhadap Kelompok Rentan  
**Metode:** Long Short-Term Memory (LSTM)  
**Fokus:** SDGs 10 – Reduced Inequalities (Berkurangnya Kesenjangan)