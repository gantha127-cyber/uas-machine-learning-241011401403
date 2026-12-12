# Tugas UAS – Machine Learning

## Identitas Mahasiswa
- **Nama:** Gantha Davianza Tanuwijaya
- **NIM:** 241011401403
- **Kelas:** Reg B
- **RANDOM_STATE:** 3

## Ringkasan Hasil
- **Bagian A – K-Means Clustering (`Kopi_Data.csv`):**
  - Jumlah cluster terpilih: **K = 4** (elbow method dan silhouette score tertinggi **0.6325**).
  - Pelanggan baru dengan selisih jarak ke dua centroid terdekat paling kecil (posisi paling meragukan): **P5** (selisih jarak `0.1689`).
- **Bagian B – PCA + K-Means (`Smartphone_Data.csv`):**
  - Explained variance ratio 2 komponen pertama: **PC1 = 44.52%**, **PC2 = 34.43%** (kumulatif **78.95%**; **3 komponen** diperlukan untuk mencapai minimal **80%** dengan kumulatif **85.81%**).
  - Jumlah cluster terpilih pada ruang PCA: **K = 4** (silhouette score **0.7091**).
  - Perbandingan K-Means pada `X_pca` vs 7 fitur terstandarisasi: **117 dari 120** data memiliki pengelompokan yang sama (**3** data berbeda).
- **Bagian C – Q-Learning (`Maze_Map.csv`):**
  - Jalur optimal dengan reward lumpur `-10`: **10 langkah**, total reward **+11.0**, **tidak melewati lumpur** (dibanding jalur terpendek melewati lumpur: **8 langkah**, total reward **+4.0**).
```[cite: 1, 4]
