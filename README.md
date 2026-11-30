# Recruitment Analytics Dashboard
### Analisis Biaya Rekrutmen, Kualitas Kandidat, Efisiensi Perekrutan, dan Hasil Karyawan

**Proyek Portofolio Independen | Data Analytics & Business Intelligence**

**Tools:** Power BI Desktop, Power Query, DAX, DAX Query View, ZoomCharts Drill Down PRO  
**Periode data:** Januari 2024–September 2026  
**Sumber data:** [ZoomCharts — Power BI Challenge November 2026](https://www.zoomcharts.com/en/microsoft-power-bi-custom-visuals/challenges/zoomcharts-power-bi-challenge-november-2026)

---

## 1. Gambaran Proyek

Proyek ini bertujuan mengevaluasi efektivitas proses rekrutmen melalui analisis biaya, sumber kandidat, kualitas pelamar, tahapan seleksi, durasi perekrutan, dan hasil karyawan setelah bergabung dengan perusahaan.

Evaluasi rekrutmen sering kali berfokus pada jumlah pelamar, jumlah karyawan yang berhasil direkrut, serta biaya yang dikeluarkan. Namun, indikator tersebut belum cukup untuk menentukan apakah sumber rekrutmen memberikan hasil yang sesuai dengan kebutuhan perusahaan. Sumber yang menghasilkan banyak pelamar belum tentu memiliki tingkat kualifikasi tinggi, sementara penyedia dengan biaya lebih mahal belum tentu menghasilkan karyawan dengan kinerja atau tingkat bertahan yang lebih baik.

Untuk mengevaluasi hubungan tersebut, dikembangkan dashboard Power BI interaktif yang mencakup tiga area analisis: biaya dan sumber rekrutmen, kualitas kandidat dan efisiensi proses, serta hasil karyawan dalam jangka panjang.

Selain visualisasi dashboard, dilakukan analisis tambahan menggunakan DAX Query View untuk memeriksa perbedaan antarpenyedia, mengevaluasi hasil pada kelompok jabatan yang sebanding, dan memastikan konsistensi perhitungan indikator.

Proyek ini menggunakan dataset publik untuk keperluan analisis mandiri. Temuan dan rekomendasi merupakan hasil evaluasi data, bukan laporan implementasi kebijakan pada perusahaan tertentu.

## 2. Ringkasan Data

Dataset mencakup aktivitas rekrutmen di empat kota, yaitu Berlin, Madrid, Riga, dan Warsaw, dengan delapan penyedia yang dikelompokkan ke dalam empat sumber rekrutmen:

- **External recruiters:** TalentBridge Specialists dan HireFast Recruitment.
- **Paid advertising:** ProNetwork Jobs, ReachBoard, dan SocialReach Ads.
- **Internal sourcing:** Internal Talent Team dan Company Careers.
- **Employee networks:** Employee Referral Programme.

Analisis mencakup beberapa kelompok jabatan, tingkat senioritas, dan periode rekrutmen. Data juga memuat jumlah kandidat pada setiap tahap seleksi, komponen pengeluaran, durasi perekrutan, serta indikator hasil karyawan setelah 90 dan 180 hari.

### Indikator utama

| Indikator | Hasil |
|---|---:|
| Total pelamar | 141.271 |
| Pelamar yang memenuhi kualifikasi | 34.879 |
| Karyawan yang direkrut | 4.048 |
| Total biaya rekrutmen | €9.582.422,74 |
| Biaya per karyawan yang direkrut (CPH) | €2.367,20 |
| Rata-rata waktu rekrutmen | 55,54 hari |
| Karyawan yang memenuhi syarat evaluasi 180 hari | 3.340 |
| Tingkat bertahan 180 hari | 79,46% |
| Tingkat keberhasilan 180 hari | 65,30% |
| Biaya per karyawan yang berhasil (CPSH) | €3.676,94 |

Rata-rata waktu rekrutmen dihitung sejak pembukaan proses rekrutmen hingga karyawan mulai bekerja.

Indikator hasil 180 hari hanya menggunakan karyawan yang telah mencapai masa evaluasi. Karyawan yang belum memenuhi syarat evaluasi tidak dihitung sebagai karyawan yang gagal memenuhi kriteria keberhasilan.

---

## 3. Tujuan dan Pertanyaan Bisnis

Analisis disusun berdasarkan delapan pertanyaan bisnis yang dikelompokkan ke dalam tiga halaman dashboard.

### Halaman 1 — Cost & Sourcing Efficiency

**BQ1.** Bagaimana distribusi pengeluaran rekrutmen berdasarkan sumber, penyedia, dan kategori biaya?

**BQ2.** Bagaimana biaya per karyawan yang direkrut berbeda antarpenyedia, jabatan, dan tingkat senioritas?

**BQ6.** Bagaimana proporsi pengeluaran setiap sumber rekrutmen dibandingkan dengan kontribusinya terhadap jumlah karyawan yang direkrut?

### Halaman 2 — Candidate Quality & Hiring Efficiency

**BQ3.** Sumber rekrutmen mana yang menghasilkan pelamar berkualifikasi, baik berdasarkan jumlah maupun tingkat kualifikasi?

**BQ4.** Pada tahap seleksi mana terjadi penurunan jumlah kandidat terbesar, dan bagaimana perbedaannya antarpenyedia?

**BQ5.** Bagaimana hubungan antara biaya rekrutmen, durasi perekrutan, dan hasil perekrutan dari berbagai penyedia?

### Halaman 3 — Long-Term Hiring Value

**BQ7.** Bagaimana tingkat kelulusan masa percobaan, tingkat bertahan, dan keberhasilan karyawan setelah 180 hari berbeda antar sumber rekrutmen?

**BQ8.** Bagaimana penilaian efisiensi biaya berubah ketika biaya rekrutmen dibandingkan dengan jumlah karyawan yang memenuhi kriteria keberhasilan 180 hari?

---

## 4. Pengolahan Data dan Metodologi

### 4.1. Persiapan dan validasi data

Data disiapkan menggunakan Power Query dan diperiksa sebelum digunakan dalam model analisis. Pemeriksaan mencakup kesesuaian tipe data, format angka dan tanggal, serta konsistensi nilai yang digunakan untuk menghitung indikator.

Perhitungan juga divalidasi untuk memastikan bahwa jumlah pelamar, tahapan seleksi, karyawan yang direkrut, dan komponen biaya tetap konsisten ketika data dikelompokkan berdasarkan tahun, kota, sumber rekrutmen, dan jabatan.

Perhatian khusus diberikan pada indikator hasil 90 dan 180 hari agar karyawan yang belum mencapai periode evaluasi tidak tercampur dengan karyawan yang sudah dapat dinilai.

### 4.2. Pemodelan data

Model Power BI disusun menggunakan pendekatan dimensional dengan satu tabel fakta utama dan empat tabel dimensi:

| Tabel | Fungsi |
|---|---|
| `FactRecruitmentTable` | Menyimpan metrik aktivitas, biaya, tahapan seleksi, dan hasil rekrutmen |
| `DimDateTable` | Mendukung analisis berdasarkan periode rekrutmen |
| `DimRoleTable` | Menyimpan informasi departemen, kelompok jabatan, posisi, dan senioritas |
| `DimChannelTable` | Menyimpan kelompok sumber rekrutmen, kanal, dan penyedia |
| `DimLocationTable` | Mendukung analisis berdasarkan lokasi |

Relasi antartabel menggunakan hubungan satu-ke-banyak dengan arah penyaringan tunggal dari tabel dimensi menuju tabel fakta.

Struktur ini memungkinkan indikator yang sama dianalisis dalam berbagai konteks tanpa membuat perhitungan terpisah untuk setiap kombinasi filter.

### 4.3. Pengembangan indikator menggunakan DAX

DAX digunakan untuk menghitung metrik biaya, kualitas kandidat, konversi tahap seleksi, dan hasil rekrutmen.

Beberapa indikator utama meliputi:

| Indikator | Definisi |
|---|---|
| CPH | Total biaya rekrutmen dibagi jumlah karyawan yang direkrut |
| Qualification Rate | Pelamar yang memenuhi kualifikasi dibagi total pelamar |
| Stage Conversion Rate | Jumlah kandidat yang mencapai tahap berikutnya dibagi jumlah kandidat pada tahap sebelumnya |
| Stage Loss Count | Selisih jumlah kandidat antara dua tahap seleksi berurutan |
| Offer Acceptance Rate | Penawaran yang diterima dibagi seluruh penawaran |
| 180-Day Retention Rate | Karyawan yang bertahan dibagi karyawan yang memenuhi syarat evaluasi 180 hari |
| 180-Day Success Rate | Karyawan yang memenuhi kriteria keberhasilan dibagi karyawan yang memenuhi syarat evaluasi 180 hari |
| CPSH | Biaya rekrutmen pada kelompok yang telah memenuhi syarat evaluasi 180 hari dibagi jumlah karyawan yang berhasil dalam kelompok tersebut |

Penghitungan CPSH menggunakan biaya dari kelompok rekrutmen yang telah mencapai masa evaluasi 180 hari. Pendekatan ini menjaga kesesuaian antara kelompok biaya yang dihitung dan karyawan yang telah memiliki hasil evaluasi.

### 4.4. Pengembangan dan pemeriksaan dashboard

Dashboard dibangun dalam tiga halaman menggunakan visual Power BI dan ZoomCharts Drill Down PRO.

Fitur interaktif mencakup penyaringan berdasarkan tahun, kota, dan senioritas, navigasi antarhalaman, serta penelusuran data dari kategori umum menuju tingkat yang lebih rinci.

Setelah pengembangan, dilakukan pemeriksaan terhadap hasil indikator, hubungan antartabel, konteks filter, pengurutan visual, dan konsistensi perhitungan.

Analisis tambahan dilakukan melalui DAX Query View untuk membandingkan berbagai kelompok secara bersamaan, termasuk perbandingan biaya antarpihak dalam kelompok jabatan, kota, dan periode yang sama.

---

## 5. Struktur Dashboard

### Halaman 1 — Cost & Sourcing Efficiency

Halaman ini menampilkan total pengeluaran rekrutmen, jumlah karyawan yang direkrut, CPH, serta distribusi biaya menurut sumber rekrutmen.

Visualisasi digunakan untuk mengidentifikasi konsentrasi pengeluaran, membandingkan komponen biaya, dan menelusuri perbedaan kontribusi pengeluaran maupun hasil perekrutan.

Analisis tambahan dilakukan untuk membandingkan biaya penyedia eksternal pada posisi dan kondisi rekrutmen yang lebih sebanding.

### Halaman 2 — Candidate Quality & Hiring Efficiency

Halaman kedua berfokus pada jumlah pelamar, tingkat kualifikasi awal, perpindahan kandidat melalui tahapan seleksi, biaya rekrutmen, dan waktu yang diperlukan hingga karyawan mulai bekerja.

Dashboard membantu mengidentifikasi sumber dengan volume pelamar tinggi, tahap dengan penurunan kandidat besar, serta perbedaan biaya dan waktu rekrutmen antarpenyedia.

### Halaman 3 — Long-Term Hiring Value

Halaman ketiga mengevaluasi hasil karyawan setelah direkrut, termasuk kelulusan masa percobaan, tingkat bertahan 180 hari, tingkat keberhasilan 180 hari, serta CPSH.

Perbandingan menggunakan kelompok karyawan yang telah memenuhi syarat evaluasi agar hasil yang belum tersedia tidak dianggap sebagai kegagalan.

Halaman ini melengkapi analisis biaya awal dengan mempertimbangkan hasil karyawan setelah bergabung.

---

## 6. Hasil Analisis Utama

### 6.1. Pengeluaran terkonsentrasi pada penyedia eksternal

*External recruiters* menyerap 59,17% dari seluruh biaya rekrutmen, tetapi hanya menghasilkan 12,35% karyawan yang direkrut. TalentBridge Specialists sendiri menyumbang 42,52% dari seluruh pengeluaran perusahaan.

Konsentrasi ini menjadikan biaya agensi sebagai prioritas evaluasi. Namun, perbedaan pengeluaran tidak langsung menunjukkan ketidakefisienan karena agensi dapat menangani posisi dengan kebutuhan yang berbeda dari sumber rekrutmen lainnya.

### 6.2. Volume pelamar yang besar tidak selalu menghasilkan tingkat kualifikasi tinggi

*Paid advertising* menghasilkan 107.791 pelamar dengan tingkat kualifikasi awal sebesar 14,82%. Walaupun persentasenya rendah, sumber ini tetap menghasilkan jumlah pelamar berkualifikasi terbanyak, yaitu 15.978 orang.

Pada tingkat penyedia, SocialReach Ads menerima 58.453 pelamar dengan tingkat kualifikasi 9,49%, sedangkan ProNetwork Jobs menghasilkan lebih banyak pelamar berkualifikasi dari jumlah pelamar awal yang jauh lebih kecil.

Perbedaan tersebut menunjukkan perlunya pemeriksaan ketepatan sasaran iklan dan kesesuaian persyaratan lowongan.

### 6.3. Penurunan kandidat terbesar terjadi pada seleksi awal dan setelah wawancara

Sebanyak 75,31% pelamar tidak berlanjut dari tahap awal menuju tahap memenuhi kualifikasi. Penurunan tersebut merupakan yang terbesar dalam proses seleksi.

Tahap wawancara menuju penawaran juga menunjukkan penurunan sebesar 72,52%, dengan hanya 27,48% kandidat yang diwawancarai berlanjut menerima penawaran.

Kedua tahap tersebut perlu dievaluasi, tetapi besarnya penurunan belum dapat dianggap sebagai masalah proses tanpa informasi mengenai standar seleksi dan alasan kandidat tidak melanjutkan.

### 6.4. Biaya awal yang rendah belum tentu menghasilkan CPSH yang rendah

*Internal sourcing* memiliki CPSH paling rendah, yaitu €1.388,72. *Employee networks* memiliki tingkat keberhasilan 180 hari tertinggi sebesar 81,85%, dengan CPSH €1.637,83.

Sebaliknya, *Paid advertising* memiliki CPH awal lebih rendah daripada *Employee networks*, tetapi CPSH-nya lebih tinggi, yaitu €2.064,34.

Temuan ini menunjukkan bahwa penilaian biaya rekrutmen perlu mempertimbangkan hasil karyawan setelah bergabung, bukan hanya biaya untuk menghasilkan satu perekrutan.

### 6.5. TalentBridge memiliki hasil jangka panjang lebih baik daripada HireFast, dengan biaya lebih tinggi

TalentBridge Specialists mencatat tingkat keberhasilan 180 hari sebesar 82,05%, dibandingkan 56,08% pada HireFast Recruitment. Tingkat bertahan 180 hari TalentBridge juga lebih tinggi, yaitu 91,45%, dibandingkan 71,96%.

Namun, CPSH TalentBridge sebesar €17.989,64 masih lebih tinggi daripada HireFast sebesar €12.537,16.

Perbedaan ini menunjukkan bahwa hasil karyawan TalentBridge yang lebih baik mengurangi kesenjangan biaya per karyawan yang berhasil, tetapi belum menghilangkannya. Pemilihan penyedia tetap perlu mempertimbangkan kebutuhan masing-masing posisi.

### 6.6. Hasil sumber rekrutmen berbeda menurut kelompok jabatan

*Internal sourcing* mencatat tingkat keberhasilan 180 hari yang lebih tinggi dan CPSH lebih rendah daripada *Paid advertising* pada sebelas dari dua belas kelompok jabatan yang dianalisis.

Sementara itu, *Employee networks* menunjukkan hasil yang relatif kuat pada Logistics dan Service Delivery, dengan tingkat keberhasilan 180 hari masing-masing sebesar 87,50% dan 90,58%.

Hasil tersebut menunjukkan peluang untuk mengevaluasi strategi rekrutmen berdasarkan kelompok jabatan, bukan hanya menggunakan satu pola alokasi untuk seluruh perusahaan.

---

## 7. Rekomendasi Bisnis

Berdasarkan temuan analisis, terdapat beberapa langkah yang dapat dipertimbangkan oleh tim HR.

**Evaluasi kerja sama agensi eksternal.** Biaya TalentBridge dan HireFast perlu dibandingkan bersama hasil rekrutmen untuk posisi yang sebanding. Evaluasi sebaiknya mencakup biaya, waktu rekrutmen, kualitas kandidat, dan keberhasilan karyawan setelah 180 hari.

**Tinjau efektivitas iklan rekrutmen.** SocialReach Ads layak menjadi prioritas karena menunjukkan kombinasi tingkat kualifikasi awal dan tingkat keberhasilan 180 hari yang rendah. Pemeriksaan dapat difokuskan pada penargetan iklan, kejelasan persyaratan, dan penyaringan awal.

**Uji peningkatan penggunaan sumber internal dan referensi.** *Internal sourcing* dapat dievaluasi lebih lanjut untuk Data & Analytics dan Engineering, sementara *Employee networks* relevan untuk Logistics dan Service Delivery. Perubahan alokasi sebaiknya diuji terlebih dahulu dengan mempertimbangkan kapasitas dan kebutuhan rekrutmen.

**Perbaiki pencatatan alasan kandidat tidak berlanjut.** Data mengenai hasil wawancara dan alasan penolakan diperlukan untuk mengetahui apakah penurunan kandidat disebabkan oleh proses seleksi yang memang diperlukan atau hambatan yang dapat diperbaiki.

**Pantau hasil karyawan setelah direkrut.** Evaluasi sumber rekrutmen sebaiknya menggabungkan biaya, kualitas kandidat, waktu rekrutmen, tingkat bertahan, dan keberhasilan 180 hari dengan menggunakan kelompok evaluasi yang sesuai.

Rekomendasi ini merupakan usulan berdasarkan hasil analisis dan belum diuji melalui implementasi operasional.

---

## 8. Keterbatasan Analisis

Analisis ini bersifat deskriptif. Perbedaan antarpenyedia atau sumber rekrutmen tidak dapat secara langsung dianggap sebagai hubungan sebab-akibat.

Dataset tidak menyediakan seluruh informasi yang diperlukan untuk mengevaluasi keputusan rekrutmen, seperti target kebutuhan tenaga kerja, rincian kontrak agensi, alasan penolakan kandidat, dan nilai finansial yang dihasilkan setiap karyawan.

Perbandingan pada kelompok jabatan yang lebih rinci juga memiliki keterbatasan jumlah sampel. Oleh karena itu, hasilnya perlu digunakan secara hati-hati sebelum dijadikan dasar perubahan alokasi anggaran.

Selain itu, data 2026 hanya mencakup Januari–September. Dari 1.277 karyawan yang direkrut pada tahun tersebut, baru 569 orang atau 44,56% yang memenuhi syarat evaluasi 180 hari. Sebanyak 708 karyawan belum dapat dinilai.

Hasil keberhasilan 180 hari pada 2026 dengan demikian belum mewakili keseluruhan karyawan yang direkrut selama periode tersebut.

---

## 9. Struktur Repository

Repository ini disusun untuk menyediakan berkas Power BI, dokumentasi dashboard, serta DAX Query yang digunakan dalam investigasi tambahan.

- `dashboard/Recruitment_Analytics.pbix` — Berkas Power BI asli yang memuat model data, DAX measures, dan tiga halaman dashboard.
- `reports/Recruitment_Dashboard.pdf` — Versi PDF dari tiga halaman dashboard agar visualisasi dapat dilihat tanpa Power BI.
- `screenshots/` — Gambar masing-masing halaman dashboard.
- `dax/` — Skrip DAX Query untuk pemeriksaan indikator dan analisis berdasarkan sumber, jabatan, serta periode rekrutmen.
- `README.md` — Dokumentasi proyek, metodologi, hasil analisis, dan rekomendasi.

### Akses hasil proyek

[Lihat Dashboard (PDF)](./Recruitment%20Analysis%20Dashboard%20-%20Zoomchart%20November%202026%20Challenge.pdf)

[Unduh File Power BI (.pbix)](./Recruitment%20Analysis%20Dashboard%20-%20Zoomchart%20November%202026%20Challenge.pbix)

Berkas `.pbix` dapat dibuka menggunakan Power BI Desktop. Beberapa visual menggunakan ZoomCharts Drill Down PRO dan mungkin memerlukan lisensi yang sesuai agar seluruh fiturnya dapat ditampilkan atau digunakan di lingkungan lain.

Versi PDF disediakan sebagai alternatif untuk melihat tampilan dashboard tanpa lisensi Power BI atau ZoomCharts.

---

## 10. Sumber Data dan Atribusi

Dataset berasal dari materi publik ZoomCharts untuk Power BI Challenge November 2026:

[ZoomCharts — November 2026 Power BI Challenge](https://www.zoomcharts.com/en/microsoft-power-bi-custom-visuals/challenges/zoomcharts-power-bi-challenge-november-2026)

Pengolahan data, pengembangan model Power BI, perhitungan DAX, desain dashboard, validasi indikator, dan interpretasi hasil dilakukan sebagai proyek portofolio independen.

Data dan hasil analisis digunakan untuk menunjukkan pendekatan evaluasi rekrutmen berbasis data dan tidak merepresentasikan laporan operasional resmi dari organisasi tertentu.

---

## 11. Kesimpulan

Proyek ini menunjukkan bagaimana evaluasi rekrutmen dapat dikembangkan dari pelaporan biaya dan jumlah perekrutan menjadi analisis yang mempertimbangkan kualitas kandidat, efisiensi seleksi, serta hasil karyawan setelah bergabung.

Temuan utama memperlihatkan adanya konsentrasi biaya pada agensi eksternal, perbedaan tingkat kualifikasi antarpenyedia, serta perubahan penilaian efisiensi ketika biaya dibandingkan dengan keberhasilan karyawan pada 180 hari.

Analisis juga menunjukkan bahwa sumber rekrutmen yang memberikan hasil baik dapat berbeda menurut jenis jabatan. Oleh karena itu, evaluasi dan perbaikan sebaiknya dilakukan secara terarah dengan mempertimbangkan biaya, kapasitas, kebutuhan posisi, dan hasil karyawan.

Dashboard dan analisis tambahan ini dikembangkan sebagai contoh penerapan Power BI, DAX, pemodelan data, validasi metrik, dan analisis bisnis untuk mendukung pengambilan keputusan berbasis data.
