# MVP riset checkout — tiga brand Enertech

## Tujuan

Menguji kemampuan Lovable untuk memperlihatkan alur produk sampai checkout dan pengelolaan dari satu admin. Prototipe memakai data fiktif berlabel DEMO, tidak menerima uang sungguhan, dan tidak mengirim order ke ERP.

## Cakupan MVP

- Satu website contoh brand Bentone sebagai jalur checkout utama; struktur data mengenali Bentone, Giersch, dan Nu-Way.
- Admin bersama untuk melihat dan mengubah produk demo per brand, dengan akses admin yang diverifikasi di backend.
- Katalog, detail produk dan varian, cart, perubahan kuantitas dan penghapusan item.
- Satu cart hanya untuk satu brand; pergantian brand meminta konfirmasi sebelum cart diganti.
- Form checkout dengan data pembeli fiktif, ringkasan, validasi, dan order demo dengan status terpisah dari status pembayaran.
- Harga dan kuantitas diverifikasi di server sebelum order tersimpan. Order item menyimpan snapshot nama, varian, jumlah, harga dan mata uang; operasi berulang tidak membuat order ganda.
- Stripe hanya di test mode jika fitur dan konfigurasi akun tersedia. Status pembayaran hanya berubah berdasarkan konfirmasi server-side yang diverifikasi; success URL bukan bukti pembayaran.
- Halaman hasil berhasil, gagal, dan batal serta daftar order demo di admin.

## Batasan dan keputusan

- Tidak ada data pelanggan nyata, OTP, invoice resmi, ongkir/pajak final, pembayaran live, email, atau koneksi ERP.
- Harga demo bukan harga resmi; satu mata uang demo dipakai secara konsisten.
- Jika koneksi Stripe test belum tersedia, tampilkan status belum terhubung dan pertahankan kemampuan checkout sampai tahap tersebut; jangan menyebut simulasi sebagai transaksi Stripe.
- Lovable draft bisa memakai database bersama. Audit backend terlebih dahulu dan gunakan lingkungan data terisolasi; jangan mengubah data company profile atau data live.
- Desain company profile dan konfigurasi domain dipertahankan. Jangan publish atau menggabungkan draft ke live.

## Prompt implementasi

```text
Bangun draft MVP riset checkout berdasarkan proyek tiga brand yang ada. Tujuannya mendemonstrasikan apa yang bisa dibangun di Lovable untuk proposal, bukan menerima transaksi nyata.

Pertama audit struktur proyek, admin, brand, database, keamanan dan Stripe. Gunakan backend/data uji yang terisolasi. Jika draft berbagi database live dan isolasi tidak tersedia, jangan menjalankan migrasi atau membuat data: jelaskan batasannya dan lanjutkan dengan prototipe UI yang secara jelas diberi label SIMULASI.

Bangun satu alur produk Bentone end-to-end dengan data dan harga fiktif berlabel DEMO, sambil menjaga struktur agar mendukung tiga brand. Buat daftar dan detail produk/varian, cart satu brand dengan kontrol jumlah dan hapus, form checkout, ringkasan, serta hasil sukses/gagal/batal. Tambahkan satu admin terlindungi untuk mengelola produk demo dan melihat order demo per brand, dengan autentikasi dan otorisasi server-side. Jangan buat akun admin hard-coded atau membuka hak tulis publik.

Untuk order yang tersimpan di backend uji: validasi brand, produk, varian, kuantitas, harga, dan mata uang di server; simpan snapshot item dan status order/pembayaran terpisah; lindungi operasi berulang dari duplikasi. Terapkan kebijakan akses/RLS dan uji akses tak berwenang serta lintas brand.

Jika Lovable Payments dan Stripe TEST MODE tersedia, buat checkout uji satu transaksi dan gunakan konfirmasi pembayaran server-side yang terverifikasi dan idempotent. Jangan mengandalkan success URL. Jika tidak tersedia atau perlu akun, koneksi, upgrade, atau persetujuan, berhenti pada titik tersebut, jelaskan apa yang dibutuhkan, dan jangan gunakan pembayaran live. Jangan membuat webhook duplikat jika menggunakan integrasi bawaan.

Pertahankan halaman, isi, desain, dan database yang ada; jangan publish, terima pembayaran sungguhan, kirim email, atau sambungkan ERP. Jangan masukkan secret atau data kartu ke kode. Uji desktop dan mobile, alur cart, hasil checkout, admin, dan akses tanpa izin. Laporkan file yang diubah, apa yang diuji, biaya kredit jika tersedia, serta bagian simulasi dan keterbatasannya secara jelas.
```

## Kriteria evaluasi

1. Admin dapat mengelola produk demo, dan hanya produk brand yang benar tampil di katalog.
2. Cart dan checkout dapat dilalui dan penjumlahan sesuai item uji.
3. Order demo terlihat di admin tanpa membocorkan order ke pengguna yang tidak berwenang.
4. Jika Stripe test tersedia, transaksi uji dan status yang terverifikasi sesuai; jika tidak, hambatan dinyatakan jelas.
5. Tampilan dan aksesibilitas dasar diperiksa pada desktop dan mobile; tidak ada perubahan pada website live tanpa persetujuan.
