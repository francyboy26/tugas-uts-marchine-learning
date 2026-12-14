# Kartu Data (Data Card) — Cardiovascular Disease Dataset

## 1. Informasi Umum
* **Nama Dataset:** Cardiovascular Disease Dataset
* **Sumber Resmi:** Kaggle (`sulianova/cardiovascular-disease-dataset`)
* **Tautan Unduhan:** https://www.kaggle.com/datasets/sulianova/cardiovascular-disease-dataset
* **Dimensi Mentah:** 70.000 baris rekaman pasien × 13 kolom atribut (delimiter titik koma `;`).
* **Lisensi:** **CC0: Public Domain / Database Contents License (DbCL) v1.0** (bebas digunakan, dimodifikasi, dan didistribusikan untuk tujuan akademik dan penelitian).

## 2. Cara Mengunduh & Penempatan File
1. Kunjungi tautan Kaggle di atas dan masuk menggunakan akun Kaggle.
2. Klik **Download** untuk mengunduh arsip `.zip`, lalu ekstrak berkas `cardio_train.csv`.
3. Simpan berkas tersebut di jalur: `data/cardio_train.csv`.
   *(Alternatif CLI Kaggle)*:
   ```bash
   kaggle datasets download -d sulianova/cardiovascular-disease-dataset -p data/ --unzip