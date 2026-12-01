# Rencana desain frontend

Dokumen ini adalah draf kerja untuk pembaruan tampilan. Nama produk sudah dipilih: Skenara. Arah visual yang lebih luas masih menunggu keputusan pemilik proyek.

## Kondisi sekarang

Frontend Vue memiliki enam halaman: beranda, persiapan proyek, konfigurasi simulasi, proses simulasi, report, dan interaksi dengan agent. Identitas Skenara sudah dipasang di halaman utama, header, dan metadata browser. Kode sumber berasal dari MiroFish-Offline dan memakai lisensi AGPL-3.0; atribusi asal tetap disimpan.

## Tujuan

Pengguna harus dapat mengikuti satu proyek dari unggah dokumen sampai membaca report dan bertanya kepada agent tanpa kehilangan konteks. Setiap tahap perlu menunjukkan status, hasil yang sudah tersedia, tindakan berikutnya, dan kesalahan yang bisa ditindaklanjuti.

Nama dan tautan utama sekarang mengarah ke Skenara. Pembaruan tata letak dan sistem visual menyusul setelah arah desain dipilih. Perubahan identitas tidak menghapus informasi lisensi dan asal kode.

## Arah kerja

1. Rapikan navigasi dan status antar tahap. Tampilkan nama proyek dan posisi pengguna pada alur yang sama di setiap halaman.
2. Perjelas layar simulasi dan report. Bedakan proses yang masih berjalan, berhasil, gagal, dan menghasilkan sebagian data.
3. Perbaiki pengalaman interview. Tampilkan agent dan platform yang dipilih, status pengiriman, serta jawaban yang benar-benar tersedia.
4. Satukan aturan tipografi, warna, jarak, tombol, dan kartu. Periksa tampilan desktop dan layar kecil sebelum mengganti seluruh halaman.
5. Pertahankan tautan produk ke repo ini dan kredit proyek asal di dokumentasi.

## Keputusan yang perlu dikonfirmasi

- Apakah nama MiroFish perlu disebut di halaman produk, selain pada dokumentasi kredit.
- Pengguna utama: pemakaian pribadi, tim internal, atau publik.
- Gaya visual yang diinginkan dan contoh produk yang disukai.
- Apakah pengalaman utama tetap berupa lima langkah berurutan atau perlu akses langsung ke proyek lama.
- Bahasa antarmuka: Indonesia, Inggris, atau pilihan keduanya.
- Platform yang paling sering dipakai: desktop saja atau juga ponsel.

## Batas tahap desain

Dokumen ini memandu perubahan frontend berikutnya. Alur backend, model simulasi, dan format data tidak berubah hanya karena tampilan diganti. Keputusan di atas perlu dijawab sebelum memilih warna dan susunan akhir halaman.
