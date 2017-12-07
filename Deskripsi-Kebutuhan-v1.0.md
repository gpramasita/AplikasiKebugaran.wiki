## Analisis Kebutuhan
### Kebutuhan Fungsional
Daftar kebutuhan fungsional yang dideskripsikan menurut perspektif pengguna adalah sebagai berikut,

| No.  | Kode Fungsi | Nama Fungsi  | Deskripsi |
| ------------- | ------------- | ------------- | ------------- |
| 1.  | APP-1-01  | Menghitung BMI  | Fungsi untuk menghitung apakah berat badan sudah cukup ideal atau belum |

### Kebutuhan Non-Fungsional
Daftar kebutuhan non-fungsional yang dideskripsikan menurut perspektif umum, sebagai berikut,

| No.  | Kode Fungsi | Nama Fungsi  | Deskripsi |
| ------------- | ------------- | ------------- | ------------- |
| 1.  | APP-2-01  | Jam Kerja  | Aplikasi dapat diakses selama 1 X 24 Jam  |

### Kebutuhan Antarmuka
**1. Antarmuka Pengguna**

Pengguna dapat menggunakan aplikasi yang ada pada perangkat mobilenya sehingga lebih mudah untuk diakses kapan pun melalui smartphone. Selain itu, pengguna juga dapat dengan mudah memasukkan inputan dengan menggunakan keyboard yang ada pada layar touchscreen.

**2. Antarmuka Perangkat Keras**

Dalam antarmuka ini, hal yang paling dibutuhkan adalah koneksi internet, sehingga data dari rekomendasi dapat ditampilkan oleh perangkat.

**3. Antarmuka Perangkat Lunak**

Aplikasi dikembangkan dengan menggunakan bahasa pemrograman java pada Android Studio, sehingga sistem operasi yang dapat menggunakan aplikasi adalah Android.

# Pemodelan Kebutuhan
**1. Use Case**

![Use Case Diagram Aplikasi Kebugaran](https://user-images.githubusercontent.com/24559571/33692961-a117abd2-db22-11e7-90a3-dc56ac9a736b.png)

Diagram diatas merupakan Use Case dari Aplikasi Kebugaran, dimana seorang aktor yaitu User dapat melakukan dua kegiatan pada aplikasi ini, yang diantaranya adalah "Menghitung BMI".

**2. Use Case Scenario**
* Use Case Scenario Menghitung BMI

| Item  | Deskripsi |
| ------------- | ------------- |
| Nama Use Case  | Menghitung BMI  |
| Deskripsi  | Menghitung body mass index berdasarkan berat badan dan tinggi badan yang diinputkan pada form  |
| Aktor  | User  |
| Pra-Kondisi  | -  |
| Tindakan  | 1. User memasukkan inputan berat badan dan tinggi badan |
| |2. Sistem menerima inputan dan menghitung BMI |
| |3. Sistem menampilkan kriteria tubuh sesuai dengan BMI |
| Post-Kondisi  | Menampilkan hasil perhitungan BMI dan kriteria tubuh sesuai dengan range BMI  |
| Alternatif  | -  |


### Change Control

| Version  | Deskripsi |
| ------------- | ------------- |
| Versi 1.0 | Tampilan aplikasi pertama yang didesain sesuai dengan analisis kebutuhan |
