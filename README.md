<h1 align="center">📊 Tugas 2 — Data Science</h1>

<p align="center">
  <b>Visualisasi & Analisis Data menggunakan Python</b><br/>
  Mata Kuliah Data Science · Semester 6
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white" alt="Jupyter"/>
  <img src="https://img.shields.io/badge/Matplotlib-Visualization-green?logo=plotly&logoColor=white" alt="Matplotlib"/>
  <img src="https://img.shields.io/badge/Seaborn-Heatmap-teal?logo=python&logoColor=white" alt="Seaborn"/>
</p>

---

## 📝 Deskripsi

Repositori ini berisi **lima notebook Jupyter** yang mendemonstrasikan berbagai teknik visualisasi dan analisis data menggunakan Python. Setiap notebook membahas permasalahan yang berbeda — mulai dari perbandingan harga aset, distribusi probabilitas, analisis penjualan, heatmap penggunaan CPU, hingga estimasi pola pertumbuhan biologis.

---

## 📁 Struktur Proyek

```
Tugas 2/
├── problem-1.ipynb   # Perbandingan Harga Bitcoin Mingguan
├── problem-2.ipynb   # Probabilitas Pemilihan Permen
├── problem-3.ipynb   # Popularitas Menu Dessert
├── problem-4.ipynb   # Heatmap Penggunaan CPU
├── problem-5.ipynb   # Pola Pertumbuhan Lingkaran Jamur
└── README.md
```

---

## 🔍 Detail Setiap Problem

### Problem 1 — Perbandingan Harga Bitcoin Mingguan (2018 vs 2019)

| Item                 | Detail                                                                                                                                                                                           |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Tipe Visualisasi** | Line Chart                                                                                                                                                                                       |
| **Library**          | `matplotlib`                                                                                                                                                                                     |
| **Deskripsi**        | Membandingkan harga Bitcoin mingguan antara tahun 2018 dan 2019 menggunakan line chart. Notebook juga menghitung _yearly return_ untuk masing-masing tahun guna menganalisis performa investasi. |
| **Insight**          | Menampilkan tren naik/turun harga Bitcoin serta persentase keuntungan/kerugian tahunan.                                                                                                          |

---

### Problem 2 — Probabilitas Pemilihan Permen

| Item                 | Detail                                                                                                                                                          |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tipe Visualisasi** | Pie Chart                                                                                                                                                       |
| **Library**          | `matplotlib`                                                                                                                                                    |
| **Deskripsi**        | Menghitung dan memvisualisasikan probabilitas terpilihnya setiap jenis permen (Kit Kat, Snickers, Milky Way, Toblerone, Twix) berdasarkan jumlah masing-masing. |
| **Insight**          | Menunjukkan distribusi proporsi tiap permen dan menghitung probabilitas spesifik memilih Snickers.                                                              |

---

### Problem 3 — Popularitas Menu Dessert

| Item                 | Detail                                                                                                                                                                                              |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tipe Visualisasi** | Bar Chart                                                                                                                                                                                           |
| **Library**          | `matplotlib`                                                                                                                                                                                        |
| **Deskripsi**        | Menganalisis dan memvisualisasikan 13 item menu dessert berdasarkan jumlah penjualan mingguan. Data diurutkan secara ascending untuk mengidentifikasi item dengan penjualan terendah dan tertinggi. |
| **Insight**          | Membantu menentukan 3 menu dessert paling tidak populer yang bisa dipertimbangkan untuk dihapus dari daftar menu.                                                                                   |

---

### Problem 4 — Heatmap Penggunaan CPU Mingguan

| Item                 | Detail                                                                                                                                                   |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tipe Visualisasi** | Heatmap                                                                                                                                                  |
| **Library**          | `seaborn`, `matplotlib`, `pandas`                                                                                                                        |
| **Deskripsi**        | Memvisualisasikan data penggunaan CPU selama 7 hari (Senin–Minggu) per jam (0–23) menggunakan heatmap. Pola warna menunjukkan intensitas penggunaan CPU. |
| **Insight**          | Mengidentifikasi jam-jam sibuk (_peak hours_) dan hari dengan beban CPU tertinggi.                                                                       |

---

### Problem 5 — Pola Pertumbuhan Lingkaran Jamur

| Item                 | Detail                                                                                                                                   |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Tipe Visualisasi** | Scatter Plot                                                                                                                             |
| **Library**          | `matplotlib`                                                                                                                             |
| **Deskripsi**        | Memplotkan 80 titik koordinat lokasi jamur dan mengestimasi pusat pertumbuhan (_growth center_) menggunakan rata-rata koordinat x dan y. |
| **Insight**          | Menunjukkan pola sebaran spasial jamur yang membentuk pola lingkaran (fairy ring) dengan estimasi titik pusat pertumbuhan.               |

---

## ⚙️ Persyaratan

| Komponen       | Versi / Keterangan                          |
| -------------- | ------------------------------------------- |
| **Python**     | 3.x                                         |
| **IDE**        | Jupyter Notebook / VS Code                  |
| **matplotlib** | Visualisasi chart (line, bar, pie, scatter) |
| **seaborn**    | Heatmap visualisasi                         |
| **pandas**     | Manipulasi data                             |

### Instalasi Dependencies

```bash
pip install matplotlib seaborn pandas
```

---

## 🚀 Cara Penggunaan

1. **Clone** repositori ini:
   ```bash
   git clone https://github.com/Fahmi1945/visualisasi-data-science
   ```
2. **Install** library yang diperlukan:
   ```bash
   pip install matplotlib seaborn pandas
   ```
3. **Buka** notebook menggunakan Jupyter Notebook atau VS Code:
   ```bash
   jupyter notebook
   ```
4. **Jalankan** setiap cell secara berurutan dari atas ke bawah untuk melihat hasil analisis dan visualisasi.

---

## 🧑‍💻 Kontributor

| Nama            | NIM          |
| --------------- | ------------ |
| **Fahmi Zidan** | 230605110185 |

---

## 📄 Lisensi

> Repositori ini dibuat **hanya untuk keperluan akademik** pada mata kuliah Data Science Semester 6.
