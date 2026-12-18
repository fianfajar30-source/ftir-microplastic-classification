# Klasifikasi Enam Jenis Polimer Mikroplastik Berdasarkan Spektrum FTIR

Proyek klasifikasi 6 jenis polimer plastik (**PET, HDPE, PVC, LDPE, PP, dan PS**) menggunakan data spektrum FTIR (`FTIR_PLASTIC_c4.csv`) dengan perbandingan model **SVM (Linear & RBF)**, **MLP (Backpropagation)**, dan **Random Forest**, serta evaluasi reduksi dimensi **PCA (95% varians)**.

## Alur Pipeline
1. **Import Library & Load Data** (`3.000` baris × `7.478` kolom)
2. **Data Cleaning & Anti-Leakage** (hapus metadata & `351` baris duplikat berbasis fitur spektrum `Data(y)`, tersisa `2.649` baris unik)
3. **Exploratory Data Analysis (EDA)** (distribusi kelas & kurva rata-rata spektrum FTIR)
4. **Pre-processing** (`LabelEncoder`, *Stratified Split* 80:20, `SimpleImputer`, `StandardScaler` hanya di-`fit` pada data latih)
5. **Reduksi Dimensi (PCA 95%)** (`3.736` fitur → `7` komponen utama, reduksi `99,81%`)
6. **Perbandingan Model** (Tanpa PCA vs Dengan PCA 95%)
7. **5-Fold Stratified Cross-Validation** menggunakan `Pipeline` bebas *data leakage*
8. **Evaluasi & Uji Ketahanan** (*Classification Report*, *Confusion Matrix*, *Gaussian Noise Stress Test*)
9. **Simulasi Prediksi** pada sampel data uji

## Ringkasan Hasil (Hold-Out 80:20, `530` Data Uji)

| Model | Skenario | Fitur | Accuracy | F1-Score (Macro) | Waktu Training |
| :--- | :--- | :---: | :---: | :---: | :---: |
| SVM (Linear) | Tanpa PCA | 3736 | 1.0000 | 1.0000 | 4.662 s |
| MLP (Backpropagation) | Tanpa PCA | 3736 | 0.9981 | 0.9981 | 3.562 s |
| Random Forest | Dengan PCA (95%) | 7 | 0.9981 | 0.9976 | 0.596 s |
| Random Forest | Tanpa PCA | 3736 | 0.9981 | 0.9974 | 9.337 s |
| MLP (Backpropagation) | Dengan PCA (95%) | 7 | 0.9906 | 0.9895 | 0.624 s |
| SVM (RBF) | Tanpa PCA | 3736 | 0.9868 | 0.9848 | 11.927 s |
| SVM (RBF) | Dengan PCA (95%) | 7 | 0.9528 | 0.9364 | 0.321 s |
| SVM (Linear) | Dengan PCA (95%) | 7 | 0.9453 | 0.9220 | 5.341 s |

## Cara Menjalankan
1. Buka file `Klasifikasi_Polimer_FTIR_Plastics.ipynb` di Google Colab atau Jupyter Notebook.
2. Unggah dataset `FTIR_PLASTIC_c4.csv` ke direktori kerja yang sama dengan notebook.
3. Jalankan seluruh sel secara berurutan (**Runtime → Run all**).
```[cite: 1]

### Template `requirements.txt` (Opsional)

Klik **Add file → Create new file**, beri nama `requirements.txt`, lalu isi:

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
```[cite: 1]

Setelah itu tinggal klik **Commit changes** — link repository GitHub kamu sudah siap dibagikan ke dosen atau teman kelompok.
