FuroMed — Protokol Furosemid Bedside (PWA)
===========================================

ISI FOLDER (semua file di satu tingkat, tanpa subfolder)
index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png,
icon-maskable-512.png, apple-touch-icon.png, README.txt

1. UNGGAH KE GITHUB (akun bruceedbert10)
   a. Buat repository baru bernama: furomed  (Public)
   b. Add file -> Upload files -> seret SEMUA file sekaligus -> Commit changes
   c. Settings -> Pages -> Source: Deploy from a branch -> Branch: main, folder / (root) -> Save
   d. Tunggu 1-2 menit. Alamat aplikasi: https://bruceedbert10.github.io/furomed/

2. PASANG
   Android (Chrome): buka alamat di atas -> menu titik tiga -> Instal aplikasi / Tambahkan ke layar utama -> Instal
   Windows (Edge):   ... -> Aplikasi -> Instal situs ini sebagai aplikasi -> centang Buat pintasan desktop
   Windows (Chrome): ikon instal di address bar, atau tombol "Pasang aplikasi" di kepala halaman
   Setelah dipasang sekali online, aplikasi bisa dibuka tanpa internet.

3. MEMPERBARUI
   Unggah ulang file yang berubah ke repo yang sama (timpa). Naikkan versi di sw.js
   (furomed-v1 -> furomed-v2) supaya perangkat mengambil versi baru. Buka aplikasi 1-2 kali saat online.

4. CATATAN
   - Id aplikasi "furomed-bruceedbert10", cache "furomed-*", dan penyimpanan "furomed.v1" unik,
     jadi tidak bentrok dengan NICAR, ACS Bedside, Kas Bulanan, atau aplikasi lain di github.io Anda.
   - Isian terakhir tersimpan di perangkat/peramban itu saja (tidak dikirim ke server mana pun).
     Artifact, file offline, dan aplikasi terpasang masing-masing punya simpanan sendiri.
   - Jangan simpan data identitas pasien di dalam kode repo.
