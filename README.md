# Tugas UAS Machine Learning – K-Means, PCA, & Q-Learning

Repositori ini berisi hasil pengerjaan Tugas UAS Mata Kuliah Machine Learning menggunakan implementasi mandiri berbasis NumPy sesuai materi kuliah (`StandardScaler`, `KMeans`, `silhouette_score`, `PCA`, `GridWorld`, `QLearning`, dan `draw_grid`), serta perbandingan dengan `scikit-learn` pada bagian Bonus.

## Identitas Mahasiswa
- **Nama:** Trias Saputra
- **NIM:** 241011403328
- **Kelas:** Reg B
- **`RANDOM_STATE`:** `28` *(2 digit terakhir NIM)*

---

## Struktur Repositori
```text
uas-machine-learning-241011403328/
├── README.md
├── tugas_UAS.ipynb
├── Kopi_Data.csv
├── Smartphone_Data.csv
└── Maze_Map.csv
```

---

## Ringkasan Hasil Utama

### Bagian A – K-Means Clustering (`Kopi_Data.csv`)
- **Sensitivitas Inisialisasi (`K=4`, `random_state = 28..37`):** 3 percobaan terjebak di *local minimum* (`inertia = 45.1980`–`45.7919`), sedangkan `kmeans_best(n_init=10)` mencapai **`inertia = 23.6910`**.
- **Jumlah Cluster Terpilih:** **`K = 4`** (konsisten antara *Elbow Method* dan *Silhouette Score* puncak **`0.6325`**).
- **Profil Segmen Pelanggan:**
  - **C0 – Pengunjung Jarang Hemat** (`30` pelanggan): rata-rata `4.47` kunjungan/bln, belanja `Rp 47.37 rb`
  - **C1 – Pelanggan Reguler Seimbang** (`31` pelanggan): rata-rata `13.87` kunjungan/bln, belanja `Rp 75.81 rb`
  - **C2 – Pelanggan Harian Hemat** (`35` pelanggan): rata-rata `21.80` kunjungan/bln, belanja `Rp 27.91 rb`
  - **C3 – Pelanggan Loyal Premium** (`24` pelanggan): rata-rata `10.33` kunjungan/bln, belanja `Rp 121.79 rb`
- **Pelanggan Baru Paling Meragukan:** **`P5`** (`Kunjungan=8, Belanja=95`), berada di perbatasan C3 (`0.8330`) dan C1 (`1.0019`) dengan selisih jarak hanya `0.1689`.

### Bagian B – PCA + K-Means (`Smartphone_Data.csv`)
- **Explained Variance PCA:**
  - `PC1 = 44.52%` *(dominan `Harga`, `RAM`, `Storage`, `Kamera` – kelas performa & harga)*
  - `PC2 = 34.43%` *(dominan `Berat`, `Baterai`, `Layar` – dimensi fisik & kapasitas baterai)*
  - **Kumulatif 2 komponen:** **`78.95%`**; dibutuhkan **3 komponen** (`85.81%`) untuk mencapai minimal `80%`.
- **Jumlah Cluster Terpilih pada Ruang PCA:** **`K = 4`** (inertia **`57.9853`**, silhouette score puncak **`0.7091`**).
- **Perbandingan PCA 2D vs 7 Fitur Ter-scaling:** `117/120` smartphone (`97.5%`) konsisten dan `3` smartphone (`2.5%`, indeks `19, 54, 93`) dikelompokkan berbeda.
- **Segmen Smartphone:** `C0 Flagship Kamera` (`27`), `C1 Gaming Baterai Jumbo` (`30`), `C2 Mid-Range Ringkas` (`33`), dan `C3 Entry-Level Budget` (`30`).

### Bagian C – Reinforcement Learning: Q-Learning (`Maze_Map.csv`)
- **Perbandingan Manual (`S=(0,0)` → `G=(6,0)`):**
  - Lewat lumpur `M=(3,1)` (`8` langkah): total reward **`+4`** (untuk `r_M = -10`)
  - Memutar tanpa lumpur (`10` langkah): total reward **`+11`**
- **Random Agent (1000 episode):** `45` goal (`4.5%`), `931` hole (`93.1%`), `24` time out (`2.4%`).
- **Hasil Q-Learning (`alpha=0.1, gamma=0.9, epsilon_decay=0.99, 500 episode`):**
  - Rata-rata reward `50` episode pertama: **`-45.34`** → `50` episode terakhir: **`+8.56`** (`46–50/50` goal sejak episode `151–500`).
  - Jalur optimal `agent.play(env)`: **`10` langkah**, **tidak melewati lumpur**, **total reward `+11`**.
- **Eksperimen Reward Lumpur & Titik Impas:**
  - `r_M = -1` (`8` langkah, `+13`, lewat `M`), `r_M = -2` (`8` langkah, `+12`, lewat `M`), `r_M = -5` & `-10` (`10` langkah, `+11`, memutar).
  - **Titik impas kedua jalur (`+11`):** **`r_M = -3`**; pengujian 5 `random_state` menunjukkan jalur bisa berbeda (`8` langkah lewat `M` pada seed `28, 0` vs `10` langkah memutar pada seed `1, 7, 42`).
- **Eksperimen Hyperparameter:** `alpha=0.01` gagal mencapai `G` dalam `500` episode (`time out`), sedangkan `epsilon_decay=0.999` mempertahankan reward training rendah (`-23.24`, `346` kali lubang, `epsilon ≈ 0.607` di episode ke-500) meski policy greedy sudah optimal (`+11`).

### Bonus – Perbandingan dengan `scikit-learn`
- Metrik `inertia`, `silhouette_score`, `explained_variance_ratio_`, *loading* PCA (termasuk tanda `+/-` berkat penyelarasan tanda materi), serta keanggotaan cluster (`pd.crosstab`) pada Bagian A dan B cocok 100% (hanya nomor label cluster yang terpermutasi).
