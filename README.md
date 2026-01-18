# Loan Eligibility Prediction using Machine Learning (SVM)
Proyek ini bertujuan untuk mengembangkan model machine learning yang dapat memprediksi apakah pengajuan pinjaman seseorang akan disetujui atau tidak berdasarkan data latar belakang pemohon. Proyek ini disusun sebagai bagian dari Ujian Akhir Semester (UAS) mata kuliah Probabilitas dan Statistika.
+2

Nama: M. Rafi Al Hakim 

NIM: 312410403 

Kelas: TI.24.A.3 

Program Studi: Teknik Informatika 

Dosen Pembimbing: Dr. Muhamad Fatchan, S.Kom., M.Kom. 

1. Pendahuluan
Model ini memproses berbagai fitur pemohon seperti jenis kelamin, status perkawinan, pendapatan, dan variabel lainnya untuk menentukan kelayakan pinjaman. Algoritma utama yang digunakan adalah Support Vector Machine (SVM) dengan bahasa pemrograman Python.
+2

2. Pustaka (Library) yang Digunakan
Beberapa library utama yang digunakan dalam proyek ini meliputi:

Pandas & NumPy: Manipulasi tabel data dan operasi matematika.

Matplotlib & Seaborn: Visualisasi data dan Analisis Data Eksplorasi (EDA).

Scikit-Learn: Penyediaan algoritma SVM, pembagian data (split), dan evaluasi metrik.

Imblearn: Digunakan untuk teknik oversampling guna menyeimbangkan data.

3. Tahapan Proyek
Langkah 1: Memuat dan Memeriksa Dataset
Data dimuat dari file loan_data.csv. Dilakukan pemeriksaan struktur data melalui fungsi df.shape, df.info(), dan ringkasan statistik df.describe() untuk memahami rata-rata pendapatan serta jumlah pinjaman.
+1

Langkah 2: Analisis Data Eksplorasi (EDA)

Visualisasi Status Pinjaman: Menggunakan pie chart untuk melihat proporsi persetujuan pinjaman.

Analisis Kategori: Menggunakan countplot untuk melihat hubungan antara gender atau status pernikahan dengan status pinjaman.

Deteksi Outlier: Menggunakan boxplot untuk mendeteksi data ekstrem pada pendapatan pemohon.

Langkah 3: Pembersihan dan Prapemrosesan Data

Pembersihan Data: Menghapus data dengan pendapatan > 25.000 atau jumlah pinjaman > 400.000 untuk meminimalisir outlier ekstrem.

Label Encoding: Mengubah data teks (seperti "Male/Female") menjadi angka (0 atau 1) agar dapat diproses oleh komputer.

Pemisahan Data: Data dibagi menjadi data latih (80%) dan data validasi (20%).

Oversampling: Menduplikasi data kelas minoritas menggunakan RandomOverSampler agar model tidak bias.

Normalisasi: Menggunakan StandardScaler untuk menyeragamkan skala data agar pelatihan SVM lebih stabil dan cepat.

Langkah 4: Pengembangan dan Evaluasi Model
Model dilatih menggunakan SVC dengan kernel RBF (Radial Basis Function) yang cocok untuk data non-linear. Evaluasi dilakukan menggunakan:
+1

ROC AUC Score: Mengukur kemampuan model membedakan antar kelas.

Confusion Matrix: Menampilkan jumlah prediksi yang benar (True Positive/Negative) dan yang salah.

Classification Report: Menampilkan metrik Precision, Recall, dan F1-Score secara mendetail.

4. Kesimpulan
Proyek ini berhasil mengimplementasikan model SVM untuk prediksi kelayakan pinjaman. Meskipun demikian, kinerja model masih dapat ditingkatkan di masa depan dengan menggunakan dataset yang lebih luas dan fitur yang lebih beragam