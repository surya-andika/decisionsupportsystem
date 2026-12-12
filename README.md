# 📦 Sistem Manajemen & Peramalan Stok Bahan Perabot

**Decision Support System berbasis Machine Learning untuk Prediksi Permintaan & Ketahanan Stok**

🚀 **[Coba demo langsung](https://dss-stock.streamlit.app/)** (aplikasi bisa butuh ~30 detik untuk bangun kalau sedang tidur)

[![Python](https://img.shields.io/badge/Python-3.12-blue)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-App-ff4b4b)](https://streamlit.io/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-RandomForest-f89939)](https://scikit-learn.org/)

---

## 📖 Tentang Proyek

Proyek ini adalah **Sistem Pendukung Keputusan (Decision Support System)** berbasis web yang membantu manajer gudang memprediksi **permintaan mingguan** dan memproyeksikan **ketahanan stok** bahan baku perabot (busa, kain, dakron, dll). Sistem memanfaatkan model **Random Forest Regressor** yang dilatih pada dataset penjualan mingguan (Walmart Sales Dataset) sebagai basis peramalan permintaan, kemudian mengonversi hasil prediksi ke konteks lokal (Rupiah) menggunakan **kurs USD/IDR real-time**.

Dengan mensimulasikan kondisi musiman (cuaca, hari libur, harga BBM), sistem memproyeksikan berapa lama stok saat ini akan bertahan, kapan akan terjadi kekosongan (*stockout*), dan memberikan rekomendasi manajerial secara otomatis.

> **Catatan konteks data:** Dataset asli (`Walmart.csv`) merupakan data penjualan ritel Walmart. Dalam aplikasi ini, kolom `Store` (toko) dipetakan ulang secara konseptual menjadi jenis **material/bahan perabot** (mis. Busa Lembaran Super, Kain Katun Motif, dsb.) sebagai studi kasus adaptasi model peramalan penjualan ke domain manajemen inventaris bahan baku.

---

## ✨ Fitur Utama

- 🎯 **Pemilihan Material** — pilih jenis bahan perabot yang ingin dianalisis melalui sidebar.
- 📡 **Live Market Data** — mengambil kurs USD→IDR secara real-time dari [exchangerate-api.com](https://www.exchangerate-api.com/) (dengan nilai fallback jika API tidak tersedia) serta referensi harga BBM.
- 🤖 **Simulasi Prediksi Permintaan** — input tanggal awal, status hari libur, perkiraan cuaca, harga barang, dan stok saat ini untuk memproyeksikan kebutuhan mingguan.
- ⏳ **Analisis Ketahanan Stok (Run-Out Analysis)** — proyeksi hingga 12 minggu ke depan yang menghitung sisa stok tiap minggu dan mendeteksi titik *stockout*.
- 📋 **Rekomendasi Manajerial Otomatis** — status **Kritis**, **Menipis**, atau **Sangat Aman** beserta saran tindakan (restock kilat, pemesanan segera, dsb).
- 📥 **Unduh Laporan CSV** — hasil proyeksi dapat diunduh langsung sebagai laporan.
- 📈 **Riwayat Pergerakan Barang** — visualisasi tren volume keluar barang dari waktu ke waktu dengan garis **Safety Stock** yang dapat disesuaikan.

---

## 🧠 Model Machine Learning

| Aspek | Detail |
|---|---|
| Algoritma | Random Forest Regressor (`n_estimators=100`) |
| Fitur Input | `Store`, `Holiday_Flag`, `Temperature`, `Fuel_Price`, `CPI`, `Unemployment`, `Day`, `Month`, `Year`, `Week` |
| Target Prediksi | `Weekly_Sales` (penjualan/permintaan mingguan) |
| Split Data | 80% training / 20% testing |
| **MAE** | 53.825,93 |
| **RMSE** | 106.332,02 |
| **R² Score** | 0,9649 |

Model dilatih dan diekspor melalui `training.ipynb` menggunakan `joblib`, lalu dimuat kembali oleh aplikasi Streamlit (`app.py`) untuk inferensi.

---

## 🛠️ Tech Stack

| Komponen | Teknologi |
|---|---|
| Antarmuka Web | Streamlit |
| Machine Learning | scikit-learn (Random Forest) |
| Manipulasi Data | Pandas, NumPy |
| Visualisasi | Plotly Express |
| Serialisasi Model | Joblib |
| Data Live | REST API (exchangerate-api.com) via `requests` |

---

## 📂 Struktur Proyek

```
decisionsupportsystem/
├── app.py                     # Aplikasi utama Streamlit (dashboard & simulasi)
├── training.ipynb              # Notebook pelatihan model Random Forest
├── Walmart.csv                 # Dataset historis (harus disediakan terpisah)
└── walmart_rf_model.pkl        # Model terlatih hasil ekspor training.ipynb
```

> **Catatan:** `Walmart.csv` dan model `walmart_rf_model.pkl` sudah ada di repositori ini, jadi aplikasi bisa langsung dijalankan. Model disimpan dengan scikit-learn 1.6.1, jadi pakai versi yang tertulis di `requirements.txt`. Jalankan ulang `training.ipynb` hanya jika ingin melatih model dari awal.

---

## 🚀 Instalasi & Menjalankan

### Prasyarat

- Python 3.12 (versi yang dipakai di Streamlit Community Cloud)
- Dataset `Walmart.csv`
- Koneksi internet (untuk mengambil kurs USD/IDR secara live — opsional, ada fallback)

### Langkah Instalasi

```bash
# 1. Clone repository
git clone https://github.com/surya-andika/decisionsupportsystem.git
cd decisionsupportsystem

# 2. Buat virtual environment (opsional tapi disarankan)
python -m venv venv
source venv/bin/activate      # Linux/Mac
venv\Scripts\activate         # Windows

# 3. Install dependensi
pip install streamlit pandas numpy joblib requests plotly scikit-learn

# 4. Pastikan Walmart.csv tersedia, lalu latih model (jika belum ada .pkl)
jupyter nbconvert --to notebook --execute training.ipynb

# 5. Jalankan aplikasi
streamlit run app.py
```

Aplikasi akan terbuka otomatis di browser pada `http://localhost:8501`.

---

## 🔀 Alur Penggunaan

1. Pilih **material/barang** yang ingin dianalisis dari sidebar.
2. Buka tab **"🤖 Panel Simulasi & Ketahanan Stok"**.
3. Isi form: tanggal awal pengecekan, status hari libur, perkiraan cuaca, harga dasar barang, dan jumlah stok saat ini.
4. Tekan **"Analisis Pergerakan Stok"** — sistem menampilkan proyeksi permintaan & sisa stok hingga 12 minggu ke depan beserta rekomendasi manajerial.
5. Unduh laporan proyeksi dalam format CSV bila diperlukan.
6. Buka tab **"📈 Riwayat Pergerakan Barang"** untuk melihat tren historis volume keluar barang beserta garis batas *safety stock*.

---

## 🔮 Pengembangan ke Depan

- Menggunakan dataset inventaris riil (bukan adaptasi dataset ritel) agar prediksi lebih representatif untuk domain bahan perabot.
- Menambahkan model alternatif (XGBoost, LSTM untuk deret waktu) sebagai pembanding performa.
- Integrasi otomatis dengan sistem pemesanan (purchase order) saat status stok menyentuh level kritis.
- Penyimpanan histori simulasi ke database agar dapat dianalisis lintas periode.

---

## 👤 Penulis

**Surya Andika**
Program Studi Informatika, Fakultas Teknologi Informasi, Universitas Andalas

---

## 📄 Lisensi

Proyek ini dibuat untuk keperluan pembelajaran dan riset di bidang sistem pendukung keputusan dan peramalan berbasis machine learning.
