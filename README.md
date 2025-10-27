# Segmentasi Citra – Thresholding
Ini adalah repositori untuk pembelajaran **Segmentasi Citra** menggunakan teknik dasar **Thresholding**.

## Deskripsi
Segmentasi citra adalah proses membagi atau mempartisi sebuah gambar menjadi beberapa wilayah (*region*) yang lebih bermakna.  
Tujuannya adalah untuk **memisahkan objek yang diinginkan dari latar belakangnya**.  

Materi ini berfokus pada **metode segmentasi berbasis intensitas piksel**, yaitu **Thresholding**.

---

## Notebook `segmentasi.ipynb` melakukan langkah-langkah berikut:

1. **Memuat Gambar Contoh**  
   Menggunakan gambar bawaan dari `skimage.data` untuk menghindari error saat memuat file manual.  
   Contohnya gambar halaman buku (`data.page()`) yang memiliki pencahayaan tidak merata.

2. **Menampilkan Gambar Asli**  
   Menampilkan citra grayscale dan histogram intensitasnya.

3. **Thresholding Dasar (Global)**  
   Menggunakan satu nilai ambang batas tetap (`T=127`) untuk seluruh gambar menggunakan `cv2.threshold`.  
   > Metode ini sering gagal pada gambar dengan pencahayaan tidak merata.

4. **Thresholding Otsu**  
   Menggunakan `cv2.THRESH_OTSU` untuk menghitung nilai ambang optimal secara otomatis berdasarkan histogram.  
   > Cocok untuk citra dengan pencahayaan seragam.

5. **Adaptive Thresholding**  
   Menggunakan `cv2.adaptiveThreshold`, di mana setiap area kecil memiliki nilai ambang tersendiri.  
   > Solusi ideal untuk gambar dengan bayangan atau pencahayaan tidak rata.

6. **Workflow Lengkap Segmentasi**
   - *Preprocessing:* Menghaluskan citra dengan `cv2.GaussianBlur` untuk mengurangi noise.  
   - *Adaptive Thresholding:* Menerapkan threshold adaptif (`cv2.ADAPTIVE_THRESH_GAUSSIAN_C`).  
   - *Cleaning:* Menghapus noise kecil dengan operasi morfologi (`cv2.morphologyEx` dan `cv2.MORPH_CLOSE`).  

7. **Menampilkan Perbandingan Hasil**  
   Semua hasil (Global, Otsu, dan Adaptive) ditampilkan berdampingan menggunakan `matplotlib` agar mudah dibandingkan.

---

## Persyaratan

* Python 3.x  
* OpenCV (`opencv-python`)  
* NumPy (`numpy`)  
* Matplotlib (`matplotlib`)  
* Scikit-image (`scikit-image`)  
* Jupyter Notebook / Jupyter Lab (untuk menjalankan file `.ipynb`)  

---

## Instalasi
Jalankan perintah berikut di terminal atau command prompt:
```bash
pip install opencv-python numpy matplotlib scikit-image jupyterlab
