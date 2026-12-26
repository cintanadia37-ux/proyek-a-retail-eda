Proyek A — Cleaning & EDA: Penjualan Retail

Deskripsi Proyek
Eksplorasi dan pembersihan data (Data Cleaning & EDA) pada 1.000 transaksi penjualan retail menggunakan Python (`pandas` dan `matplotlib`) untuk menjawab tren bulanan, kategori terlaris, serta profil pelanggan.

Sumber & Lisensi Dataset
- Nama Dataset: Retail Sales Dataset (oleh Mohammad Talib)
- Sumber: https://www.kaggle.com/datasets/mohammadtalib786/retail-sales-dataset
- Lisensi: CC0: Public Domain (https://creativecommons.org/publicdomain/zero/1.0/)

Ringkasan Langkah Cleaning
1. Standarisasi nama kolom menjadi format `snake_case`.
2. Pemeriksaan *missing values*, baris duplikat, dan konsistensi perhitungan `quantity * price_per_unit == total_amount`.
3. Konversi kolom `date` ke tipe datetime serta validasi nilai numerik (`quantity`, `price_per_unit`, dan `age` > 0).
4. Pembuatan fitur baru (*feature engineering*): kolom `month` dan `age_group`.

Temuan Utama (Insight)
- Total Transaksi: 1.000 transaksi dengan total penjualan 456.000 (rata-rata 456,00 per transaksi).
- Bulan Terlaris: Mei 2023 (`2023-05`) dengan total penjualan 53.150.
- Kategori Omzet #1 vs Unit #1: Electronics menyumbang omzet tertinggi (156.905), sedangkan Clothing mencatat jumlah unit terjual terbanyak (894 unit). Artinya *Clothing* unggul di volume (*high volume*), sementara *Electronics* unggul di nilai transaksi (*high value*).
- Segmen Usia Teratas: Kelompok usia 46–55 tahun memberikan kontribusi penjualan terbesar (100.690).
- Catatan Data: Penjualan `2024-01` tercatat sangat rendah (1.530) karena data tidak mencakup satu bulan penuh.

Rekomendasi Bisnis
1. Prioritaskan stok dan kampanye menjelang Mei sebagai persiapan menghadapi puncak permintaan musiman.
2. Terapkan strategi berbeda per kategori: gunakan *bundling* atau promosi margin tinggi untuk *Electronics*, dan *cross-selling* volume untuk *Clothing*.
3. Sesuaikan komunikasi pemasaran agar tetap relevan dengan segmen penyumbang omzet terbesar (usia 46–55 tahun).

Catatan Penggunaan AI
Kerangka awal kode Python dan struktur `README.md` dibantu oleh AI; seluruh proses pengunduhan dataset, eksekusi di Google Colab, pemeriksaan hasil, dan penyesuaian narasi dilakukan sendiri.
