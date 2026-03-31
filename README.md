# Tugas-Pertemuan-3-Naive-Bayes
Tugas Matakuliah Machine Learning, Tempat kolaborasi antar anggota kelompok 5

Tentu! Untuk sebuah skripsi atau proyek kelas profesional, `README.md` memang harus sedetail mungkin agar siapa pun (termasuk dosen penguji atau *programmer* lain) bisa menjalankan kodemu tanpa kebingungan sedikit pun.

Di versi **Lengkap & Profesional** ini, saya menambahkan panduan pembuatan *Virtual Environment* (praktik standar industri), format dataset yang dibutuhkan, tata cara penggunaan tiap fitur, hingga *badge* (lencana) pemanis di bagian atas.

Silakan **copy-paste** seluruh teks di dalam kotak hitam di bawah ini, lalu simpan sebagai file `README.md` di folder proyekmu:

***

```markdown
# 🛡️ Login Log Anomaly Detection System

![Python Version](https://img.shields.io/badge/python-3.8%2B-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-1.28%2B-red)
![Machine Learning](https://img.shields.io/badge/AI-SecBERT%20%2B%20Isolation%20Forest-success)

Sistem pendeteksi anomali pada aktivitas *login* aplikasi web secara cerdas menggunakan pendekatan **Hybrid Fusion**. Sistem ini menggabungkan ekstraksi fitur semantik menggunakan model bahasa Natural Language Processing (**SecBERT**) dan ekstraksi fitur statistik kontekstual, yang kemudian diklasifikasikan menggunakan algoritma *Machine Learning* (**Isolation Forest**).

Aplikasi ini dikembangkan untuk mendeteksi berbagai jenis serangan siber pada form *login*, seperti *SQL Injection (SQLi)*, *Cross-Site Scripting (XSS)*, *Brute Force*, hingga anomali kontekstual (akses di luar jam kewajaran, port tidak standar, dan lalu lintas lintas negara).

---

## ✨ Fitur Utama
1. **Single Log Analysis (Uji Manual):** Form interaktif untuk menguji *raw payload* tunggal beserta konteks jaringannya secara spesifik. Cocok untuk analisis forensik mendalam terhadap satu aktivitas mencurigakan.
2. **Real-Time Log Streaming (Simulasi):** Pemantauan log jaringan secara massal dengan mengunggah file `CSV`. Sistem akan membaca data baris demi baris layaknya *Security Information and Event Management (SIEM)*.
3. **Dynamic Data Mapping:** Konfigurasi pemetaan kolom yang fleksibel sehingga sistem dapat memproses berbagai format file log (Apache, Nginx, IIS, dll) tanpa perlu merombak *source code*.
4. **Geo-Location Intelligence:** Integrasi *MaxMind GeoLite2* untuk menerjemahkan IP Address menjadi negara asal secara *offline* untuk mendeteksi anomali lintas batas (*Foreign Risk*).
5. **Explainable AI (XAI):** Memberikan alasan dan *trigger* spesifik mengapa sebuah aktivitas diblokir (misal: "Entropy Tinggi", "Jam Malam", atau "Pola Semantik SecBERT").

---

## 🏗️ Arsitektur Teknologi (Tech Stack)
* **Frontend/UI:** [Streamlit](https://streamlit.io/)
* **Deep Learning/NLP:** PyTorch & Transformers (HuggingFace)
* **Anomaly Detection:** Scikit-Learn (Isolation Forest & PCA)
* **Data Processing:** Pandas & NumPy
* **Geo-Location:** GeoIP2 (MaxMind)

---

## 🛠️ Prasyarat (Prerequisites)
Pastikan komputer/server Anda sudah terinstal perangkat lunak berikut:
* **Python** (Versi 3.8 hingga 3.11 direkomendasikan)
* **Pip** (Python Package Installer)

---

## 📦 Panduan Instalasi (Installation Guide)

### Langkah 1: Kloning / Siapkan Folder Proyek
Buat direktori baru di komputer Anda dan letakkan file `app.py` di dalamnya.

### Langkah 2: Buat Virtual Environment (Sangat Direkomendasikan)
Agar pustaka Python tidak bentrok dengan aplikasi lain di laptop Anda, buat ruang isolasi (Virtual Environment):
```bash
# Pengguna Windows
python -m venv env
.\env\Scripts\activate

