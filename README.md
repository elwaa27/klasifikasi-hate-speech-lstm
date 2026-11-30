# Klasifikasi Ujaran Kebencian terhadap Kelompok Rentan Menggunakan LSTM

## Deskripsi Proyek

Proyek ini mengembangkan model *Natural Language Processing* (NLP) untuk mengklasifikasikan teks media sosial ke dalam dua kategori, yaitu:

- **Bukan HS Group (0):** teks yang tidak dikategorikan sebagai ujaran kebencian terhadap kelompok.
- **HS Group (1):** teks yang dikategorikan sebagai ujaran kebencian terhadap kelompok.

Penelitian ini menggunakan metode **Long Short-Term Memory (LSTM)** dan diarahkan untuk mendukung **SDGs 10: Berkurangnya Kesenjangan**.

## Tujuan

1. Mengolah teks media sosial agar dapat digunakan sebagai masukan model.
2. Membangun model klasifikasi ujaran kebencian menggunakan LSTM.
3. Membandingkan performa model awal (*baseline*) dengan model LSTM teroptimasi.
4. Menganalisis hasil klasifikasi menggunakan metrik evaluasi.

## Dataset

Dataset yang digunakan adalah **Indonesian Abusive and Hate Speech Twitter Text**.

- Kolom teks masukan: `Tweet`
- Label target: `HS_Group`
- Label `0`: Bukan HS Group
- Label `1`: HS Group

Dataset awal berisi 13.169 baris dan 13 kolom. Setelah pembersihan duplikasi dan data dengan label yang bertentangan, dataset berjumlah 13.018 baris. Setelah preprocessing dan penghapusan teks kosong, data yang digunakan berjumlah 13.012 baris.

Berkas dataset dan kamus pendukung disimpan di folder `Dataset-Preprocessing/`.

## Tahapan Preprocessing

Tahapan preprocessing teks meliputi:

1. Normalisasi Unicode.
2. Mengubah teks menjadi huruf kecil (*lowercase*).
3. Menghapus URL.
4. Menghapus mention.
5. Menghapus karakter selain huruf dan spasi.
6. Menghapus spasi berlebih.
7. Mengubah teks menjadi urutan angka menggunakan tokenizer.
8. Melakukan *padding* dengan panjang maksimum 39 token.

Pembagian data menggunakan rasio 80:10:10 secara stratified:

| Data | Jumlah |
|---|---:|
| Training | 10.409 |
| Validation | 1.301 |
| Testing | 1.302 |
| **Total** | **13.012** |

## Model LSTM

Penelitian membandingkan model baseline dan model teroptimasi.

Arsitektur model teroptimasi:

1. Input dengan panjang 39 token.
2. Embedding dengan dimensi 64.
3. SpatialDropout1D sebesar 0,4.
4. LSTM dengan 32 unit.
5. Dropout sebesar 0,4.
6. Dense dengan 1 neuron dan aktivasi sigmoid.

Model teroptimasi memiliki **1.547.425 parameter**. Berkas model dan tokenizer disimpan di folder `Model-LSTM/`.

## Hasil Evaluasi

Berikut ringkasan angka hasil pengujian yang digunakan dalam laporan penelitian:

| Metrik | Baseline | LSTM Teroptimasi |
|---|---:|---:|
| Accuracy | 82,64% | 84,49% |
| Precision (HS Group) | 45,57% | 49,07% |
| Recall (HS Group) | 75,63% | 67,01% |
| F1-score (HS Group) | 56,87% | 56,65% |
| Jumlah parameter | 2.440.705 | 1.547.425 |

Model teroptimasi memperoleh accuracy dan precision yang lebih tinggi serta jumlah parameter yang lebih sedikit. Recall dan F1-score kelas HS Group sedikit lebih rendah dibandingkan model baseline. Karena itu, hasil perlu dibaca dengan mempertimbangkan keseimbangan antar-metrik, terutama pada kelas HS Group.

## Struktur Repository

```text
klasifikasi-hate-speech-lstm/
├── Model-LSTM/
│   ├── Klasifikasi_Hate_Speech_LSTM_diperbaiki_final(1).ipynb
│   ├── optimized_lstm_model.keras
│   └── tokenizer.pickle
│
├── Dataset-Preprocessing/
│   ├── data.csv
│   ├── abusive.csv
│   ├── new_kamusalay.csv
│   ├── README.md
│   └── citation.bib
│
├── Evaluasi-Dokumentasi/
│   ├── evaluasi_model.ipynb
│   ├── classification_report.txt
│   ├── confusion_matrix.png
│   └── hasil_prediksi.csv
│
└── README.md
```

Nama atau isi berkas pada setiap folder dapat disesuaikan dengan berkas final yang benar-benar dikumpulkan oleh masing-masing anggota.

## Cara Menjalankan

Notebook penelitian dikembangkan menggunakan Google Colab. Untuk menjalankannya:

1. Buka Google Colab.
2. Unggah atau buka notebook dari folder `Model-LSTM/`.
3. Siapkan dataset sesuai lokasi berkas yang digunakan di notebook.
4. Jalankan sel notebook secara berurutan.
5. Pastikan model, tokenizer, dan data pengujian berasal dari eksperimen yang sama saat melakukan evaluasi atau prediksi.

## Pembagian Kontribusi

Repository ini dikerjakan oleh tiga anggota dengan pembagian umum:

- **Model LSTM:** pengembangan dan penyimpanan model.
- **Dataset dan Preprocessing:** pengelolaan dataset serta tahapan pembersihan teks.
- **Evaluasi dan Dokumentasi:** pengujian, visualisasi, dan analisis hasil model.

Tambahkan nama dan identitas seluruh anggota pada bagian ini sesuai data kelompok.

## Catatan

- Model ini merupakan proyek penelitian/akademik, bukan alat untuk menetapkan kebenaran atau memberi penilaian mutlak terhadap seseorang.
- Hasil klasifikasi dapat keliru dan perlu ditafsirkan secara hati-hati.
- Pastikan penggunaan dataset mengikuti ketentuan sumber dataset dan cantumkan sitasi yang sesuai.
