# Dokumentasi Penggunaan Kecerdasan Buatan (AI-USAGE.md)

**Nama Proyek:** Implementasi dan Komparasi Algoritma Supervised Learning untuk Prediksi Risiko Penyakit Kardiovaskular  
**Anggota Kelompok:**  
1. Arya Lingga Abimanyu (2515520037)  
2. Abiyyu Hamam Muazib ([Isi NIM])  
**Mata Kuliah:** Machine Learning / Supervised Learning  
**Dosen Pengampu:** Pak Hedri  

---

## 1. Pernyataan Transparansi Akademik
Dokumen ini disusun sebagai bentuk integritas dan transparansi akademik dalam pemanfaatan perangkat bantu berbasis *Generative AI* selama pengerjaan tugas Ujian Tengah Semester (UTS). Seluruh keputusan metodologis, pengunduhan dan validasi dataset asli dari Kaggle, eksekusi eksperimen pada lingkungan lokal Visual Studio Code, verifikasi keluaran statistik, serta pengelolaan repositori GitHub dilakukan secara langsung dan diverifikasi sepenuhnya oleh anggota kelompok.

---

## 2. Daftar Perangkat AI yang Digunakan
| Nama Perangkat AI | Penyedia | Tujuan Penggunaan |
| :--- | :--- | :--- |
| **Gemini** | Google | Pencarian referensi kasus & paper rujukan yang memenuhi kriteria UTS, penyusunan struktur kerangka kode Jupyter Notebook, pemecahan masalah instalasi pustaka Python (`ModuleNotFoundError`), serta penyusunan draf dokumentasi (`README.md`, laporan akademik, naskah slide presentasi, dan `AI-USAGE.md`). |

---

## 3. Rincian Riwayat Interaksi & Kontribusi AI per Tahap Pengerjaan

### Tahap 1: Pemilihan Kasus, Dataset, dan Paper Rujukan
* **Kebutuhan Pengguna:** Memilih satu kasus *supervised learning* dari Kaggle/NCBI dengan syarat minimal > 1.000 baris, ≥ 5 kolom, serta memiliki paper penelitian rujukan.
* **Bantuan AI:** Memberikan rekomendasi kasus *Cardiovascular Disease Dataset* (70.000 baris, 13 kolom) beserta rujukan paper ilmiah *Maiga, Hungilo, & Pranowo (2019), IEEE ICAIIT*.
* **Verifikasi & Tindakan Manusia:** Anggota kelompok memverifikasi ketersediaan dataset pada situs Kaggle, mengunduh file `cardio_train.csv` secara mandiri, dan memastikan kecocokan kolom dengan spesifikasi tugas.

### Tahap 2: Implementasi Kode Jupyter Notebook & Debugging Lingkungan
* **Kebutuhan Pengguna:** Menyusun kode pemodelan *supervised learning* sesuai metodologi paper rujukan pada Visual Studio Code serta mengatasi kendala teknis saat eksekusi sel.
* **Bantuan AI:**
  * Menyediakan kerangka kode Python untuk tahapan *data cleaning* (penyaringan pencilan tekanan darah sistolik/diastolik), *feature engineering* (`age_years` dan `bmi`), pembagian data terstratifikasi 80:20, standarisasi fitur, serta pelatihan 4 model (*Logistic Regression*, *Decision Tree*, *Random Forest*, dan *Gradient Boosting*).
  * Membantu mengidentifikasi kesalahan tipe sel (`Plain Text` menjadi `Python`) serta memberikan perintah instalasi dependensi (`%pip install pandas numpy matplotlib seaborn scikit-learn`) saat muncul galat `ModuleNotFoundError: No module named 'pandas'`.
* **Verifikasi & Tindakan Manusia:** Anggota kelompok menjalankan seluruh sel kode secara lokal di VS Code, memeriksa konsistensi grafik *Heatmap Korelasi*, *Confusion Matrix*, *Kurva ROC-AUC*, dan *Feature Importance*, serta menyimpan hasil eksekusi ke dalam `UTS_Cardiovascular.ipynb`.

### Tahap 3: Pengelolaan Repositori GitHub & Penyusunan Dokumentasi
* **Kebutuhan Pengguna:** Mengunggah berkas proyek ke GitHub serta menyusun dokumen pendukung berupa `README.md`, laporan akademik (`laporan/laporan.pdf`), naskah slide presentasi, dan log penggunaan AI.
* **Bantuan AI:** Menyusun panduan unggah repositori ke GitHub dan merancang struktur dokumen pelaporan akademik berdasarkan metrik evaluasi eksperimen.
* **Verifikasi & Tindakan Manusia:** Anggota kelompok mengunggah berkas ke repositori GitHub publik, memeriksa keterbacaan render file `.ipynb` di peramban, serta menyesuaikan seluruh identitas kelompok (Nama dan NIM) pada setiap dokumen.

---

## 4. Ringkasan Audit Kode dan Validasi Hasil
1. **Bebas Fabrikasi Data:** Seluruh data yang diproses berasal langsung dari berkas resmi `cardio_train.csv` (70.000 baris × 13 kolom) tanpa data sintetis buatan AI.
2. **Reproduksibilitas:** Penggunaan parameter `random_state=42` pada tahap `train_test_split` dan inisialisasi algoritma menjamin hasil pemodelan dapat direproduksi ulang secara konsisten oleh dosen pengampu.
3. **Tanggung Jawab Penuh:** Anggota kelompok memahami alur logika setiap baris kode dalam `UTS_Cardiovascular.ipynb` dan siap mempresentasikan hasil analisis pada sesi evaluasi UTS.