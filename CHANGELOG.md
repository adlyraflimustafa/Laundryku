# Changelog

## 2026-12-07 — Penyegaran UI Ocean Glass
- Memperbarui tampilan bersama Laundryku dengan palet navy/ocean-teal, permukaan glassmorphism terukur, navigasi lebih tegas, panel/KPI, form, tabel, filter, serta tampilan login dan setup yang selaras.
- Menambahkan `public/css/laundryku-glass.css` dan memuatnya setelah aset Vite melalui layout head.
- Menambahkan Tailwind CDN sebagai utility layer tambahan dengan preflight dinonaktifkan; styling inti tetap tersedia secara lokal.
- Menjaga route, controller, aturan akses, proses pembayaran/shift, JavaScript operasional, database, dan tampilan cetak nota tanpa perubahan.
- Verifikasi: `npm run build`, `php artisan view:cache`, dan `php artisan test --compact` berhasil (185 tes, 1.701 assertions).
- Catatan: inspeksi visual screenshot dan UAT manual lintas halaman/perangkat belum dilakukan.

## 2026-12-07 — Perapian login dan setup
- Mengganti logo gelap ke varian putih pada layout tamu untuk kontras panel navy.
- Menyusun enam kolom setup menjadi tiga pasangan pada desktop, lalu kembali menjadi satu kolom pada layar kecil.
- Memperbaiki alignment dan ukuran kotak informasi, lebar kolom autentikasi, serta posisi konten sisi kiri.
- Tidak mengubah validasi, endpoint, nama field, atau logika setup.
- Verifikasi: cache Blade berhasil; 5 tes Auth/Setup dan 31 assertions lulus.
- Pemeriksaan screenshot pascaperubahan masih perlu dilakukan di browser.

## 2026-12-07 — Referensi dashboard V64
- Mengubah keseluruhan arah visual app shell ke latar abu terang, kartu putih, navigasi pill horizontal, rail ikon kiri, active pill charcoal, dan aksen rose-violet.
- Menata ulang topbar menjadi tab Overview, Activity, Manage, Operasional, Reports (Pemilik), dan Account dengan route yang sudah tersedia.
- Sidebar desktop melebar saat hover/fokus; drawer mobile tetap menyediakan navigasi lengkap.
- Gradient grafik pendapatan mengikuti aksen rose-violet; data chart tetap berasal dari revenueHistory yang sudah tersedia.
- Backend, route, role, database, dan perhitungan tetap dipertahankan.
- Pemeriksaan teknis dan UAT browser perlu diselesaikan sebelum menganggap hasil visual final.

## 2026-12-07 — Tema dashboard putih-biru
- Menambahkan `public/css/laundryku-blue.css` sebagai lapisan tema yang mengadaptasi komposisi dashboard referensi ke palet putih, biru, dan biru muda.
- Menyelaraskan rail ikon, tab pill, kartu, tombol, form, tabel, drawer mobile, login/setup, serta warna grafik pendapatan.
- Memperbarui warna theme browser dan utility Tailwind pada komponen head.
- Tidak mengubah route, backend, aturan transaksi, hak akses, database, maupun layout cetak nota.
- Verifikasi: Vite build, Blade cache, CSS parse, lint PHP, dan **185 tes / 1.701 assertions** berhasil.
- UAT visual manual desktop/mobile masih perlu dilakukan dengan akun aplikasi.

## 2026-12-07 — Perbaikan sidebar
- Merapikan rail ikon dengan alignment tengah, ukuran target konsisten, jarak seragam, dan menyembunyikan chevron submenu pada mode compact.
- Memperbaiki ekspansi sidebar desktop agar grid layout ikut melebar dan konten bergeser, tidak tertutup sidebar.
- Menjaga drawer mobile tetap digunakan pada breakpoint tablet/ponsel.
- Verifikasi: JS syntax, PostCSS parse, Vite build, Blade cache, dan git diff check berhasil.