# Pengguna Mac/Linux
python3 -m venv env
source env/bin/activate
```

### Langkah 3: Instalasi Library (Dependencies)
Jalankan perintah berikut di terminal Anda:
```bash
pip install streamlit pandas numpy torch transformers scikit-learn joblib geoip2
```

### Langkah 4: Persiapan File Model & Database
Sistem ini membutuhkan model yang sudah dilatih (*Pre-trained*). Pastikan Anda telah meletakkan file-file berikut di dalam direktori utama proyek:
1. `isolation_forest_model.pkl`
2. `pca_model.pkl`
3. `scaler_model.pkl`
4. `GeoLite2-City.mmdb` (Database MaxMind GeoIP)
5. Direktori `secbert_simclr_model/` beserta seluruh isinya.

---

## 📁 Struktur Direktori
Pastikan susunan hierarki file di dalam folder Anda persis seperti di bawah ini:

```text
Login_Anomaly_Detection/
│
├── app.py                           <-- Kode utama antarmuka Streamlit
├── README.md                        <-- Dokumentasi ini
├── GeoLite2-City.mmdb               <-- Database GeoLocation
├── isolation_forest_model.pkl       <-- Model ML Isolation Forest
├── pca_model.pkl                    <-- Model Reduksi Dimensi
├── scaler_model.pkl                 <-- Model Standarisasi Fitur
│
└── secbert_simclr_model/            <-- Direktori Model NLP
    ├── config.json
    ├── model.safetensors            <-- File bobot (Weights) SecBERT
    ├── tokenizer.json
    └── tokenizer_config.json
```

---

## 🚀 Cara Menjalankan Aplikasi

1. Buka Terminal / Command Prompt / PowerShell.
2. Pastikan Anda berada di dalam direktori proyek (dan *virtual environment* dalam keadaan aktif).
3. Jalankan perintah eksekusi Streamlit:
   ```bash
   streamlit run app.py
   ```
4. Jika perintah `streamlit` tidak dikenali, gunakan alternatif eksekusi modul Python:
   ```bash
   python -m streamlit run app.py
   ```
5. Browser web Anda akan otomatis terbuka (biasanya di `http://localhost:8501`).

---

## 📖 Cara Penggunaan (Usage Guide)

### Mode 1: Uji Manual (Single Log)
1. Buka tab **"🔍 Uji Manual (Single Log)"**.
2. Masukkan *payload* serangan (contoh: `admin' OR '1'='1`) pada kolom Raw Payload.
3. Atur frekuensi IP, jam akses, dan port sesuai skenario serangan yang ingin diuji.
4. Klik **"Analisis Aktivitas Login"** untuk melihat skor risiko dan status pemblokiran.

### Mode 2: Real-Time Monitoring
1. Buka tab **"⏱️ Simulasi Real-Time Monitoring"**.
2. Klik **"⚙️ Konfigurasi Kolom Dataset"** jika CSV Anda memiliki nama header yang berbeda dengan standar sistem.
3. Unggah file `CSV` yang berisi log akses web server Anda.
4. Klik **"▶️ Mulai Monitoring Real-Time"**. Sistem akan memindai baris demi baris dan menandai anomali dengan warna merah secara otomatis.

---

## ⚠️ Pemecahan Masalah (Troubleshooting)

* **Error: `SafetensorError: incomplete metadata`**
  Terjadi karena file `model.safetensors` rusak atau belum selesai diunduh sempurna (ukuran asli ~400MB). Silakan unduh ulang file tersebut.
* **Kolom "Negara Asal" pada tabel bernilai "Unknown (DB Offline)"**
  Aplikasi tidak dapat menemukan file `GeoLite2-City.mmdb`. Pastikan ejaan nama file benar (perhatikan huruf besar/kecil) dan berada di folder yang sama dengan `app.py`.
* **Sistem Terkunci (Sistem Kritis Tidak Ditemukan)**
  Jika Anda melihat peringatan merah besar di layar utama, periksa indikator di bilah sisi (*Sidebar*). Aplikasi akan mengunci diri jika file `.pkl` atau folder SecBERT tidak terdeteksi untuk mencegah *crash*.
* **Kolom Data Tidak Ditemukan saat Upload CSV**
  Buka menu `⚙️ Konfigurasi Kolom Dataset` di Tab 2, lalu ketikkan nama kolom yang sama persis (termasuk spasi dan kapitalisasi) dengan yang ada di dalam file CSV Anda.

---
*Dikembangkan sebagai bagian dari Tugas Akhir / Skripsi oleh **Prana Alfath Rais (2211010107)**.*
```
