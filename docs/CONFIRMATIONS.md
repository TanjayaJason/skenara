# Hal yang perlu dikonfirmasi

Hasil penelusuran kode pada 18 November 2026. Temuan teknis dicatat sebagai GitHub Issues; jawaban di bawah membantu menentukan kondisi saat bug muncul. Jangan memasukkan API key, isi `.env`, atau data pribadi ke issue.

## Interview agent di akhir alur

- [ ] Saat bug muncul, simulasi dijalankan pada mode **Reddit**, **Twitter**, atau **dua platform**?
- [ ] Bug terjadi pada interview otomatis saat membuat report, chat dengan satu agent di langkah Interaction, atau survei beberapa agent?
- [ ] Pesan yang tampil persis apa? Jika ada, catat status HTTP dan respons API `/api/simulation/interview/batch` tanpa data sensitif.
- [ ] Apakah `env_status.json` untuk simulasi tersebut masih berstatus `alive` ketika interview dikirim?
- [ ] Apakah proses simulasi masih berjalan saat report dibuat dan saat langkah Interaction dibuka?
- [ ] Apakah respons interview di database `trace` ada tetapi UI menampilkan “No response data” atau “No response”?
- [ ] Apakah jawaban muncul bila pertanyaan yang sama dikirim sekali lagi? Jika ya, catat jeda waktu sebelum respons pertama.

## Perilaku yang diharapkan

- [ ] Untuk simulasi satu platform, apakah chat dan report harus menampilkan jawaban dari platform aktif saja?
- [ ] Jika hanya sebagian agent atau platform menjawab, apakah report boleh lanjut sambil menandai kegagalan per agent?
- [ ] Apakah kutipan utama report perlu diekstrak dari jawaban berbahasa Inggris?

## Bahan reproduksi yang aman

Jika masih tersedia, catat ID simulasi, pilihan platform, waktu kejadian, dan potongan akhir `simulation.log` serta log report. Hapus prompt pribadi dan data sensitif sebelum membagikan log.
