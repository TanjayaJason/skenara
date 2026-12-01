# Rencana desain frontend

Dokumen ini mencatat arah tampilan Skenara yang dipilih pemilik proyek: Studio Riset, dengan antarmuka berbahasa Inggris.

## Kondisi sekarang

Frontend Vue memiliki enam halaman: beranda, persiapan proyek, konfigurasi simulasi, proses simulasi, report, dan interaksi dengan agent. Identitas Skenara sudah dipasang di halaman utama, header, dan metadata browser. Kode sumber berasal dari MiroFish-Offline dan memakai lisensi AGPL-3.0; atribusi asal tetap disimpan.

## Tujuan

Pengguna harus dapat mengikuti satu proyek dari unggah dokumen sampai membaca report dan bertanya kepada agent tanpa kehilangan konteks. Setiap tahap perlu menunjukkan status, hasil yang sudah tersedia, tindakan berikutnya, dan kesalahan yang bisa ditindaklanjuti.

Nama dan tautan utama sekarang mengarah ke Skenara. Perubahan identitas tidak menghapus informasi lisensi dan asal kode.

## Sistem visual

- Kanvas krem hangat (`#f6f3ed`), panel putih hangat (`#fffdf9`), teks arang (`#24251f`), dan garis pemisah lembut (`#e5ded3`).
- Oranye tua (`#9f3c24`) dipakai untuk tindakan utama dan status aktif. Oranye muda (`#f6e6dc`) dipakai untuk penekanan yang tidak mengganggu isi report.
- Judul berkarakter editorial memakai Georgia. Kontrol dan paragraf memakai font antarmuka yang sudah ada; angka dan ID tetap memakai JetBrains Mono.
- Beranda memberi ruang untuk membaca tujuan produk dan memulai proyek. Halaman kerja mempertahankan pilihan Graph, Split, dan Workbench. Report mengutamakan keterbacaan teks.
- Pada layar sempit, panel kerja ditumpuk. Fokus keyboard tetap terlihat, dan animasi dihentikan saat pengguna memilih reduced motion.

## Arah kerja

1. Rapikan navigasi dan status antar tahap. Tampilkan nama proyek dan posisi pengguna pada alur yang sama di setiap halaman.
2. Perjelas layar simulasi dan report. Bedakan proses yang masih berjalan, berhasil, gagal, dan menghasilkan sebagian data.
3. Perbaiki pengalaman interview. Tampilkan agent dan platform yang dipilih, status pengiriman, serta jawaban yang benar-benar tersedia.
4. Satukan aturan tipografi, warna, jarak, tombol, dan kartu. Periksa tampilan desktop dan layar kecil sebelum mengganti seluruh halaman.
5. Pertahankan tautan produk ke repo ini dan kredit proyek asal di dokumentasi.

## Keputusan yang perlu dikonfirmasi

- Apakah nama MiroFish perlu disebut di halaman produk, selain pada dokumentasi kredit.
- Pengguna utama: pemakaian pribadi, tim internal, atau publik.
- Apakah pengalaman utama tetap berupa lima langkah berurutan atau perlu akses langsung ke proyek lama.
- Platform yang paling sering dipakai: desktop saja atau juga ponsel.

## Batas tahap desain

Dokumen ini memandu perubahan frontend berikutnya. Alur backend, model simulasi, dan format data tidak berubah hanya karena tampilan diganti. Keputusan yang tersisa memandu prioritas penyesuaian alur dan perangkat.
