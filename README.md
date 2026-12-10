<p align="center">
  <img src="UGM Logo.gif" alt="Logo UGM" width="200"/>
</p>

# Analisis Data & Pemodelan Machine Learning: Mamikos Jabodetabek Data

Proyek akhir Tugas Kelompok Data Science — **Minat Manajemen Informasi 261, Universitas Gadjah Mada**.

## Anggota Kelompok
1. **Mochamad Thariq Zahir Abdillah**
2. **Nurfikriyah Auliani**
3. **Wahyuni Edsa Safira**

---

## Deskripsi Proyek
Proyek ini bertujuan untuk melakukan eksplorasi data, analisis statistik, serta pemodelan *Machine Learning* pada dataset rumah kos di wilayah Jabodetabek (`Mamikos Jabodetabek Data.csv`).

### Cakupan Analisis
1. **Preprocessing Data**: Normalisasi nama wilayah/kecamatan, *parsing* nilai numerik (harga & luas kamar), *categorical encoding*, ekstraksi fasilitas *multi-label*, serta penanganan *missing value* dan *outlier*.
2. **Analisis Eksploratif & Visualisasi**:
   - Korelasi keberadaan fasilitas terhadap harga sewa bulanan.
   - Hubungan fasilitas dengan tipe kamar kos (`Kos Putra`, `Kos Putri`, `Kos Campur`).
   - Karakteristik rumah kos berdasarkan wilayah (*region*) dan kecamatan dengan kepadatan tertinggi.
   - Evaluasi komparatif harga sewa kos putri vs kos putra pada strata fasilitas serupa.
3. **Pemodelan Machine Learning**:
   - **Klasifikasi Tipe Kos**: Memprediksi tipe kos (`Kos Putra`, `Kos Putri`, `Kos Campur`). Model terbaik: *Random Forest Classifier* (Akurasi: **75.65%**, F1-Weighted: **0.7541**).
   - **Regresi Harga Sewa**: Memprediksi harga sewa bulanan dengan transformasi target `log1p`. Model terbaik: *Gradient Boosting Regressor* ($R^2$: **0.7980**, MAPE: **14.26%**).

---

## Struktur Repositori
```text
data-science/
├── Kelompok 3_Analisis_Mamikos_Jabodetabek.ipynb  # Notebook utama analisis & pemodelan
├── Mamikos Jabodetabek Data.csv                   # Dataset mentah (delimiter ';')
├── UGM Logo.gif                                   # Aset logo untuk header notebook
└── README.md                                      # Dokumentasi proyek
```

---

## Prasyarat (*Prerequisites*)
Pastikan perangkat Anda telah terinstal:
- **Python 3.8+** (disarankan Python 3.10 atau lebih baru)
- **Git** (opsional, untuk melakukan *clone* repositori)
- **Jupyter Notebook / JupyterLab** atau **VS Code** (dengan ekstensi Jupyter)

### Library Python yang Digunakan
- `pandas`
- `numpy`
- `scipy`
- `matplotlib`
- `seaborn`
- `plotly`
- `scikit-learn`

---

## Cara Menjalankan Proyek

Anda dapat menjalankan file `.ipynb` ini secara lokal di komputer Anda atau secara *online* menggunakan Google Colab.

### Opsi 1: Menjalankan Secara Lokal (Disarankan)

1. **Clone Repositori**
   Buka terminal atau Command Prompt, lalu jalankan perintah berikut:
   ```bash
   git clone https://github.com/mthariqza/data-science.git
   cd data-science
   ```
   *(Atau unduh repositori ini sebagai ZIP melalui tombol **Code > Download ZIP**, lalu ekstrak).*

2. **Buat Virtual Environment (Opsional namun Disarankan)**
   ```bash
   # Membuat virtual environment
   python -m venv venv

   # Mengaktifkan virtual environment
   # Untuk Windows:
   venv\Scripts\activate
   # Untuk macOS / Linux:
   source venv/bin/activate
   ```

3. **Instal Library yang Dibutuhkan**
   Jalankan perintah berikut untuk menginstal semua dependensi:
   ```bash
   pip install pandas numpy scipy matplotlib seaborn plotly scikit-learn jupyter
   ```

4. **Jalankan Jupyter Notebook**
   ```bash
   jupyter notebook
   ```
   Browser akan terbuka secara otomatis. Klik file notebook (`Kelompok 3_Analisis_Mamikos_Jabodetabek...ipynb`), lalu klik menu **Kernel > Restart & Run All** untuk menjalankan seluruh sel kode dari awal hingga akhir.

   *(Jika menggunakan **VS Code**, cukup buka folder proyek ini di VS Code, buka file `.ipynb`, pilih kernel Python yang sudah diinstal dependensinya, lalu klik **Run All**).*

---

### Opsi 2: Menjalankan di Google Colab

1. Buka [Google Colab](https://colab.research.google.com/).
2. Klik tab **GitHub**, lalu masukkan URL repositori ini (`https://github.com/mthariqza/data-science`) dan pilih file `.ipynb`-nya.
3. **Penting:** Agar kode dapat membaca dataset dan menampilkan logo, unggah file `Mamikos Jabodetabek Data.csv` dan `UGM Logo.gif` ke direktori kerja Colab (klik ikon **Folder** di panel kiri > klik ikon **Upload**), **atau** jalankan sel baru di paling atas notebook dengan perintah berikut:
   ```python
   !git clone https://github.com/mthariqza/data-science.git
   %cd data-science
   ```
4. Setelah file berada di direktori yang sama, klik menu **Runtime > Run all** untuk menjalankan seluruh analisis.

---

## Catatan Penting
- Pastikan file `Mamikos Jabodetabek Data.csv` berada di **direktori yang sama** dengan file `.ipynb` agar fungsi `pd.read_csv('Mamikos Jabodetabek Data.csv', sep=';')` tidak mengalami *error* `FileNotFoundError`.
