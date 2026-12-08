# SOLID UPNVJ

**Social Online Link for Inter-Department** — prototipe web app buat mahasiswa UPN "Veteran" Jakarta kenalan lintas fakultas, ngobrol, bikin grup, sampai atur jadwal ketemuan bareng.

File ini berjalan dalam mode demo (*client-side only* tanpa database/backend), jadi semua data tersimpan sementara di memori browser dan bakal ke-reset kalau halaman di-refresh.

## Fitur Utama

* **Autentikasi & Akun Demo:** Bisa langsung coba masuk pakai akun demo bawaan atau daftar akun baru secara lokal.
* **Chat & Grup:** Kirim pesan *direct message* (DM) ke teman, bikin grup baru, atau gabung grup yang sudah ada pakai kode undangan 6-8 karakter.
* **Janjian Ketemu (Schedule):** Bikin kartu rencana ketemuan di dalam chat (lengkap dengan pilihan tempat sekitar kampus kayak Pondok Labu, Limo, Blok M, Citos, atau One Bell Park), terhubung ke Google Maps, dan ada fitur RSVP (*Ikut* / *Ga bisa*).
* **Pencarian Teman & Sistem Badge:** Cari mahasiswa lain berdasarkan nama/ID, filter per fakultas (FIK, FEB, FH, FT, FK, FIKES, FISIP), angkatan, minat, UKM, atau KSM. Ada sistem *badge* bertingkat (*Kenalan Baru*, *Penjelajah*, *Satu UPN*) kalau berteman dengan anak dari berbagai fakultas.
* **Kustomisasi Avatar:** Editor avatar berbasis SVG bawaan (atur warna kulit, gaya rambut, ekspresi, baju/almamater, celana, dan aksesori).
* **Map Kampus 3D Interaktif:** Ruang kumpul 3D berbasis HTML5 Canvas murni (tanpa *library* eksternal). Bisa jalan-jalan, ganti tema ruangan (Kampus, Lobi, Taman, Kantin), kirim *emote* (Lambai, Joget, Lompat), dan kirim pesan yang muncul langsung di atas kepala avatar.

## Cara Menjalankan

Karena semuanya dibundel dalam satu file HTML statis, tidak perlu proses *build* atau instalasi *dependencies* apa pun:

1. Clone atau download repository ini.
2. Buka file `SOLID-UPNVJ-demo-file.html` langsung di browser (Chrome, Edge, Safari, Firefox), atau jalankan lewat ekstensi *Live Server* di VS Code.

### Akun Login Demo
* **ID / Username:** `demo`
* **Password:** `demo1234`

*(Catatan: Untuk memicu emote cepat saat berada di tampilan Map 3D, bisa tekan tombol `1`, `2`, `3`, atau `Spasi` di keyboard).*

## Stack & Teknis Singkat

* **Frontend:** Vanilla JavaScript (ES6+), HTML5, CSS3 (Custom Properties & CSS Grid/Flexbox).
* **Grafis:** Custom 3D isometric/perspective projection di atas `<canvas>` 2D dan generator karakter `<svg>` dinamis.
* **Mock API:** Simulasi *endpoint* dan *polling* data di memori browser (`window.API`) lengkap dengan balasan chat otomatis sederhana.