## 2026-12-07 — Tailwind CDN tanpa stylesheet eksternal
- Memindahkan seluruh style existing (tokens, layout, komponen, halaman, auth, print, dan tema putih-biru) ke satu komponen Blade inline bertipe `text/tailwindcss`.
- Mengganti head agar hanya memuat Tailwind CDN, inline component style, dan JavaScript via Vite.
- Vite dan package.json dibersihkan dari pipeline Tailwind CSS lokal; Vite hanya membangun app.js.
- Mengubah welcome page ke Tailwind utility classes.
- Menghapus folder CSS aktif setelah menyimpan backup di `storage/app/ui-backups/2026-12-07/tailwind-cdn-original`.
- Tes keamanan QRIS terkait `data:image` tetap lulus setelah panah select memakai default browser.
- Verifikasi akhir: Vite build, Blade cache, login HTTP 200, tidak ada link CSS eksternal pada view, dan **185 tests / 1.701 assertions passed**.

## 2026-12-07 — Deep glassmorphism global
- Menambahkan visual system glassmorphism kuat secara inline untuk shell, sidebar, topbar, dashboard, cards, tables, forms, actions, badges, dropdown, modal, mobile drawer, serta halaman login/setup.
- Mempertahankan Tailwind CDN sebagai utility engine dan tidak menambah file CSS eksternal.
- Menjaga gaya cetak tetap putih/solid untuk nota dan laporan.
- Build Vite, Blade cache, PHP lint, dan pemeriksaan HTTP login lulus.

## 2026-12-07 — Fix dropdown profil
- Memperbaiki konflik specificity: glass panel generik mengubah posisi popover menjadi relative. Override akhir kini memaksa profile popover mengambang (absolute, mobile fixed), dibatasi lebar/tingginya dan punya scroll sendiri.
- Memisahkan nama dan email menjadi dua baris dan merapikan item menu profil/cabang/logout.
- Verifikasi: Vite, Blade cache, lint, 5 UiShell tests / 55 assertions, dan HTML login HTTP 200.

## 2026-12-07 — Audit layout dan pemulihan konten
- Membatasi glass styling form dan tabel ke area aplikasi, agar elemen nota/dokumen independen tidak terpengaruh dan semua tabel tidak menerima efek hover global.
- Menambah pengaman layout responsif untuk form, payment, stok, shift, profil, rekonsiliasi, detail panjang, tabel lebar, dan dialog konfirmasi.
- Menjaga modal tetap centered di top layer dan tabel tetap horizontal-scroll tanpa mendorong lebar halaman.
- Menyesuaikan selector nested branch picker agar tidak mengekspos nama selector role-specific ke halaman kasir.
- Build, Blade cache, lint, UX tests, dan full suite (**185 tests / 1.701 assertions**) lulus.

## 2026-12-07 — Perapian header seluruh halaman dan Shift
- Menyamakan ukuran dan jarak judul halaman agar tidak ada variasi font dari aturan lama yang bertumpuk.
- Memperbaiki `.operation-intro`/header aksi menjadi flex; tombol tidak lagi jatuh ke bawah pada desktop.
- Merapikan section header agar deskripsi dan tombol action tidak saling menabrak.
- Menata grid form/summary Shift, kartu saldo, tabel riwayat, serta responsivitas modul.
- Verifikasi: build dan Blade cache sukses, lint PHP sukses, **185 tests / 1.701 assertions passed**, git diff check sukses.

## 2026-12-07 — Memulihkan CSS native untuk semua halaman
- Mengganti `<style type="text/tailwindcss">` menjadi `<style>` biasa. CSS komponen sekarang diterapkan browser langsung dan tidak bergantung pada JS Tailwind CDN.
- Tailwind CDN dipertahankan hanya untuk utility classes; tidak menambah stylesheet eksternal lokal.
- Menambahkan tes regresi pada UiShellTest untuk mencegah CSS aplikasi kembali dibungkus sebagai text/tailwindcss.
- Verifikasi PostCSS 1.838 selector, Vite, Blade cache, login HTTP 200, UiShellTest 6/6, full suite **186 passed / 1.708 assertions**, dan diff check sukses.

