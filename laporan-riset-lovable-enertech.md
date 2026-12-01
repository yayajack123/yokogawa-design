# Laporan Riset Lovable — Enertech Multi Brand

**Tanggal:** 16 November 2026  
**Status:** Riset dan prototipe; belum merupakan hasil audit production  
**Proyek:** Bentone, Giersch, dan Nu-Way  
**Prototipe:** [Enertech Multi Brand](https://three-flame-brand-gallery.lovable.app/)

## 1. Ringkasan eksekutif

Riset ini menilai apakah tiga website brand Enertech dapat dibangun dan dikelola melalui satu sistem admin menggunakan Lovable. Fokus fase pertama adalah **company profile dan pengelolaan konten tiga brand dari satu admin**; e-commerce, pembayaran, dan integrasi ERP merupakan fase pengembangan berikutnya.

**Kesimpulan awal:** pendekatan satu proyek Lovable dengan satu Lovable Cloud dan satu admin bersama layak dilanjutkan untuk fase pertama. Prototipe telah memperlihatkan tiga halaman brand dan admin konten bersama. Namun, hasil ini belum membuktikan kesiapan production: pengujian hak akses, backup, domain, SEO, dan operasional masih diperlukan.

Eksperimen checkout dan setup Stripe sudah dimulai, tetapi integrasi pembayaran masih mengalami kendala dan belum terbukti berhasil dari awal sampai akhir. Oleh karena itu, pembayaran tidak dijadikan kriteria keberhasilan fase pertama.

## 2. Latar belakang dan tujuan

Enertech Burner Group memiliki tiga brand burner: Bentone, Giersch, dan Nu-Way. Klien menginginkan penawaran untuk ketiga website sekaligus, dengan implementasi bertahap dimulai dari satu brand yang perlu dikonfirmasi.

Tujuan riset:

1. Memvalidasi satu proyek yang menampilkan tiga identitas brand.
2. Memvalidasi satu database dan satu dashboard admin untuk mengelola konten brand.
3. Menilai kemungkinan tiga domain terpisah pada satu proyek.
4. Menjelajahi kemampuan pengembangan e-commerce dan Stripe untuk fase berikutnya.

## 3. Cakupan dan status riset

| Area | Status | Dasar dan batasan |
| --- | --- | --- |
| Tiga halaman brand | Prototipe tersedia | Situs prototipe menampilkan pilihan Bentone, Giersch, dan Nu-Way. Halaman masih menggunakan route brand untuk preview. |
| Database dan admin konten | Prototipe tersedia | Pengguna menyampaikan bahwa konten dapat diedit dari satu database. Riwayat proyek juga melaporkan admin konten dan upload gambar. Belum diaudit ulang secara menyeluruh untuk laporan ini. |
| Tiga domain unik | Layak diuji, belum terbukti | Lovable mendukung beberapa domain pada satu proyek; pemilihan brand berdasarkan hostname dan SEO masih harus diuji pada domain uji. |
| Multi-language | Rencana | Dapat dirancang melalui route bahasa, konten terjemahan, dan admin; belum diuji dalam prototipe ini. |
| Katalog, cart, dan order | Eksperimen MVP | Draft demo memperlihatkan alur simulasi; fitur tersebut belum merupakan sistem order production. |
| Stripe | Integrasi percobaan terkendala | Stripe sandbox telah diakses dan terhubung menurut status Lovable, tetapi checkout menampilkan error dan pembayaran uji belum berhasil diverifikasi end-to-end. |
| Integrasi ERP | Belum diuji | Nama, akses, API, dan aturan masing-masing ERP masih perlu dikonfirmasi. |

## 4. Hasil prototipe fase pertama

### 4.1 Tiga brand dalam satu proyek

Prototipe memiliki halaman pemilih brand dan route preview untuk masing-masing brand. Setiap brand dapat mempertahankan konten dan tampilan berbeda dalam satu aplikasi. Route preview menggunakan slug `/bentone`, `/giersch`, dan `/nu-way`; ini belum membuktikan konfigurasi domain production.

### 4.2 Satu admin dan satu database

Klien dapat diarahkan ke satu dashboard untuk memilih brand dan mengelola kontennya. Berdasarkan informasi pengguna serta laporan di riwayat proyek, prototipe sudah memiliki admin konten dan opsi gambar melalui unggahan file atau tautan. Pengujian menyeluruh pada semua field, perubahan lintas brand, dan pemulihan data belum dilakukan untuk laporan ini.

Satu admin berarti **satu sistem dashboard**, bukan satu akun bersama. Untuk production, setiap staf perlu akun sendiri; akses admin pusat dan admin brand dapat dibedakan sesuai kebutuhan.

### 4.3 Tiga domain tanpa slug brand

Target production yang diinginkan:

```text
Domain Bentone  ─┐
Domain Giersch  ─┼── Satu proyek Lovable ── Satu database ── Satu admin
Domain Nu-Way   ─┘
```

Lovable mendokumentasikan bahwa beberapa domain dapat terhubung ke satu proyek. Jika tidak ada primary domain, domain-domain tersebut dapat menyajikan proyek yang sama. Aplikasi tetap perlu menentukan brand berdasarkan hostname dan menampilkan konten yang tepat; ini harus diuji sebelum dijanjikan untuk production. Menghubungkan custom domain baru memerlukan paket berbayar. [Dokumentasi custom domain Lovable](https://docs.lovable.dev/features/custom-domain).

Pengujian wajib meliputi root domain tanpa slug brand, akses langsung dan refresh halaman, canonical URL, metadata, sitemap, serta perilaku `www` dan non-`www`. Gunakan domain uji sebelum mengubah DNS website yang aktif.

### 4.4 Multi-language

Multi-language dapat menjadi pengembangan lanjutan untuk fase company profile: admin memilih brand dan bahasa, kemudian mengelola terjemahan konten. Struktur bahasa, fallback, SEO, dan review terjemahan teknis harus ditentukan bersama klien. Kemampuan ini belum dibangun atau diverifikasi dalam riset ini.

## 5. Eksperimen e-commerce dan pembayaran

### 5.1 MVP checkout simulasi

Sebuah draft demo terpisah dibuat untuk menunjukkan katalog, varian, cart, checkout, dan admin order. Dalam pengujian yang dilakukan secara langsung, varian produk Bentone dipilih, jumlah diubah menjadi dua, simulasi checkout dijalankan, dan order dengan total yang sama terlihat di admin demo.

**Batasan:** data dan harga bersifat fiktif, admin/order tidak memakai autentikasi nyata, dan data hanya berada di memori tab sehingga hilang saat halaman dimuat ulang. Hasil sukses pada draft bukan pembayaran Stripe dan bukan bukti sistem siap production. Lovable melaporkan pengujian tambahan, tetapi tidak seluruhnya diperiksa secara independen.

### 5.2 Stripe sandbox

Lovable Payments dan Stripe telah dikonfigurasi untuk percobaan. Saat diperiksa melalui profil Chrome Designer/Timedoor:

- Lovable menandai koneksi sandbox ke akun Stripe sebagai **Completed**.
- Dua konfigurasi payment methods di Stripe berstatus **Enabled**, tetapi daftar masing-masing menampilkan nol metode pembayaran pada saat pemeriksaan.
- Preview checkout menampilkan **“Something went wrong”**; penyebab pastinya belum terverifikasi.
- Pada satu pemeriksaan, dashboard menampilkan harga uji IDR 200 per produk, berbeda dari nominal yang disebutkan sebelumnya; sumber dan interpretasi nominal perlu diperiksa.

Hasil tersebut **belum membuktikan transaksi Stripe test berhasil, status pembayaran tersimpan benar, atau order diteruskan ke ERP**. Lanjutan debugging perlu memeriksa aktivitas API Stripe, konfigurasi checkout, mata uang dan nominal, serta detail error tanpa mengubah pengaturan live.

Lovable menyatakan built-in Payments mendukung Stripe untuk produk fisik, dengan inventori dan logistik dikelola terpisah. Fitur tersebut memerlukan paket Pro atau lebih tinggi dan Lovable Cloud. [Dokumentasi Lovable Payments](https://docs.lovable.dev/features/payments).

## 6. Arsitektur yang direkomendasikan

### Fase pertama — company profile

- **Frontend dan hosting:** satu proyek Lovable untuk tiga brand, dengan route dan identitas visual terpisah.
- **Database dan storage:** Lovable Cloud untuk konten yang dapat dikelola.
- **Admin:** satu dashboard dengan akun staf individual dan hak akses yang ditetapkan.
- **Domain:** tiga domain brand diarahkan ke proyek yang sama setelah proof of concept hostname routing berhasil.
- **Konten:** teks, produk/informasi publik, dan aset dikelola per brand; struktur bahasa disiapkan jika masuk scope.

Lovable Cloud menyediakan database, autentikasi, storage, dan fungsi backend. Ini cukup menjadi kandidat untuk diuji pada fase pertama, dengan keamanan dan operasional tetap menjadi tanggung jawab implementasi. [Dokumentasi Lovable Cloud](https://docs.lovable.dev/features/cloud).

### Fase lanjutan — e-commerce B2B

Tambahkan katalog dan varian, pembatasan harga, akun distributor, client, cart, order, invoice, pembayaran, serta integrasi ERP. Satu database dapat menyimpan data beberapa brand, tetapi akses dan pemrosesan harus dibatasi berdasarkan brand/site dan hak pengguna.

Stripe harus dinilai berdasarkan entitas penjual, negara, rekening, mata uang, dan kebutuhan masing-masing brand. Satu dashboard admin tidak otomatis berarti satu akun Stripe sesuai untuk semua entitas. Keputusan akhir membutuhkan discovery dan pengujian.

## 7. Pengujian yang dibutuhkan sebelum production

1. **Konten:** perubahan setiap field pada satu brand tampil dengan benar dan tidak mengubah brand lain; uji upload, penggantian, dan penghapusan aset.
2. **Akses:** admin berwenang dapat mengedit; pengguna tanpa hak dan pengunjung tidak dapat menulis. Verifikasi aturan di backend/database, bukan hanya tampilan.
3. **Domain dan SEO:** uji tiga domain atau subdomain percobaan, HTTPS, route, refresh, canonical, metadata, dan sitemap per brand.
4. **Responsif dan aksesibilitas:** periksa desktop dan mobile, keyboard, focus, gambar, dan navigasi.
5. **Operasional:** tetapkan backup, uji pemulihan, pemantauan, pemilik akun, kontrol perubahan, serta prosedur rollback.
6. **E-commerce, jika masuk scope:** uji pemisahan data/harga, order ganda, konfirmasi pembayaran, kegagalan dan retry ERP, invoice, serta rekonsiliasi sebelum transaksi nyata.

Lovable merekomendasikan validasi bisnis di backend, penyimpanan secret di backend, dan row-level security untuk pembatasan data. [Panduan keamanan Lovable](https://docs.lovable.dev/tips-tricks/security-best-practices).

## 8. Risiko dan ketergantungan

| Risiko atau ketergantungan | Dampak | Langkah tindak lanjut |
| --- | --- | --- |
| Satu proyek/deployment untuk tiga brand | Kesalahan perubahan atau gangguan bersama dapat memengaruhi seluruh brand. | Uji regresi tiga brand, gunakan alur review dan rencana rollback. |
| Routing tiga domain | Brand atau metadata salah dapat tampil pada domain yang berbeda. | Uji hostname dan SEO pada domain percobaan sebelum migrasi DNS. |
| Data dan izin bersama | Konfigurasi akses yang keliru dapat membuka data antar-brand. | Terapkan dan uji role, RLS, dan validasi server-side. |
| Ketersediaan aset dan konten | Desain dan isi belum tentu mencerminkan brand atau produk resmi. | Minta aset, hak penggunaan, dan persetujuan konten dari klien. |
| Biaya dan kredit | Biaya build dan operasional berubah menurut penggunaan. | Estimasi berdasarkan plan, domain, traffic, storage, dan penggunaan aktual; pantau saldo. |
| ERP dan Stripe | Integrasi transaksi, akun penjual, dan pemulihan gagal belum terbukti. | Pisahkan scope e-commerce; lakukan proof of concept berdasarkan ERP dan struktur bisnis nyata. |

## 9. Usulan tahapan proyek dan penawaran

1. **Discovery tiga brand:** konfirmasi Project 1, halaman, bahasa, konten, aset, domain, dan peran admin.
2. **Fondasi bersama dan Project 1:** siapkan model konten, dashboard, hak akses, homepage dan halaman yang disepakati; uji pada lingkungan percobaan.
3. **Project 2 dan Project 3:** tambahkan website brand lain dengan fondasi yang sama; periksa isolasi konten dan kebutuhan masing-masing.
4. **Persiapan production:** uji domain, SEO, aksesibilitas, keamanan, backup, pemulihan, dan serah terima akun.
5. **Fase e-commerce terpisah:** susun spesifikasi distributor, produk, harga, order, invoice, Stripe dan ERP setelah keputusan bisnis dan akses teknis tersedia.

Penawaran sebaiknya memisahkan **biaya fondasi bersama**, implementasi per brand, lisensi/hosting/domain, pemeliharaan, dan fase e-commerce/ERP. Nominal dan jadwal belum dapat ditetapkan dari riset ini.

## 10. Pertanyaan untuk klien

1. Brand mana yang menjadi Project 1, dan halaman apa saja yang wajib tersedia saat peluncuran?
2. Apakah domain yang ada akan dipertahankan dan siapa yang mengelola DNS-nya?
3. Bahasa apa yang diperlukan untuk setiap brand dan siapa yang memvalidasi terjemahan teknis?
4. Siapa yang menyediakan dan menyetujui logo, foto, dokumen produk, dan teks resmi?
5. Peran admin apa saja yang dibutuhkan, dan apakah editor brand boleh melihat brand lain?
6. Siapa pemilik akun Lovable, domain, database, dan proses backup setelah serah terima?
7. Untuk e-commerce: siapa penjual legal dan penerima pembayaran, serta apakah tiap site memiliki ERP dan rekening terpisah?
8. Apakah invoice dibuat ERP atau sistem baru, dan apakah transaksi memakai pembayaran langsung atau termin?

## 11. Referensi

- [Prototipe Enertech Multi Brand](https://three-flame-brand-gallery.lovable.app/)
- [PRD company profile dan e-commerce](prd-enertech-company-profile.md)
- [Spesifikasi MVP checkout](mvp-checkout-lovable.md)
- [Lovable Cloud](https://docs.lovable.dev/features/cloud)
- [Lovable custom domains](https://docs.lovable.dev/features/custom-domain)
- [Lovable Payments](https://docs.lovable.dev/features/payments)
- [Lovable security best practices](https://docs.lovable.dev/tips-tricks/security-best-practices)
- [Lovable credits and usage](https://docs.lovable.dev/introduction/credits-and-usage)
