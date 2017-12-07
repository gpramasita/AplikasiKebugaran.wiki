## Analisis Kebutuhan
### Kebutuhan Fungsional
Daftar kebutuhan fungsional yang dideskripsikan menurut perspektif pengguna adalah sebagai berikut,

| No.  | Kode Fungsi | Nama Fungsi  | Deskripsi |
| ------------- | ------------- | ------------- | ------------- |
| 1.  | APP-1-01  | Menghitung BMI  | Fungsi untuk menghitung apakah berat badan sudah cukup ideal atau belum |
| 2.  | APP-1-02  | Menampilkan Rekomendasi Makanan  | Fungsi untuk menampilkan makanan untuk diet sehat, sesuai dengan hasil perhitungan  |
| 3.  | APP-1-03  | Menghitung Berat Badan Ideal  | Fungsi untuk menghitung perkiraan berat badan sehat yang diinginkan |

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

![Use Case Diagram Aplikasi Kebugaran](https://user-images.githubusercontent.com/24559571/33677487-82c8b48c-daeb-11e7-9106-193b431000cb.png)
Diagram diatas merupakan Use Case dari Aplikasi Kebugaran, dimana seorang aktor yaitu User dapat melakukan dua kegiatan pada aplikasi ini, yang diantaranya adalah "Menghitung BMI", "Menampilkan Rekomendasi Makanan" dan "Menghitung Berat Badan Ideal".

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
| Post-Kondisi  | Menampilkan rekomendasi makanan sehat sesuai dengan range BMI  |
| Alternatif  | -  |

* Use Case Scenario Menampilkan Rekomendasi Makanan

| Item  | Deskripsi |
| ------------- | ------------- |
| Nama Use Case  | Menampilkan Rekomendasi Makanan  |
| Deskripsi  | Menampilkan rekomendasi makanan apa saja yang sesuai dengan range yang sudah ditentukan untuk mendapatkan hasil makanan sehat  |
| Aktor  | User  |
| Pra-Kondisi  | User harus memasukkan inputan pada form BMI  |
| Tindakan  | 1. Sistem mengambil data dari database sesuai dengan perhitungan pada inputan user |
|  |2. Sistem menampilkan hasil yang sesuai dari database  |
| Post-Kondisi  | Menampilkan hasil rekomendasi makanan sehat  |
| Alternatif  | -  |

* Use Case Scenario Menghitung Berat Badan Ideal

| Item  | Deskripsi |
| ------------- | ------------- |
| Nama Use Case  | Menghitung Berat Badan Ideal  |
| Deskripsi  | Menghitung berat badan sehat yang ideal untuk dijadikan target untuk diet sehat  |
| Aktor  | User  |
| Pra-Kondisi  | -  |
| Tindakan  | 1. Sistem meminta inputan kepada user makanan yang ia makan pada form yang disediakan |
|  |2. Inputan user masuk ke dalam sistem  |
|  |3. Sistem menampilkan hasil perhitungan dari inputan user  |
| Post-Kondisi  | Menampilkan hasil perhitungan dari user  |
| Alternatif  | -  |

### Change Control

| Version  | Deskripsi |
| ------------- | ------------- |
| Versi 2.0 | Tampilan aplikasi dengan perhitungan berat badan ideal |
| Versi 2.1 | Tampilan aplikasi dengan perhitungan berat badan ideal dengan membadakan jenis kelamin|
| Versi 2.2 | Tampilan aplikasi dengan perhitungan berat badan ideal, hasil perhitungan dipisah pada activities berbeda|