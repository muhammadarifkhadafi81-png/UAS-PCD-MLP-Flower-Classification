# Klasifikasi Citra Bunga Menggunakan Jaringan Saraf Tiruan Multi-Layer Perceptron (MLP)

Proyek ini disusun sebagai pemenuhan Tugas Ujian Akhir Semester (UAS) mata kuliah **Pengolahan Citra Digital (SIF202)**. Proyek ini fokus pada implementasi dan pengujian model klasifikasi citra 5 varietas bunga memanfaatkan arsitektur *Multi-Layer Perceptron* (MLP).

## 👤 Identitas Mahasiswa
* **Nama Lengkap:** Muhammad Arif Khadafi
* **NIM:** 24146081
* **Mata Kuliah:** Pengolahan Citra Digital (SIF202)
* **Dosen Pengampu:** Teuku Rizky Noviandy, S.Kom., M.Kom.

## 📊 Dataset & Preprocessing
Dataset yang digunakan terdiri dari 5 kelas target: **Daisy, Dandelion, Rose, Sunflower, dan Tulip**. 
Proses ekstraksi fitur dilakukan dengan meratakan dimensi (*flattening*) citra gambar mentah menjadi vektor 1D berukuran 64x64, serta melakukan normalisasi nilai piksel ke rentang `[0, 1]`.

## 🛠️ Struktur Implementasi Kode (Jupyter Notebook)
Seluruh eksperimen dijalankan secara terstruktur dalam 6 sel pada file notebook yang telah di-upload:
* **Sel 1 (Markdown):** Informasi identitas resmi mahasiswa dan deskripsi tugas UAS.
* **Sel 2 (Code):** Proses *import library*, *data loading*, *resizing* ke 64x64, *flattening*, dan normalisasi.
* **Sel 3 (Code):** Pembagian dataset menjadi 80% Data Latih dan 20% Data Uji dengan `random_state=24146081` (Kunci NIM Mahasiswa).
* **Sel 4 (Code):** Proses instansiasi arsitektur `MLPClassifier` (100, 50 neuron, aktivasi ReLU, solver Adam) beserta proses *training*.
* **Sel 5 (Code):** Evaluasi performa model menggunakan *Classification Report* berformat 4 angka desimal.
* **Sel 6 (Code):** Visualisasi grafis grid matriks 5x5 berisi 25 sampel acak hasil prediksi data uji (Teks Hijau = Benar, Teks Merah = Meleset).

## 🚀 Cara Menjalankan Kode
1. Pastikan pustaka prasyarat telah terinstall di lingkungan lokal Anda:
   ```bash
   pip install opencv-python numpy scikit-learn matplotlib
