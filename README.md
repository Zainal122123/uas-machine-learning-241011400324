# UAS Machine Learning

- **Nama:** Muhamad Zaenal
- **NIM:** 241011400324
- **Kelas:** Reg C (Teknik Informatika)
- **Random State:** `24`

## Struktur Repositori
- `README.md` — Identitas mahasiswa dan ringkasan hasil analisis
- `tugas_UAS.ipynb` — Notebook lengkap (kode dan output) untuk Bagian A, B, C, D, dan Bonus
- `Kopi_Data.csv` — Dataset perilaku pelanggan kedai kopi (120 data, 2 fitur)
- `Smartphone_Data.csv` — Dataset spesifikasi dan harga smartphone (120 data, 7 fitur)
- `Maze_Map.csv` — Peta lingkungan GridWorld 7×9 untuk Reinforcement Learning

---

## Ringkasan Hasil Analisis

### Bagian A – K-Means Clustering (`Kopi_Data.csv`)
- **Jumlah Cluster Terpilih ($K$):** `4`
- **Inertia ($K=4$):** `23.6910`
- **Silhouette Score ($K=4$):** `0.6325` (tertinggi dibanding $K=2..6$)
- **PCA Explained Variance Ratio:** PC1 = `67.05%`, PC2 = `32.95%` (Total = `100.00%`)
- **Profil Segmen:** Terbentuk 4 kelompok pelanggan yang jelas berdasarkan frekuensi kunjungan dan rata-rata belanja (pelanggan jarang-hemat, jarang-royal, sering-hemat, dan pelanggan loyal/prioritas).

### Bagian B – Reduksi Dimensi PCA & Clustering (`Smartphone_Data.csv`)
- **Jumlah Komponen PCA Dipilih:** `2` komponen utama (`PC1` dan `PC2`)
- **Explained Variance Ratio:** PC1 = `44.52%`, PC2 = `34.43%` (Total kumulatif = `78.95%`)
- **Jumlah Cluster Terpilih ($K$):** `5`
- **Inertia ($K=5$):** `163.1832`
- **Silhouette Score ($K=5$):** `0.5562`
- **Profil Segmen:** Teridentifikasi 5 segmen smartphone mulai dari kelas *entry-level*, *mid-range* baterai besar, *mid-range* kamera/desain ramping, hingga *flagship* performa tinggi.

### Bagian C – Reinforcement Learning Q-Learning (`Maze_Map.csv`)
- **Parameter Training:** $\alpha = 0.1$, $\gamma = 0.9$, $\epsilon = 1.0 \rightarrow 0.05$ (`epsilon_decay = 0.99`), `500` episode
- **Performa Training:** Rata-rata total reward meningkat dari `-48.76` (50 episode pertama) menjadi `+9.34` (50 episode terakhir), dan agen mulai konsisten mencapai `G` sejak episode ke-151 (`96%–100%`).
- **Jalur Optimal yang Dipelajari (`agent.play`):**
  - **Rute:** `(0,0) → (1,0) → (2,0) → (2,1) → (2,2) → (3,2) → (4,2) → (4,1) → (4,0) → (5,0) → (6,0)`
  - **Urutan Aksi:** `down → down → right → right → down → down → left → left → down → down`
  - **Jumlah Langkah & Reward:** `10` langkah dengan total reward **`+11`** (berhasil menghindari sel lumpur `M (3,1)` yang berpenalti `-10`).
- **Eksperimen Desain Reward Lumpur:** Titik impas berada pada reward lumpur **`-3`** (kedua rute sama-sama menghasilkan `+11`); untuk penalti `-1` dan `-2` agen menerobos lumpur (`8` langkah), sedangkan untuk `-5` dan `-10` agen memutar (`10` langkah).

### Bonus – Perbandingan Implementasi Manual vs `scikit-learn`
- Nilai `StandardScaler`, `inertia`, `silhouette_score`, dan `explained_variance_ratio` identik hingga 6 angka di belakang koma antara kode NumPy manual dan `scikit-learn`, dengan pembagian anggota cluster yang sama 100% (hanya berbeda permutasi nomor label cluster dan tanda `+/-` vektor eigen PCA).