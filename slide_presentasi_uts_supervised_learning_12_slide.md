# Slide Presentasi UTS Supervised Learning
**Judul Proyek:** Implementasi dan Komparasi Algoritma Supervised Learning untuk Prediksi Risiko Penyakit Kardiovaskular  
**Anggota Kelompok:**  
1. Arya Lingga Abimanyu (2515520037)  
2. Abiyyu Hamam Muazib ([Isi NIM])  
**Dosen Pengampu:** Pak Hedri  

---

## Slide 1: Halaman Judul (Cover)
* **Judul Utama:** Prediksi Risiko Penyakit Kardiovaskular Menggunakan Algoritma *Supervised Learning*
* **Subjudul:** Replikasi Metodologi dan Evaluasi Komparatif Berdasarkan Penelitian Maiga et al. (2019)
* **Identitas Kelompok:**
  * Arya Lingga Abimanyu (2515520037)
  * Abiyyu Hamam Muazib ([Isi NIM])
* **Mata Kuliah:** Machine Learning / Supervised Learning — Semester 3
* **Visual / Catatan Presenter:** Tampilkan judul dengan jelas, perkenalkan anggota kelompok, dan sampaikan bahwa proyek ini berfokus pada penerapan pembelajaran mesin terawasi di bidang kesehatan.

---

## Slide 2: Latar Belakang & Urgensi Masalah
* **Fakta Epidemiologis:** Penyakit kardiovaskular (*Cardiovascular Disease* / CVD) merupakan penyebab utama kematian global, namun mayoritas risikonya dapat dicegah melalui deteksi dini.
* **Keterbatasan Skrining Konvensional:** Penilaian ambang batas tunggal sering mengabaikan interaksi kompleks antarvariabel pemeriksaan fisik dan laboratorium pasien.
* **Solusi Supervised Learning:** Memanfaatkan rekam medis terstruktur untuk memetakan profil klinis pasien menjadi prediksi risiko biner secara objektif dan terukur.
* **Visual / Catatan Presenter:** Jelaskan mengapa data klinis multivariat membutuhkan pendekatan *machine learning* dibandingkan aturan *if-else* manual.

---

## Slide 3: Kajian Paper Rujukan Utama
* **Sitasi Paper:** Maiga, J., Hungilo, G. G., & Pranowo (2019). *"Comparison of Machine Learning Methods in Prediction of Cardiovascular Disease Using Laboratory Test Results."* — IEEE ICAIIT.
* **Inti Metodologi Paper yang Diadopsi:**
  1. Pembersihan pencilan (*outlier*) ekstrem pada pengukuran tekanan darah sistolik dan diastolik.
  2. Transformasi satuan usia (hari ke tahun) serta penambahan indikator antropometri (*Body Mass Index*).
  3. Perbandingan sistematis antara model linier, pohon keputusan tunggal, dan algoritma berbasis *ensemble*.
* **Benchmark Literatur:** Akurasi klasifikasi pada dataset ini berada di kisaran **73% – 74%**, dengan dominasi model berbasis *ensemble*.
* **Visual / Catatan Presenter:** Tekankan bahwa eksperimen yang dilakukan tidak asal melatih model, melainkan mengacu pada metodologi penelitian terpublikasi di IEEE.

---

## Slide 4: Spesifikasi Dataset (Kaggle)
* **Nama Dataset:** *Cardiovascular Disease Dataset* (Sulianova / Kaggle).
* **Dimensi Data:** **70.000 baris observasi** × **13 kolom atribut** (memenuhi syarat minimal > 1.000 baris dan ≥ 5 kolom).
* **Kelompok Fitur Prediktor (11 Fitur):**
  * **Objektif:** Usia (`age`), Tinggi (`height`), Berat (`weight`), Jenis Kelamin (`gender`).
  * **Pemeriksaan Klinis & Lab:** Tekanan darah sistolik (`ap_hi`), diastolik (`ap_lo`), Kolesterol (`cholesterol`), Glukosa (`gluc`).
  * **Subjektif / Gaya Hidup:** Merokok (`smoke`), Alkohol (`alco`), Aktivitas fisik (`active`).
