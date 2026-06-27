# CASE 1: Transformasi Net Revenue Management di Industri FMCG

## Profil Klien

Tirta Kencana Beverages adalah produsen minuman regional terkemuka di Asia Tenggara yang memproduksi minuman berkarbonasi, teh siap minum, dan minuman energi. Perusahaan ini mengoperasikan jaringan distribusi yang mencakup rantai grosir modern, toko kelontong tradisional, dan gerai ritel format kecil. Tirta Kencana memiliki pendapatan tahunan sebesar USD 2,4 miliar, namun saat ini sedang menghadapi tekanan profitabilitas yang signifikan akibat lonjakan biaya bahan baku dan tingginya inefisiensi promosi.

## Masalah Bisnis

Tirta Kencana Beverages menghadapi penurunan margin operasional yang konsisten, menyusut dari 14% menjadi 9% dalam tiga tahun terakhir. Meskipun pendapatan kotor tumbuh sebesar 3,5% per tahun, pendapatan bersih perusahaan stagnan. Masalah utama terletak pada kebocoran margin (gross-to-net leakage) yang sangat ekstrem. Biaya promosi perdagangan, diskon ritel, dan insentif distributor membengkak tanpa menghasilkan pertumbuhan volume yang berkelanjutan, di mana 72% dari kampanye promosi yang dijalankan gagal mencapai titik impas. Struktur harga yang ada saat ini juga kurang konsisten antar saluran distribusi, sehingga memicu konflik harga antar peritel utama.

## Mengapa Masalah Ini Penting

Erosi pendapatan bersih ini secara langsung membatasi kapasitas investasi dan menurunkan profitabilitas perusahaan secara drastis. Jika tren penurunan margin ini dibiarkan berlanjut selama 24 bulan ke depan, laba operasional tahunan perusahaan diproyeksikan akan menyusut sebesar USD 120 juta. Selain itu, ketergantungan pada diskon harga yang terlalu dalam merusak ekuitas merek jangka panjang, mendegradasi persepsi konsumen dari merek minuman premium menjadi produk komoditas, serta meningkatkan kekuatan tawar peritel yang menuntut subsidi promosi lebih tinggi.

## Tujuan Konsultasi
Tujuan utama dari proyek ini adalah merancang dan menerapkan kerangka kerja Manajemen Pendapatan Bersih (Net Revenue Management/NRM) terintegrasi untuk memulihkan margin operasional sebesar 300 basis poin dalam waktu 18 hari.4 Fokus utama mencakup optimasi harga portofolio merek, arsitektur kemasan dan harga (pack price architecture), manajemen bauran produk aktif, serta efisiensi pengeluaran promosi perdagangan.

## Pertanyaan Kunci

| Pertanyaan Kunci | Metrik Bisnis Terkait |
| --- | --- |
| Berapa tingkat kebocoran dari harga kotor ke harga bersih di setiap saluran penjualan? | Rasio Gross-to-Net, Margin Kontribusi |
| Bagaimana sensitivitas harga bauran produk bervariasi berdasarkan wilayah dan saluran? | Koefisien Elastisitas Harga |
| Bagaimana menyusun tangga harga produk (price ladder) untuk meminimalkan kanibalisasi? | Indeks Kanibalisasi Volume |
| Mekanisme promosi mana yang menghasilkan ROI positif dan mana yang mendilusi margin? | ROI Promosi, Volume Penjualan Inkremental |
| Bagaimana merestrukturisasi insentif perdagangan agar mendorong perilaku pertumbuhan peritel? | Tingkat Kepatuhan Program Trade Spend |

## Data yang Tersedia

| Nama Dataset | Deskripsi Variabel | Tingkat Granularitas |
| --- | --- | --- |
| Transaksi Penjualan | Pendapatan kotor, diskon, rebate, biaya COGS | Tingkat SKU per Ritel per Bulan |
| Log Promosi Perdagangan | Mekanisme promosi, durasi, investasi trade spend, volume lift | Tingkat Aktivitas Kampanye |
| Data Pemindai Ritel (POS) | Harga jual kompetitor, pangsa pasar, penetrasi rumah tangga | Mingguan per Wilayah |
| Buku Besar Biaya Melayani | Biaya logistik, penanganan gudang, biaya pengiriman | Per Pengiriman Pelanggan |

## Analisis yang Direkomendasikan

Analisis utama dimulai dengan membangun Diagnostik Gross-to-Net Waterfall secara granular untuk memetakan setiap elemen pengurangan dari harga katalog hingga margin bersih. Langkah berikutnya adalah Pemodelan Elastisitas Harga menggunakan data transaksi historis untuk mengidentifikasi ambang batas harga optimal. Elastisitas harga didefinisikan sebagai:

Koefisien ini digunakan untuk merancang ulang Arsitektur Kemasan dan Harga (Pack Price Architecture) guna memisahkan penawaran kemasan bernilai tinggi dengan kemasan konsumsi harian. Terakhir, Evaluasi ROI Promosi dilakukan untuk mengisolasi volume penjualan dasar (baseline volume) dari volume inkremental yang didorong oleh promosi.

## Deliverables yang Diharapkan

| Deliverable | Output Spesifik | Pemilik Operasional |
| --- | --- | --- |
| Peta Jalan Gross-to-Net | Dashboard visual kebocoran margin dan area perbaikan | Chief Financial Officer |
| Katalog Arsitektur Kemasan Baru | Rekomendasi portofolio kemasan dan struktur harga optimal | VP Brand Marketing |
| Buku Panduan Promosi Perdagangan | Matriks keputusan promosi yang disetujui berdasarkan ROI | VP Sales |
| Model Finansial Skenario Harga | Simulator dampak perubahan harga terhadap EBITDA total | Direktur Perencanaan Keuangan |

## Potensi Rekomendasi

Hasil analisis diarahkan untuk mendukung perubahan strategi komersial Tirta Kencana dari fokus volume menjadi fokus penciptaan nilai. Rekomendasi mencakup eliminasi 40% promosi dengan ROI negatif dan pengalihan anggaran ke aktivitas aktivasi merek di dalam toko. Selain itu, disarankan peluncuran kemasan kaleng premium berukuran ramping (sleek can) yang ditargetkan khusus untuk saluran modern format kecil, guna mengamankan margin per liter yang lebih tinggi sekaligus menghindari perbandingan harga langsung dengan kemasan botol besar di saluran grosir.

## Sudut Pandang Presentasi Eksekutif
Pemaparan kepada Chief Executive Officer harus difokuskan pada narasi bahwa profitabilitas tidak hilang karena lemahnya permintaan pasar, melainkan akibat inefisiensi alokasi anggaran komersial di tingkat distributor. Rencana strategis ini mengusulkan restrukturisasi portofolio kemasan dan pengendalian disiplin promosi secara terpusat. Dengan mengendalikan kebocoran margin ini, perusahaan dapat mengamankan pertumbuhan EBITDA secara instan tanpa mengorbankan pangsa pasar keseluruhan.

## Nilai Portofolio
Proyek ini membuktikan kemampuan analisis komersial tingkat tinggi, pemahaman mendalam tentang ekonomi ritel, dan keahlian dalam merancang arsitektur harga yang kompleks. Keterampilan yang ditunjukkan mencakup pemecahan masalah berbasis data, pemodelan keuangan sensitivitas, dan penyusunan strategi pertumbuhan top-line yang selaras dengan efisiensi margin operasional.