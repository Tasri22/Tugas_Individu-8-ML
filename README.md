# OpenCV Python Tutorial — Part 2

Image Processing Step-by-Step menggunakan Python dan OpenCV.

Tutorial ini membahas berbagai teknik dasar manipulasi gambar seperti **crop, resize, blending, overlay, dan color conversion** menggunakan OpenCV.

Materi ini cocok untuk:

- Mahasiswa Informatika
- Pemula Computer Vision
- Machine Learning Engineer
- Data Scientist
- Developer Python

---

## 📚 Materi yang Dipelajari

### 1️⃣ Image Crop
Melakukan pemotongan gambar menggunakan **NumPy slicing**.

```python
img_crop = img[y_min:y_max, x_min:x_max]
```

Fitur yang dipelajari:

- Crop menggunakan koordinat pixel
- Crop dengan input manual
- Crop interaktif menggunakan **mouse event OpenCV**

---

### 2️⃣ Image Resize

Mengubah ukuran gambar menggunakan OpenCV.

```python
cv2.resize(img, (width, height))
```

Metode yang dipelajari:

- Resize ukuran tetap
- Resize menggunakan rasio
- Resize menggunakan parameter `fx` dan `fy`

---

### 3️⃣ Interpolation

Metode yang digunakan OpenCV untuk menghitung pixel baru saat resize.

Jenis interpolation yang dipelajari:

- `INTER_NEAREST`
- `INTER_LINEAR`
- `INTER_AREA`
- `INTER_CUBIC`

---

### 4️⃣ Image Blending

Menggabungkan dua gambar menggunakan formula:

```
g(x) = (1 − α)f0(x) + αf1(x)
```

Implementasi OpenCV:

```python
cv2.addWeighted(img1, alpha, img2, beta, gamma)
```

Fitur tambahan:

- Blending gambar beda ukuran
- Blending gambar proporsional
- Blending dengan **Trackbar OpenCV**

---

### 5️⃣ Overlay Transparan

Membuat overlay transparan pada gambar menggunakan:

```python
cv2.addWeighted()
```

Contoh penggunaan:

- Highlight area gambar
- Watermark
- UI overlay

---

### 6️⃣ Color Conversion

Mengubah format warna menggunakan:

```python
cv2.cvtColor()
```

Konversi yang dipelajari:

| Conversion | Keterangan |
|------------|------------|
| BGR → RGB | Digunakan untuk Matplotlib |
| BGR → HSV | Digunakan untuk color detection |
| BGR → GRAY | Mengubah gambar menjadi grayscale |
| BGR → BGRA | Menambahkan channel transparansi |

---

## 📦 Library yang Digunakan

- Python
- OpenCV
- NumPy

Install dependency:

```bash
pip install opencv-python
pip install numpy
```

---

## ▶ Cara Menjalankan

1. Clone repository

```bash
git clone https://github.com/username/opencv-part2
```

2. Masuk ke folder project

```bash
cd opencv-part2
```

3. Jalankan notebook atau script Python.

---

## 🎥 Video Presentasi

Tonton penjelasan lengkap di YouTube: https://youtu.be/UJ9gefq9ARc?si=HKbhwk1jIevL7_PP

OpenCV Python Part 2  
Image Crop, Resize, Blending & Color Conversion

---

## 👨‍🏫 Author

Tasri Zulfitriyati (231001074)

---

## 🚀 Materi Selanjutnya

Pada **OpenCV Part 3** kita akan membahas:

- Drawing pada gambar
- Image Thresholding
- Morphological Operations
- Edge Detection
- Contour Detection

---

⭐ Jika repository ini bermanfaat, jangan lupa beri **Star**.
