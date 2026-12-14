# Prediksi Penyakit Kardiovaskular Menggunakan Machine Learning (UTS Supervised Learning)

**Anggota Kelompok:**
1. Arya Lingga Abimanyu (251552010037)
2. Abiyyu Hamam Muazib ([251552010011])

**Mata Kuliah:** Machine Learning / Data Science  

---

## 1. Deskripsi Kasus
Proyek ini mengimplementasikan model *supervised learning* (klasifikasi biner) untuk memprediksi risiko penyakit kardiovaskular (`cardio`: 1 = berisiko, 0 = sehat) berdasarkan data pemeriksaan fisik, hasil laboratorium (kolesterol, glukosa), dan gaya hidup pasien.

## 2. Spesifikasi Dataset
* **Sumber:** [Cardiovascular Disease Dataset - Kaggle](https://www.kaggle.com/datasets/sulianova/cardiovascular-disease-dataset)
* **Dimensi:** 70.000 baris data dan 13 kolom atribut (memenuhi syarat minimal > 1.000 baris dan >= 5 kolom).
* **Fitur Utama:** Usia (`age`), Tinggi & Berat Badan (dikonversi menjadi `BMI`), Tekanan Darah Sistolik (`ap_hi`) & Diastolik (`ap_lo`), Kolesterol (`cholesterol`), Glukosa (`gluc`), Status Merokok (`smoke`), Konsumsi Alkohol (`alco`), dan Aktivitas Fisik (`active`).

## 3. Paper Rujukan
Metodologi prapemrosesan data dan pemilihan algoritma merujuk pada penelitian:
* **Maiga, J., Hungilo, G. G., & Pranowo. (2019).** *Comparison of Machine Learning Methods in Prediction of Cardiovascular Disease Using Laboratory Test Results.* 2019 International Conference of Artificial Intelligence and Information Technology (ICAIIT), IEEE.

## 4. Ringkasan Metodologi
1. **Data Cleaning:** Menghapus ID pasien, duplikat, dan memfilter data *outlier* tekanan darah yang tidak valid secara klinis (misal tekanan sistolik lebih rendah dari diastolik).
2. **Feature Engineering:** Mengonversi usia dari satuan hari ke tahun serta menambahkan fitur **Body Mass Index (BMI)**.
3. **Pemodelan:** Membandingkan 4 algoritma klasifikasi: *Logistic Regression*, *Decision Tree*, *Random Forest*, dan *Gradient Boosting* dengan rasio pembagian data 80:20.

## 5. Hasil Evaluasi Model
| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Gradient Boosting** | [0.728895	] | [0.747382] | [0.682909] | [0.713692] | [0.797611] |
| **Random Forest** | [0.730279	] | [0.751793] | [0.679081] | [0.713590] | [0.796439] |
| **Logistic Regression** | [0.721247] | [0.748159] | [0.658178] | [0.700290] | [0.787592] |
| **Decision Tree** | [0.723505] | [0.737067] | [0.685853] | [0.710538] | [0.780778] |

Hasil pengujian menunjukkan bahwa model berbasis *ensemble* (**Gradient Boosting / Random Forest**) mencapai akurasi sekitar **73,5%** dengan skor **ROC-AUC ~0.80**, sejalan dengan temuan pada paper rujukan bahwa tekanan darah sistolik (`ap_hi`), usia, dan kadar kolesterol merupakan prediktor paling dominan.