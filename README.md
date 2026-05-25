# Praktikum 9 - Algoritma Genetika

- **Nama:** Ermas Muhammad Syatafa
- **NIM:** H1D024030
- **Mata Kuliah:** Praktikum Kecerdasan Buatan (F)

## Deskripsi Singkat
Repositori ini berisi implementasi **Algoritma Genetika** menggunakan bahasa pemrograman Python untuk menyelesaikan studi kasus **Knapsack Problem**. 

Tujuan utama dari program ini adalah mencari kombinasi barang terbaik untuk dimasukkan ke dalam wadah (tas) dengan batas kapasitas maksimal 50. Program akan mengevaluasi dan mencari kombinasi barang yang mampu memberikan total nilai (profit) tertinggi tanpa melebihi batas bobot tersebut.

**Catatan:** Karena Algoritma Genetika bersifat probabilistik (menggunakan fungsi *random* pada tahap inisialisasi populasi, seleksi, *crossover*, dan mutasi), maka hasil kombinasi barang dan nilai *fitness* dapat berbeda-beda setiap kali program dieksekusi. 

## Struktur Program
Kode program dibagi menjadi beberapa modul yang merepresentasikan tahapan dalam Algoritma Genetika:
* `inisiasipopulasi.py`: Membangkitkan populasi awal yang berisi kumpulan calon solusi secara acak.
* `EvaluasiFitness.py`: Menghitung nilai *fitness* tiap individu. Apabila total bobot solusi melebihi kapasitas tas, individu tersebut akan diberikan penalti (nilai *fitness* menjadi 0).
* `selection.py`: Memilih individu terbaik (*parent*) menggunakan metode *Roulette Wheel Selection* dan *Tournament Selection* untuk diturunkan ke generasi berikutnya.
* `crossover.py`: Melakukan persilangan gen antara dua *parent* untuk menghasilkan keturunan (anak) baru.
* `mutation.py`: Melakukan perubahan nilai gen secara acak untuk mempertahankan variasi solusi dan mencegah algoritma berhenti pada *local optimum*.
* `main.py`: Modul utama untuk mengeksekusi seluruh siklus algoritma secara berulang selama 50 generasi.

## Hasil dan Evaluasi Program
Setelah program dieksekusi selama 50 generasi, diperoleh hasil optimal sebagai berikut:

### 1. Output Terminal
Berdasarkan hasil eksekusi terbaik, program menemukan solusi optimal dengan memilih kombinasi **Barang1, Barang6, Barang7, Barang8, dan Barang9**. Total bobot dari kombinasi ini bernilai 47 (mendekati batas kapasitas maksimal 50), dengan pencapaian nilai *fitness* (profit) tertinggi sebesar **325**.

<img width="634" height="666" alt="Cuplikan layar 2026-05-25 193355" src="https://github.com/user-attachments/assets/82f663ca-2bd6-4b5e-b8b6-519ccf62aee8" />


### 2. Grafik Perkembangan Fitness
Visualisasi grafik menunjukkan fluktuasi dan peningkatan kualitas solusi seiring bertambahnya generasi. Garis biru merepresentasikan nilai fitness tertinggi pada setiap generasi. Berdasarkan grafik, program sempat menyentuh titik puncak profit (325) sebelum akhirnya melakukan konvergensi, menunjukkan bahwa algoritma mampu mengeksplorasi berbagai kemungkinan untuk menyimpan rekam jejak individu terbaik secara keseluruhan.

<img width="1453" height="824" alt="Cuplikan layar 2026-05-25 193318" src="https://github.com/user-attachments/assets/fa27b082-8840-4af8-ac9a-a7d9488ad47c" />
