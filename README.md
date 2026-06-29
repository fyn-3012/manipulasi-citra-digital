# Manipulasi Citra Digital Menggunakan OpenCV

## Nama Mahasiswa
[Alfian Reggy Wicahyanto] — [452024611035]

## Deskripsi Singkat
Project ini merupakan tugas individu mata kuliah Pengolahan Sinyal Digital yang membahas manipulasi dasar citra digital menggunakan Python dan OpenCV. Eksperimen mencakup konversi warna, resize, image blending, image negative, transformasi logaritmik, dan transformasi gamma, disertai analisis efek setiap teknik terhadap nilai piksel dan kualitas visual citra.

## Citra yang Digunakan
| File | Deskripsi |
|------|-----------|
| `images/image1.jpg` | [Deskripsikan citra 1, misal: foto landscape/alam] |
| `images/image2.jpg` | [Deskripsikan citra 2, misal: foto urban/kota] |

## Library yang Digunakan
- `opencv-python` — membaca, memanipulasi, dan menyimpan citra
- `numpy` — operasi array dan transformasi matematis piksel
- `matplotlib` — visualisasi citra dan histogram

## Cara Menjalankan Notebook

1. Clone repository:
```bash
git clone https://github.com/[username]/manipulasi-citra-digital.git
cd manipulasi-citra-digital
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Pastikan dua file citra ada di folder `images/`:
```
images/image1.jpg
images/image2.jpg
```

4. Jalankan notebook:
```bash
jupyter notebook notebook/image_manipulation.ipynb
```

Atau buka langsung di [Google Colab](https://colab.research.google.com/) dengan upload file `.ipynb`.

## Struktur Folder Project
```
manipulasi-citra-digital/
├── notebook/
│   └── image_manipulation.ipynb
├── images/
│   ├── image1.jpg
│   ├── image2.jpg
│   ├── output_A_bgr_rgb.png
│   ├── output_B_resize.png
│   ├── output_C_blending.png
│   ├── output_D_negative.png
│   ├── output_E_log.png
│   ├── output_F_gamma.png
│   └── output_summary.png
├── report/
│   └── laporan.pdf
├── README.md
└── requirements.txt
```

## Ringkasan Hasil Eksperimen

| Teknik | Operasi | Efek Utama |
|--------|---------|------------|
| Konversi BGR→RGB | `cv.cvtColor` | Warna tampil benar di Matplotlib |
| Resize | `cv.resize` | Dua citra berukuran sama untuk blending |
| Image Blending (α=0.2) | `addWeighted` | Image 2 dominan |
| Image Blending (α=0.5) | `addWeighted` | Kedua citra seimbang |
| Image Blending (α=0.8) | `addWeighted` | Image 1 dominan |
| Image Negative | `255 - I` | Warna dan brightness terinversi |
| Log Transform | `c * log10(1+r)` | Area gelap lebih terang, detail meningkat |
| Gamma γ=0.5 | `r^0.5` | Citra lebih terang |
| Gamma γ=1.0 | `r^1.0` | Tidak ada perubahan |
| Gamma γ=2.0 | `r^2.0` | Citra lebih gelap |
| Gamma γ=2.5 | `r^2.5` | Citra sangat gelap |

## Kesimpulan Singkat
Setiap teknik manipulasi citra memiliki kasus penggunaan spesifik. Transformasi gamma adalah teknik paling fleksibel karena dapat mengontrol brightness dua arah dengan satu parameter. Log transform efektif untuk mengangkat detail area gelap. Image blending berguna untuk penggabungan dua citra, dan image negative berguna untuk analisis visual tertentu seperti citra medis.
