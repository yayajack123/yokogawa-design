# PRD — Website Company Profile Enertech Burner Group

**Status:** Draft awal  
**Tanggal:** 13 November 2026  
**Cakupan:** Bentone, Giersch, dan Nu-Way  
**Implementasi:** Bertahap, dimulai dari Project 1 yang masih perlu ditentukan

## 1. Latar belakang

Enertech Burner Group memiliki tiga brand di industri burner dengan identitas dan pasar masing-masing:

- **Bentone** — Swedia: [bentone.se](https://bentone.se/)
- **Giersch** — Jerman: [giersch.de](https://www.giersch.de/)
- **Nu-Way** — Inggris: [nu-way.co.uk](https://www.nu-way.co.uk/)

Klien membutuhkan penawaran untuk tiga website company profile. Pengembangan dilakukan bertahap, dimulai dari Project 1. Setiap website mempertahankan identitas brand masing-masing, sementara pengelolaan konten diharapkan dapat dilakukan melalui satu admin.

Pada tahap lanjutan, klien ingin distributor dapat melakukan order melalui ketiga website. Fitur transaksi tersebut tidak termasuk implementasi homepage awal dan perlu direncanakan sebagai ruang lingkup tersendiri.

## 2. Tujuan

1. Menampilkan profil dan identitas masing-masing brand secara jelas.
2. Membantu calon pelanggan menemukan produk dan informasi teknis.
3. Memudahkan pengunjung menghubungi tim yang tepat.
4. Menyiapkan struktur konten yang dapat diuji dengan satu CMS bersama.
5. Menyiapkan dasar untuk pengembangan fitur distributor dan order pada tahap lanjutan.

## 3. Target pengguna

| Pengguna | Kebutuhan utama |
| --- | --- |
| Calon pelanggan industri | Memahami produk dan menghubungi tim penjualan. |
| Distributor atau partner | Menemukan produk dan dokumen teknis. |
| Konsultan atau teknisi | Melihat informasi produk yang relevan. |
| Admin konten | Mengelola informasi tiga brand melalui satu tempat. |

## 4. Cakupan tahap awal

Tahap desain mencakup company profile dan rancangan pengalaman e-commerce distributor untuk ketiga brand. Implementasi awal tetap berfokus pada homepage. Cakupan desain meliputi:

- Tiga arah visual yang mempertahankan identitas masing-masing brand.
- Satu homepage untuk setiap brand.
- Layout responsif untuk desktop dan mobile.
- Navigasi menuju halaman yang direncanakan.
- Area produk, profil singkat, dan kontak.
- Struktur konten yang dapat dihubungkan ke CMS pada tahap uji berikutnya.
- Rancangan layar dan alur distributor untuk autentikasi, client, produk, keranjang, order, dan invoice.

**Di luar implementasi awal:** fungsi login distributor, harga khusus, keranjang, order, invoice, OTP, dan integrasi ERP. Fitur-fitur ini termasuk dalam cakupan desain, tetapi tidak dianggap berfungsi sampai tahap implementasinya disepakati.

## 5. Struktur website yang direncanakan

Struktur berikut menjadi titik awal untuk setiap brand dan dapat berubah setelah inventarisasi website dan konten klien.

| Halaman | Tujuan |
| --- | --- |
| Home | Memperkenalkan brand dan mengarahkan pengunjung ke produk atau kontak. |
| About | Menjelaskan profil dan kapabilitas brand. |
| Products | Menampilkan kategori dan daftar produk. |
| Product detail | Menampilkan informasi, varian, dan dokumen produk. |
| Resources / Downloads | Memudahkan pengunjung menemukan dokumen teknis. |
| Contact | Menampilkan kontak dan jalur inquiry. |

Pada tahap awal, hanya homepage yang dibuat. Navigasi menuju halaman lain harus ditangani dengan jelas agar tidak memberi kesan halaman tersebut sudah tersedia jika belum dibangun.

## 6. Kebutuhan homepage per brand

Ketiga homepage memiliki tujuan yang sama, tetapi desain dan kontennya harus mengikuti masing-masing brand. Website yang diberikan menjadi referensi awal; klaim dan aset harus diverifikasi sebelum digunakan.

| Brand | Arah homepage | Konten yang perlu disiapkan |
| --- | --- | --- |
| Bentone | Memperkenalkan brand, lini burner, dan jalur kontak. | Logo, panduan brand, foto, kategori produk, dan teks profil. |
| Giersch | Memperkenalkan brand, lini produk, dan informasi untuk calon pelanggan. | Logo, panduan brand, foto, kategori produk, dan teks profil. |
| Nu-Way | Memperkenalkan brand, lini burner, dan jalur kontak. | Logo, panduan brand, foto, kategori produk, dan teks profil. |

Susunan awal masing-masing homepage:

1. Header dan navigasi.
2. Hero dengan pesan utama brand.
3. Perkenalan singkat brand.
4. Sorotan kategori produk.
5. Informasi kapabilitas atau aplikasi, jika kontennya tersedia.
6. Ajakan menghubungi tim.
7. Footer dengan informasi kontak dan navigasi.

Susunan ini belum mengunci desain. Masing-masing brand dapat memiliki komposisi berbeda sesuai identitas dan materi yang tersedia.

## 7. Cakupan desain e-commerce distributor

Alur distributor perlu dirancang sejak awal untuk ketiga brand. Desain dapat menggunakan pola komponen bersama, sambil mempertahankan identitas masing-masing brand. Data contoh harus ditandai sebagai data prototipe dan tidak dianggap sebagai data produk atau harga resmi.

| Modul | Layar dan fungsi yang perlu dirancang |
| --- | --- |
| Login / logout | Layar login, permintaan dan verifikasi OTP SMS, logout, serta kondisi OTP salah atau kedaluwarsa. |
| Client | Daftar dan detail client, formulir tambah dan ubah, serta konfirmasi penghapusan. |
| Product | Daftar dan filter produk, detail dan pilihan varian, akses dokumen PDF, serta aksi menambahkan produk ke keranjang. |
| Cart | Daftar produk dan varian yang dipilih, perubahan jumlah, penghapusan item, ringkasan, dan langkah menuju pembuatan order. |
| Order | Pembuatan order, konfirmasi, daftar dan detail order, filter, serta status order. |
| Invoice | Daftar dan detail invoice, filter, status, serta alur pengiriman invoice kepada client. |

Setiap layar perlu mempertimbangkan tampilan desktop dan mobile, navigasi keyboard, label yang jelas, dan kondisi kosong, loading, error, serta sukses yang relevan. Nama status order dan invoice, aturan harga, serta field formulir harus dikonfirmasi sebelum desain final.

### Alur utama yang perlu diprototipkan

1. Distributor login dengan OTP SMS.
2. Distributor mengelola atau memilih client.
3. Distributor mencari produk, melihat detail dan varian, lalu menambahkannya ke keranjang.
4. Distributor meninjau keranjang dan membuat order.
5. Distributor memantau status order dan melihat invoice.
6. Distributor mengirim invoice kepada client melalui kanal yang akan ditentukan.

Dashboard admin bersama dan pengelolaan PDF perlu dirancang lebih lanjut setelah peran pengguna dan alur operasional dikonfirmasi. Desain distributor tidak dengan sendirinya membuktikan bahwa autentikasi, pembayaran, order, invoice, atau integrasi ERP sudah berfungsi.

## 8. Kebutuhan konten dan CMS

Saat prototipe HTML dibuat, konten sebaiknya dipisahkan secara jelas berdasarkan brand agar mudah dipetakan ke CMS. Kandidat konten yang akan diuji:

- Nama dan logo brand.
- Judul, deskripsi, dan gambar hero.
- Teks profil perusahaan.
- Kategori atau sorotan produk.
- Informasi kontak.
- Metadata halaman untuk mesin pencari.

### Kriteria keberhasilan uji CMS

1. Admin masuk ke satu dashboard.
2. Admin dapat memilih konten untuk salah satu dari tiga brand.
3. Perubahan konten satu brand tampil di website brand tersebut.
4. Perubahan tersebut tidak mengubah konten dua brand lainnya.

Pemilihan CMS dan batas paket gratis akan dievaluasi pada tahap uji. Koneksi perlu dibuat dan diuji; mengunggah HTML dan CSS ke Lovable tidak otomatis menghubungkannya ke CMS. Satu dashboard juga tidak harus berarti satu akun bersama: hak akses tiap pengguna akan ditentukan sesuai kebutuhan.

## 9. Kriteria penerimaan homepage dan desain distributor

Setiap homepage siap untuk tahap uji Lovable apabila:

- Tampil baik pada desktop dan mobile tanpa overflow horizontal.
- Identitas visual dan konten sesuai brand.
- Teks mudah dibaca dan navigasi dapat digunakan dengan keyboard.
- Gambar memiliki path yang benar dan teks alternatif yang sesuai.
- Tidak ada klaim produk yang dibuat tanpa sumber.
- File HTML, CSS, dan aset yang diperlukan tersedia untuk dipindahkan.
- Bagian yang belum dibangun tidak ditampilkan seolah-olah sudah berfungsi.

### Kriteria penerimaan desain distributor

- Seluruh modul pada tabel cakupan desain memiliki layar dan alur yang dapat ditinjau.
- Alur utama dapat diikuti dari login hingga order dan invoice dalam prototipe.
- Kondisi kosong, loading, error, dan sukses yang relevan tercakup.
- Desain menjelaskan brand dan konteks pengguna tanpa mengasumsikan hak akses atau harga yang belum disetujui.
- Desain responsif dan kontrol interaktif memiliki label serta focus yang jelas.

## 10. Roadmap

1. **PRD dan referensi:** finalisasi cakupan serta identitas ketiga brand, termasuk alur distributor.
2. **Desain:** rancang homepage dan alur e-commerce distributor untuk ketiga brand; buat tiga homepage HTML dan CSS sesuai arah masing-masing.
3. **Lovable:** masukkan file dan aset masing-masing brand ke proyek yang sesuai, lalu periksa hasilnya di Lovable.
4. **Uji satu CMS:** hubungkan ketiga homepage ke sumber konten bersama dan uji perubahan konten per brand.
5. **Evaluasi:** catat keterbatasan Free plan, biaya potensial, serta kebutuhan untuk tahap distributor dan ERP.

## 11. Implementasi tahap lanjutan

Tahap lanjutan yang diusulkan klien mencakup:

- Login dan logout distributor dengan OTP SMS.
- Pengelolaan data client oleh distributor.
- Daftar, filter, detail, varian, dan dokumen PDF produk.
- Keranjang, pembuatan order, daftar, filter, dan status order.
- Daftar, filter, status, dan pengiriman invoice kepada client.
- Satu dashboard admin untuk mengelola operasional ketiga brand.
- Integrasi order ke ERP yang sesuai, termasuk pembatasan akses dan harga distributor.

Detail, prioritas, keamanan, integrasi, dan estimasi tahap ini perlu dikonfirmasi terpisah. Pemilihan backend belum final dan harus didasarkan pada hasil uji serta kebutuhan ERP.

## 12. Pertanyaan terbuka

1. Brand mana yang menjadi Project 1?
2. Apakah klien memiliki desain atau panduan brand baru, atau website saat ini menjadi referensi utama?
3. Apakah domain yang ada akan dipertahankan?
4. Siapa yang menyediakan dan menyetujui teks, foto, logo, serta dokumen produk?
5. Bahasa apa saja yang dibutuhkan untuk setiap brand?
6. Siapa yang dapat mengelola konten setiap brand di CMS?
7. Apakah fitur transaksi dan integrasi ERP direncanakan setelah peluncuran ketiga homepage atau bersamaan dengan Project 1?

8. Apakah distributor dapat menangani lebih dari satu brand, dan apakah harga berbeda per distributor atau client?
9. Field client, varian, kuantitas, dan informasi apa yang wajib saat membuat order?
10. Apa saja status order dan invoice, siapa yang memperbaruinya, dan apakah invoice berasal dari ERP?
11. Melalui kanal apa invoice dikirim, dan siapa yang mengelola dokumen PDF produk?
12. Apakah pembayaran online diperlukan, atau proses pembayaran berlangsung di luar sistem?