## 2026-12-07 — Perbaikan layout filter laporan dan pencarian pelanggan
- Memisahkan kelas form (`report-filter-form`, `module-search-form`) dari kelas surface glass card agar form tidak mendapat border/background/shadow kartu tambahan.
- Membuat panel laporan sebagai satu glass card dengan heading top strip, filter date/location/button sejajar, dan tombol ekspor pada row terpisah.
- Menyamakan tinggi kontrol filter ke 44px, membuat grid 4 kolom desktop lalu 2/1 kolom pada breakpoint.
- Menata form pencarian pelanggan agar input dan tombol berada pada satu baseline.
- Tambah tes regresi khusus report dan customer filter; full suite **187 tests / 1.716 assertions** passed, PostCSS valid (1.867 selectors), Vite, Blade cache, lint, git diff check berhasil.

## 2026-12-07 — Upgrade visual halaman operasional
- Menambahkan sistem desain global untuk page header, cards, section header, context chip, forms, controls, buttons, tables, notices, KPI, empty states, pagination, dan responsive layouts.
- Membenahi halaman Rekonsiliasi dengan hero kaca dan lokasi cabang horizontal.
- Mendesain ulang halaman QRIS menjadi preview + custom upload surface dan file selector.
- Melengkapi komponen order line/timeline/summary, stock, profile, setup, pagination, serta beberapa class yang sebelumnya belum mempunyai aturan visual.
- Menambahkan tes regression QRIS dan reconciliation.
- Verifikasi: 2.120 selector CSS parsed; PHP lint, Blade cache, Vite build sukses; full suite **188 tests / 1.726 assertions passed**.

## 2026-12-07 — Sidebar desktop kembali expanded
- Memperbaiki rail desktop yang sebelumnya otomatis menyembunyikan semua label dan hanya melebar saat hover.
- Sidebar desktop kini expanded secara default dengan label menu terlihat permanen; sidebar ciut hanya melalui tombol brand, sedangkan layar <=1024px tetap memakai drawer mobile.
- Reset preferensi collapse lama saat halaman dibuka.
- Tambah tes regresi sidebar. Full suite **189 tests / 1.733 assertions passed**; CSS parse, Blade cache, PHP lint, Vite build, dan diff check berhasil.

## 2026-12-07 — Fix sidebar tetap sempit
- Memperbaiki sumber tema yang menetapkan semua nilai sidebar menjadi 76px. Desktop sekarang 224px; collapsed 76px; active width mengikuti desktop width.
- Grid workspace dan elemen sidebar memakai variabel aktif yang sama, label menu tetap terlihat pada mode normal.
- Tambah assertion regression untuk lebar sidebar dan grid. Full suite **189 tests / 1.738 assertions passed**; Vite, Blade cache, CSS parser, lint, dan diff check sukses.

## 2026-12-07 — Fix tombol lihat password di login
- Mencegah aturan form button full-width menarget tombol mata; aturan lebar penuh kini hanya untuk tombol submit/action di level form.
- Menetapkan tombol password toggle 34x34px dengan absolute positioning di kanan input dan memastikan input punya padding kanan yang cukup.
- Menambahkan regression test untuk kontrol password.
- PHP lint, Blade cache, CSS parse, UiShellTest **10 tests / 98 assertions**, Vite build berhasil.

## 2026-12-07 — Audit layout dan jarak seluruh halaman
- Menyatukan ritme vertikal di area konten utama agar halaman dengan maupun tanpa `.module-stack` memiliki jarak section yang konsisten.
- Menata ulang grid split/detail/profil agar kolom dan kartu sejajar, memperbaiki batas minimum lebar grid, dan memperlebar jarak antar-kartu.
- Membenahi komposer Pesanan menjadi dua kolom desktop (form + ringkasan) dan satu kolom pada layar lebih kecil.
- Menambah regression test untuk 15 route utama. PHP lint, Blade cache, CSS parse, route existence check, dan Vite build lulus. Full suite tertunda karena layanan MySQL/MariaDB untuk `laundryku_testing` tidak aktif pada saat pemeriksaan; tidak ada operasi database dijalankan.

