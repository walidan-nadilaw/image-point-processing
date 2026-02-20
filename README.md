# Pengolahan Citra Digital - Point Processing

Repositori ini berisi implementasi teknik **Point Processing** untuk pengolahan citra digital menggunakan Python. Project ini mencakup berbagai algoritma transformasi nilai pixel untuk manipulasi kontras, kecerahan, dan binarisasi citra.

## 🚀 Fitur Utama

Notebook ini mengimplementasikan beberapa fungsi transformasi citra dasar:

1.  **Transformasi Negatif**: Mengembalikan citra dengan nilai intensitas yang terbalik (255 - pixel).
2.  **Transformasi Linear**: Mengatur kontras melalui parameter $\alpha$ (gain) dan kecerahan melalui parameter $\beta$ (bias).
3.  **Transformasi Gamma (Power-Law)**: Melakukan koreksi pencahayaan non-linear pada citra.
4.  **Thresholding (Binarization)**: Mengubah citra menjadi hitam-putih (biner) berdasarkan nilai ambang rata-rata otomatis.
5.  **Simulasi Interaktif**: Antarmuka berbasis slider untuk melihat perubahan parameter secara real-time.

## 🛠️ Teknologi & Library

Proyek ini dibangun menggunakan stack berikut:
* **Python 3**
* **OpenCV (`cv2`)**: Untuk manipulasi array citra tingkat lanjut.
* **NumPy**: Untuk operasi matriks dan pemrosesan array yang efisien.
* **Matplotlib**: Untuk visualisasi perbandingan citra sebelum dan sesudah.
* **ipywidgets**: Untuk elemen interaktif (slider) di dalam notebook.

## Cara Menjalankan

1. Clone repositori:
```
git clone [https://github.com/username-anda/nama-repo.git](https://github.com/username-anda/nama-repo.git)
Buka di Google Colab atau Jupyter Notebook.
```

2. Siapkan file gambar: Pastikan file gambar seperti whale.jpg atau dark_whale.jpg tersedia di direktori yang sama atau unggah ke lingkungan kerja Anda.
3. Jalankan sel kode: Ikuti langkah-langkah di notebook untuk melihat hasil transformasi
