# Rencana desain frontend

Dokumen ini adalah draf untuk dibahas sebelum tampilan diubah. Nama produk dan arah visual masih menunggu keputusan pemilik proyek.

## Kondisi sekarang

Frontend Vue memiliki enam halaman: beranda, persiapan proyek, konfigurasi simulasi, proses simulasi, report, dan interaksi dengan agent. Beranda masih memakai nama "MiroFish Offline" dan menautkan tombol GitHub ke repo asal. Kode sumber berasal dari MiroFish-Offline dan memakai lisensi AGPL-3.0; atribusi asal tetap disimpan.

## Tujuan

Pengguna harus dapat mengikuti satu proyek dari unggah dokumen sampai membaca report dan bertanya kepada agent tanpa kehilangan konteks. Setiap tahap perlu menunjukkan status, hasil yang sudah tersedia, tindakan berikutnya, dan kesalahan yang bisa ditindaklanjuti.

Identitas visual, nama produk, dan tautan utama akan mengarah ke proyek ini setelah dipilih. Perubahan identitas tidak menghapus informasi lisensi dan asal kode.

## Arah kerja

1. Rapikan navigasi dan status antar tahap. Tampilkan nama proyek dan posisi pengguna pada alur yang sama di setiap halaman.
2. Perjelas layar simulasi dan report. Bedakan proses yang masih berjalan, berhasil, gagal, dan menghasilkan sebagian data.
3. Perbaiki pengalaman interview. Tampilkan agent dan platform yang dipilih, status pengiriman, serta jawaban yang benar-benar tersedia.
4. Satukan aturan tipografi, warna, jarak, tombol, dan kartu. Periksa tampilan desktop dan layar kecil sebelum mengganti seluruh halaman.
5. Ganti tautan produk yang masih menuju repo asal dengan tautan repo ini. Simpan kredit proyek asal di tempat yang jelas.

## Keputusan yang perlu dikonfirmasi

- Nama produk dan apakah istilah "MiroFish" tetap tampil di antarmuka.
- Pengguna utama: pemakaian pribadi, tim internal, atau publik.
- Gaya visual yang diinginkan dan contoh produk yang disukai.
- Apakah pengalaman utama tetap berupa lima langkah berurutan atau perlu akses langsung ke proyek lama.
- Bahasa antarmuka: Indonesia, Inggris, atau pilihan keduanya.
- Platform yang paling sering dipakai: desktop saja atau juga ponsel.

## Batas tahap desain

Dokumen ini memandu perubahan frontend berikutnya. Alur backend, model simulasi, dan format data tidak berubah hanya karena tampilan diganti. Keputusan di atas perlu dijawab sebelum memilih nama, warna, dan susunan akhir halaman.