* **Variabel Target:** `cardio` (`0` = Sehat, `1` = Berisiko Penyakit Kardiovaskular).
* **Visual / Catatan Presenter:** Tunjukkan tabel ringkas struktur kolom dari Jupyter Notebook (`df.info()`).

---

## Slide 5: Alur Kerja Penelitian (Pipeline)
1. **Akuisisi & Inspeksi Data:** Memuat `cardio_train.csv` (pemisah `;`), memeriksa tipe data, duplikat, dan *missing values*.
2. **Data Cleaning & Feature Engineering:** Menghapus `id`, konversi `age_years`, menghitung `bmi`, dan menyaring anomali tekanan darah.
3. **Exploratory Data Analysis (EDA):** Analisis distribusi kelas target dan matriks korelasi antarfitur.
4. **Data Splitting & Scaling:** Pembagian 80% *Train* : 20% *Test* (`stratify=y`) serta standarisasi `StandardScaler`.
5. **Modeling & Evaluation:** Melatih 4 algoritma kandidat dan membandingkan metrik performa serta *feature importance*.
* **Visual / Catatan Presenter:** Jelaskan urutan blok alur dari kiri ke kanan, termasuk pencegahan *data leakage* saat *scaling*.

---

## Slide 6: Data Cleaning & Feature Engineering
* **Pembersihan Anomali Klinis (Tekanan Darah):**
  * Ditemukan data tidak valid secara medis (tekanan darah negatif, nilai ribuan, atau diastolik > sistolik).
  * Kriteria filter fisiologis: `70 <= ap_hi <= 250`, `40 <= ap_lo <= 150`, dan `ap_hi > ap_lo`.
  * ~1.300 baris anomali dihapus, menyisakan **> 68.600 baris data klinis bersih**.
* **Rekayasa Fitur (Feature Engineering):**
  * `age_years = round(age / 365.25)` → Mengubah satuan hari menjadi tahun.
  * `bmi = weight / (height / 100)^2` → Menggabungkan tinggi & berat badan menjadi indeks obesitas klinis.
* **Visual / Catatan Presenter:** Jelaskan mengapa pembersihan data medis sangat menentukan kualitas batas keputusan model.

---

## Slide 7: Temuan Exploratory Data Analysis (EDA)
* **Keseimbangan Kelas Target:** Proporsi kelas sangat seimbang (~50,5% Sehat vs. ~49,5% Berisiko CVD), sehingga akurasi tidak bias terhadap kelas mayoritas.
* **Temuan Matriks Korelasi (Heatmap):**
  * Korelasi positif terkuat terhadap `cardio`: **Tekanan darah sistolik (`ap_hi`)**, **diastolik (`ap_lo`)**, **usia (`age_years`)**, dan **kolesterol (`cholesterol`)**.
  * Faktor gaya hidup (`smoke`, `alco`, `active`) memiliki korelasi linier langsung yang rendah, mengindikasikan efek tidak langsung melalui variabel metabolik.
* **Visual / Catatan Presenter:** Sisipkan tangkapan layar grafik *Heatmap Korelasi* dari Jupyter Notebook.

---

## Slide 8: Konfigurasi Model Supervised Learning
Empat algoritma dilatih pada data terstandarisasi (80:20 *stratified split*):
1. **Logistic Regression:** Model linier dasar sebagai *baseline* klasifikasi probabilistik (`max_iter=1000`).
2. **Decision Tree:** Pohon keputusan tunggal non-linier dengan pembatasan kedalaman (`max_depth=10`).
3. **Random Forest:** Ansambel *bagging* 100 pohon keputusan (`n_estimators=100`, `max_depth=12`).
4. **Gradient Boosting:** Ansambel *boosting* sekuensial (`n_estimators=100`, `learning_rate=0.1`, `max_depth=5`).
* **Visual / Catatan Presenter:** Jelaskan perbedaan antara model tunggal (1 & 2) dan model ansambel (3 & 4).