## 2026-12-08 — Fix alignment field dengan helper text
- Menemukan akar masalah pada `align-items:end` di grid form; helper text pada satu field menurunkan label/input field di kolom lain.
- Memindahkan fix ke aturan utama `.module-form-grid` dan `.form-row`, menyelaraskan label, dan membetulkan `.service-row-grid` beserta tombol hapus.
- Menghapus override duplikat di ujung stylesheet agar tidak menumpuk patch. Tidak mengubah fungsi atau validasi.
- Validasi: CSS PostCSS 1.530 top-level rules / 1.600 rules total / 2.242 selector entries; PHP lint; Blade cache; Vite 7.3.7 build sukses; browser fixture desktop/mobile; root/body overflow nol pada lebar 360, 390, 768, 1280px; Laravel suite **192 passed / 1.815 assertions**.

## 2026-12-08 — Rapikan jarak judul kartu di seluruh modul
- Menyeragamkan 6 judul kartu yang sebelumnya ditulis sebagai `<h2>` mentah di halaman Pengeluaran, Kelola Kasir, dan Laporan Operasional menjadi komponen `x-ui.section-header`.
- Menambahkan fallback spacing pada judul h2/h3 yang langsung menjadi anak pertama kartu agar judul tidak menempel ke field atau tabel.
- Audit seluruh 28 file Blade: tidak ada lagi heading kartu mentah yang terdeteksi.
- Uji visual fixture halaman Pengeluaran di desktop/mobile; CSS parse, PHP lint, Blade cache, dan Vite build lulus.
- Laravel suite penuh: **193 passed / 1.831 assertions**.

## 2026-12-08 — Grafik pendapatan menggunakan kurva Bézier
- Mengganti garis patah `polyline` pada grafik Tren Pendapatan Dashboard dengan cubic Bézier `path` yang halus.
- Area gradasi mengikuti lintasan kurva; data harian, titik marker, tanggal, tooltip, dan skala tidak berubah.
- Menyesuaikan viewBox dengan lebar plot agar kurva sejajar dengan marker dan label hari.
- Verifikasi: Blade cache, PHP lint, Vite build, tes khusus grafik, dan Laravel suite **194 passed / 1.839 assertions**.

## 2026-12-08 — Premium polish grafik Tren Pendapatan
- Menaikkan tinggi plot dan merapikan sumbu/grid, meningkatkan keterbacaan gradient area, stroke Bézier, marker/halo, label hari, dan chip nilai tertinggi.
- Memperbaiki tooltip agar menggunakan koordinat DOM marker yang sebenarnya, dengan penempatan di atas/bawah sesuai ruang.
- Memastikan kartu, SVG, marker, dan label mengikuti lebar grid mobile; tujuh hari terlihat utuh pada 390px.
- Validasi final: PHP/JS lint, CSS parse, Blade cache, Vite build, visual QA desktop/mobile, dan Laravel suite **194 passed / 1.844 assertions**.

## 2026-12-08 — Global full-page motion upgrade
- Memperluas scroll reveal dan stagger ke keluarga komponen operasional, laporan, pembayaran, profil, rekonsiliasi, QRIS, timeline, empty state, dan guest/auth.
- Menambahkan transisi lintas halaman progresif, accordion/popover, feedback form, hover/press/focus, dan entrance state khusus; animasi yang selesai dilepas ke state settled agar hover tetap bekerja.
- Menghormati prefers-reduced-motion dan menjaga interaksi form/tabel tetap berfungsi.
- Vite build sukses; CSS/JS/PHP/Blade validation lulus; Laravel suite **196 passed / 1.880 assertions**.
