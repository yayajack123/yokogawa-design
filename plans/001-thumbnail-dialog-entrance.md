# 001 — Haluskan kemunculan dialog thumbnail

- **Status**: IMPLEMENTED — verifikasi browser parsial
- **Commit**: 8fd55af (workspace memiliki perubahan yang belum di-commit)
- **Severity**: MEDIUM
- **Category**: Missed opportunities; easing and duration
- **Estimated scope**: 2 files, CSS transisi dan dokumentasi motion

## Problem

Root proyek: `/Users/user/Documents/Code Project/yokogawa`.
Dialog thumbnail merupakan interaksi sesekali pada dashboard admin. Dialog muncul langsung tanpa transisi. Implementasi memakai vanilla JavaScript dan dialog native; tidak membutuhkan library animasi.

`admin/assets/js/admin-demo.js:441`:

```js
imagePreviewDialog.addEventListener('close', () => { image.removeAttribute('src'); trigger.focus(); }, { once: true });
imagePreviewDialog.showModal();
```

`admin/assets/css/meridian/course-management.css:62`:

```css
.media-preview-dialog::backdrop { background: oklch(0 0 0 / 0.6); }
```

Selector `.media-preview-dialog` pada baris 50–61 hanya mengatur layout, warna, dan scrolling; belum memiliki transition.

## Target

Dialog masuk dari opacity 0 dan scale 0.97 menuju opacity 1 dan scale 1 selama 220ms. Transform origin di tengah. Backdrop masuk bersamaan melalui opacity, tanpa zoom, blur, bounce, stagger, atau perpindahan layout.

Tambahkan setelah aturan dialog pada CSS tersebut:

```css
.media-preview-dialog {
  --media-preview-enter-duration: 220ms;
  --media-preview-ease-out: cubic-bezier(0.23, 1, 0.32, 1);
}
@media (prefers-reduced-motion: no-preference) {
  .media-preview-dialog[open] {
    opacity: 1;
    transform: scale(1);
    transform-origin: center;
    transition: opacity var(--media-preview-enter-duration) var(--media-preview-ease-out),
                transform var(--media-preview-enter-duration) var(--media-preview-ease-out);
  }
  .media-preview-dialog[open]::backdrop {
    opacity: 1;
    transition: opacity var(--media-preview-enter-duration) var(--media-preview-ease-out);
  }
  @starting-style {
    .media-preview-dialog[open] { opacity: 0; transform: scale(0.97); }
    .media-preview-dialog[open]::backdrop { opacity: 0; }
  }
}
```

Tidak menganimasikan display maupun overlay: penutupan tetap langsung. Browser tanpa `@starting-style` menampilkan dialog langsung sebagai fallback. Reduced motion menampilkan state akhir langsung sesuai keputusan eksplisit `motion.md`.

## Repo conventions to follow

- Gunakan CSS bersama admin `admin/assets/css/meridian/course-management.css`.
- `motion.md`, bagian Prinsip penggunaan: gunakan transform/opacity, jangan menambah library; reduced motion menampilkan state akhir langsung.
- Pertahankan `showModal()` dan alur close pada `admin/assets/js/admin-demo.js:424–443` sebagai exemplar focus trap dan pengembalian fokus native.
- Token baru dibatasi pada komponen; tidak mengubah easing global situs.

## Steps

1. Baca ulang CSS dialog serta fungsi `openImagePreview` di root proyek di atas. Jika implementasi relevan sudah berubah, laporkan drift sebelum mengedit.
2. Tambahkan CSS target persis di atas. Jangan menambahkan keyframes, timeout, requestAnimationFrame, atau event listener animasi.
3. Tambahkan bagian “Dialog preview thumbnail admin” pada `motion.md`: masuk 220ms, easing cubic-bezier(0.23, 1, 0.32, 1), opacity dan scale 0.97 ke 1, backdrop fade bersamaan; tutup langsung, reduced motion langsung, fallback tanpa @starting-style langsung.

## Boundaries

- Jangan mengubah file JavaScript atau markup, upload, penyimpanan, PDF, icon, maupun layout input.
- Jangan menyentuh perubahan workspace lain yang sudah ada.
- Tidak ada dependency baru, build, atau migrasi framework.
- Lingkup ini hanya animasi pembukaan dialog thumbnail.

## Verification

- **Mechanical**: `git diff --check` harus lolos. Periksa diff hanya menambahkan CSS komponen dan catatan pada motion.md.
- **Preview**: jalankan `python3 -m http.server 8000` dari root bila server belum aktif; buka `http://127.0.0.1:8000/admin/course-form.html?id=VPEG`. Jika thumbnail belum tersedia, pilih gambar lokal dari asset/ lalu gunakan tombol Preview thumbnail tanpa perlu menyimpan.
- **Feel check**: buka dengan pointer dan keyboard; konten masuk sebagai satu panel dari tengah, tanpa bounce atau perubahan ukuran layout. Backdrop muncul serempak. Periksa desktop dan lebar 390px.
- Di DevTools Animations, replay pada 10% speed: pastikan hanya opacity/transform yang bergerak dan tidak ada gerakan tambahan pada gambar atau judul.
- Tutup dengan Escape, tombol ×, dan backdrop saat transisi masih berlangsung; dialog harus langsung tertutup, tidak tersangkut, dan fokus kembali ke tombol pemicu. Buka kembali berulang kali: tidak ada flash state tersembunyi atau dialog kosong.
- Aktifkan prefers-reduced-motion: reduce: dialog serta backdrop muncul langsung, semua kontrol berfungsi.
- **Done when**: CSS target diterapkan, pemeriksaan di atas selesai dan dilaporkan secara jujur, motion.md sesuai perilaku akhir. Pengujian perangkat nyata/performa yang tidak dilakukan harus disebut belum diverifikasi.

## Hasil eksekusi

CSS target dan motion.md diterapkan melalui worktree /tmp/yokogawa-thumbnail-motion. Pemeriksaan diff lolos. Browser mengonfirmasi transition opacity/transform 0.22s dan easing target; buka lewat pointer/Enter, tutup lewat Escape/tombol ×, serta pengembalian fokus berfungsi. Reduced motion diverifikasi melalui media query pada kode; emulasi runtime reduced motion, replay 10%, pengujian mobile ulang, dan perangkat nyata belum dilakukan.
