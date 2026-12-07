<h1 align="center">LeafProtect</h1>

<p align="center">
  <strong>Sistem Deteksi Penyakit Daun Cabai dan Rekomendasi Penanganan</strong><br>
  Deep Learning · MobileNetV2 · Grad-CAM · Streamlit
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/Streamlit-Web%20App-FF4B4B?logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/Model-MobileNetV2-2D6A4F" alt="MobileNetV2">
  <img src="https://img.shields.io/badge/XAI-Grad--CAM-6A994E" alt="Grad-CAM">
</p>

---

## Tentang Aplikasi

LeafProtect adalah aplikasi untuk mengenali kondisi daun cabai (*Capsicum annuum L.*) dari foto. Aplikasi memakai **MobileNetV2** dengan **Transfer Learning** untuk mengelompokkan foto ke dalam enam kelas kondisi daun.

Selain hasil prediksi, aplikasi juga menampilkan visualisasi **Grad-CAM**, pemeriksaan awal terhadap foto, informasi gejala, serta saran penanganan dan pencegahan. Antarmukanya dibuat dengan Streamlit sehingga mudah digunakan.

---

## Fitur

| Fitur | Keterangan |
|---|---|
| **Deteksi Penyakit** | Mengklasifikasikan enam kondisi daun cabai dengan MobileNetV2. |
| **Validasi Citra** | Memeriksa di awal apakah foto yang diunggah benar-benar daun. |
| **Grad-CAM** | Menunjukkan bagian foto yang paling memengaruhi prediksi model. |
| **Input Gambar** | Bisa dari unggahan file, kamera, atau gambar contoh. |
| **Diagnosis** | Menampilkan kelas prediksi, tingkat keyakinan (*confidence*), gejala, dan penyebab. |
| **Rekomendasi** | Menyajikan saran penanganan dan pencegahan sesuai kelas prediksi. |
| **Ekspor Laporan** | Mengunduh ringkasan hasil diagnosis dalam format TXT. |
| **Ensiklopedia Penyakit** | Memuat informasi tiap kelas kondisi daun yang dikenali model. |

---

## Spesifikasi Model

| Parameter | Nilai |
|---|---|
| Arsitektur | MobileNetV2 (Transfer Learning) |
| Framework | PyTorch |
| Ukuran input | 224 × 224 piksel |
| Jumlah kelas | 6 |
| Dropout | 0.3 |
| Preprocessing | Normalisasi ImageNet |
| Layer Grad-CAM | `features.18` |
| File model | `models/mobilenetv2_chili.pth` |

### Kelas yang Dikenali

| No. | Kelas |
|:---:|---|
| 1 | Bacterial Spot |
| 2 | Cercospora Leaf Spot |
| 3 | Curl Virus |
| 4 | Healthy Leaf |
| 5 | Nutrition Deficiency |
| 6 | White Spot |

---

## Alur Sistem

<p align="center">
  <img src="workflow.png" alt="Diagram alur sistem LeafProtect" width="520">
</p>

Langkah kerjanya:

1. Pengguna memasukkan gambar lewat unggahan, kamera, atau gambar contoh.
2. Sistem memeriksa apakah gambar sesuai sebagai foto daun. Jika tidak, pengguna mendapat pesan peringatan.
3. Gambar diproses agar sesuai dengan ukuran dan format input model.
4. MobileNetV2 memprediksi satu dari enam kelas.
5. Grad-CAM menampilkan area gambar yang paling berpengaruh pada prediksi.
6. Aplikasi menampilkan hasil klasifikasi beserta informasi dan rekomendasi penanganan.

---

## Struktur Proyek

```text
LeafProtect/
├── assets/
│   ├── samples/
│   ├── screenshots/
│   ├── workflow.png
│   └── workflow.svg
├── models/
│   └── mobilenetv2_chili.pth
├── utils/
│   ├── class_names.json
│   ├── disease_info.py
│   ├── gradcam.py
│   ├── leaf_validator.py
│   ├── model_loader.py
│   ├── predict.py
│   └── preprocess.py
├── app.py
├── requirements.txt
└── README.md
```

---

## Instalasi

**1. Clone repository**

```bash
git clone <repository-url>
cd LeafProtect
```

**2. Buat virtual environment**

```bash
python -m venv venv
```

Aktifkan environment:

```bash
# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate
```

**3. Install dependensi**

```bash
pip install -r requirements.txt
```

**4. Jalankan aplikasi**

```bash
streamlit run app.py
```

Buka `http://localhost:8501` di browser. Pastikan file model sudah ada di `models/mobilenetv2_chili.pth`.

---

<p align="center">
  <strong>LeafProtect</strong><br>
  <em>Membantu menjaga kesehatan tanaman lewat analisis citra yang cerdas.</em>
</p>