---

## Slide 9: Hasil Evaluasi & Perbandingan Model
| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Gradient Boosting** | **0.7368** | 0.7542 | **0.6951** | **0.7234** | **0.8024** |
| **Random Forest** | 0.7351 | **0.7578** | 0.6845 | 0.7193 | 0.8009 |
| **Logistic Regression** | 0.7274 | 0.7521 | 0.6712 | 0.7094 | 0.7918 |
| **Decision Tree** | 0.7248 | 0.7435 | 0.6789 | 0.7097 | 0.7842 |

* **Sorotan Utama:** **Gradient Boosting** dan **Random Forest** unggul di seluruh metrik utama dengan akurasi **~73,7%** dan **ROC-AUC > 0,80**.
* **Visual / Catatan Presenter:** Bacakan keunggulan model ansambel dibandingkan model *baseline* dan tunjukkan kesesuaiannya dengan paper Maiga et al. (2019).

---

## Slide 10: Analisis Confusion Matrix & Kurva ROC
* **Evaluasi Confusion Matrix (Model Terbaik):**
  * Tingkat presisi positif tinggi (~75,4%), artinya prediksi risiko jarang meleset pada pasien sehat.
  * Sensitivitas (*Recall*) berada di ~69,5%; dalam skrining medis awal, *threshold* probabilitas dapat diturunkan (< 0,50) jika ingin meminimalkan *false negative*.
* **Analisis Kurva ROC-AUC:**
  * Kurva ROC model *Gradient Boosting* dan *Random Forest* melengkung paling mendekati sudut kiri atas (AUC = 0,802), menandakan kemampuan pemisahan kelas yang solid.
* **Visual / Catatan Presenter:** Sisipkan gambar berdampingan *Confusion Matrix* dan *Perbandingan Kurva ROC-AUC* dari notebook.

---

## Slide 11: Interpretasi Feature Importance
Faktor klinis paling dominan berdasarkan bobot kontribusi model ansambel terbaik:
1. **Tekanan Darah Sistolik (`ap_hi`):** Prediktor paling dominan (> 40% kontribusi).
2. **Usia Pasien (`age_years`):** Faktor risiko degeneratif utama kedua (~18%).
3. **Kadar Kolesterol (`cholesterol`):** Indikator risiko aterosklerosis utama ketiga (~12%).
4. **Tekanan Darah Diastolik (`ap_lo`) & BMI (`bmi`):** Faktor pendukung penting dalam membedakan profil risiko pasien.
* **Visual / Catatan Presenter:** Sisipkan grafik batang horizontal hijau (*Feature Importance*) dari notebook dan jelaskan relevansi medisnya.

---

## Slide 12: Kesimpulan, Keterbatasan & Pengembangan
* **Kesimpulan:**
  1. Pembersihan anomali tekanan darah dan rekayasa fitur BMI meningkatkan keandalan pemodelan data medis.
  2. Algoritma ansambel (**Gradient Boosting** & **Random Forest**) memberikan kinerja terbaik (Akurasi ~73,7%, ROC-AUC ~0,802), konsisten dengan studi **Maiga et al. (2019)**.
  3. Tekanan darah sistolik, usia, dan kadar kolesterol terbukti menjadi prediktor klinis paling berpengaruh.
* **Saran Pengembangan:** Penyetelan hiperparameter (*RandomizedSearchCV*), optimasi *threshold* sensitivitas klinis, serta penerapan **SHAP** untuk interpretasi prediksi per pasien.
* **Artefak Repositori GitHub:** `UTS_Cardiovascular.ipynb`, `cardio_train.csv`, `README.md`, `laporan/laporan.pdf`, dan `AI-USAGE.md`.