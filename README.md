NFSMW BIN Extractor

Browser-based Xbox Classic ISO Explorer & NFSMW BIN Analyzer

NFSMW BIN Extractor adalah alat berbasis HTML dan JavaScript untuk menjelajahi isi image game Xbox Classic, membaca struktur filesystem XDVDFS/XISO, mengekstrak file, serta memeriksa indeks arsip BIN milik Need for Speed: Most Wanted.

Aplikasi berjalan langsung di browser tanpa instalasi aplikasi tambahan dan tanpa mengunggah file ISO ke server.

«Status: Experimental

Parser dan fitur analisis masih dalam tahap pengembangan. Kompatibilitas perlu diuji menggunakan berbagai image Xbox Classic.»

---

✨ Fitur

1. ISO Explorer

- Membuka file ".iso" dan ".bin".
- Mendeteksi struktur filesystem XDVDFS/XISO.
- Membaca struktur folder dan file.
- Menampilkan nama, lokasi, dan ukuran file.
- Menampilkan statistik hasil pemindaian.
- Validasi batas pembacaan untuk menghindari akses di luar image.
- Mendukung struktur direktori bertingkat.

2. File Browser

- Navigasi folder secara interaktif.
- Pencarian berdasarkan nama dan path.
- Memilih file satu per satu.
- Memilih seluruh isi folder.
- Select All dan Deselect All.
- Menampilkan ukuran file.
- Tampilan responsif untuk perangkat Android dan desktop.

3. File Extraction

- Mengekstrak satu file secara langsung.
- Mengekstrak beberapa file sekaligus dalam format ZIP.
- Mempertahankan struktur direktori.
- Proses ZIP menggunakan pembacaan bertahap agar tidak perlu memuat seluruh arsip ke RAM sekaligus.
- Batas ZIP menggunakan format ZIP klasik 32-bit, hingga 4 GB.

4. ZDIR Analyzer

Fitur khusus untuk memeriksa indeks arsip game NFSMW.

Kemampuan:

- Membaca "ZDIR.BIN".
- Membaca entri indeks berukuran 24 byte.
- Menampilkan hash nama file.
- Menampilkan nomor file "ZZDATA".
- Menampilkan informasi posisi dan ukuran entri.
- Mencoba mengenali nama file berdasarkan hash.
- Memuat daftar nama tambahan melalui file ".txt", ".lst", atau ".csv".
- Mengekspor hasil indeks ke CSV.

Format entri ZDIR terdiri dari enam nilai 32-bit little-endian:

Kolom| Informasi
1| Hash nama file
2| Nomor ZZDATA
3| Posisi relatif dalam sektor
4| Informasi sektor kumulatif
5| Ukuran data dalam byte
6| Checksum atau nilai verifikasi

Satu sektor berukuran 2048 byte.

Catatan: Interpretasi kolom dan pemetaan data arsip masih bersifat eksperimental. Tidak semua entri dapat langsung dikenali namanya atau dipastikan valid hanya berdasarkan indeks.

5. Hash Name Recognition

- Menggunakan algoritma hash DJB2.
- Seed awal "0xFFFFFFFF".
- Nama path menggunakan huruf kapital dan pemisah backslash.
- Mendukung pemuatan database nama tambahan.
- Entri yang belum dikenali tetap ditampilkan dengan identitas hash-nya.

Contoh path:

"GLOBAL\GLOBALMEMORYFILE.BIN"

6. Diagnostic & Debug Tools

Tersedia alat pemeriksaan untuk membantu investigasi ISO:

- Activity log.
- Copy log.
- Export "Logs.txt".
- Export debug.
- Analisis BIN/ZDIR.
- Export CSV.
- Pengiriman laporan melalui Telegram.

Gunakan log dan debug export ketika menemukan ISO yang gagal dipindai atau menghasilkan data yang tidak sesuai.

---

📱 Cara Menggunakan

Android

1. Buka website melalui browser modern.
2. Tekan Pilih ISO.
3. Pilih file ISO Xbox Classic dari penyimpanan perangkat.
4. Tunggu pemindaian filesystem selesai.
5. Jelajahi folder yang muncul.
6. Gunakan kolom pencarian untuk menemukan file.
7. Pilih file atau folder yang ingin diekstrak.
8. Tekan Ekstrak pilihan.

Untuk mengekstrak banyak file, pastikan ruang penyimpanan perangkat mencukupi.

PC / Laptop

1. Buka website menggunakan browser modern.
2. Pilih ISO melalui tombol pemilihan file.
3. Tunggu proses scanning selesai.
4. Jelajahi isi image.
5. Pilih file yang diperlukan.
6. Jalankan proses ekstraksi.

---

🎮 Fokus Pengembangan: Need for Speed: Most Wanted

Proyek ini difokuskan pada struktur data game:

Need for Speed: Most Wanted — Xbox Classic

Beberapa file penting dalam image game:

- "default.xbe"
- "ZDIR.BIN"
- "ZZDATA0.BIN"
- "ZZDATA1.BIN"
- "ZZDATA2.BIN"
- "ZZDATA...BIN"
- "GLOBALMEMORYFILE.BIN"

File "ZDIR.BIN" berfungsi sebagai indeks untuk menemukan entri arsip yang disimpan dalam kumpulan file "ZZDATA".

Salah satu target analisis adalah:

"GLOBAL\GLOBALMEMORYFILE.BIN"

Data tersebut relevan untuk penelitian struktur memori game dan kebutuhan modding NFSMW.

Penting: Menampilkan entri ZDIR tidak otomatis berarti seluruh isi arsip berhasil didekompresi atau diekstrak. Dukungan decoding dan validasi payload harus dikembangkan serta diuji secara terpisah.

---

🧩 Teknologi

Proyek menggunakan teknologi web standar:

- HTML5
- CSS3
- JavaScript
- File API
- Blob API
- DataView
- Uint8Array
- Browser download API

Tidak memerlukan:

- Backend server.
- Database online.
- Instalasi Node.js untuk penggunaan normal.
- Upload ISO ke cloud.

---

🔒 Privasi

File ISO dibaca langsung dari perangkat melalui browser.

Aplikasi tidak membutuhkan proses upload ISO ke server untuk melakukan pemindaian dan ekstraksi.

Perhatikan bahwa tombol pengiriman Telegram merupakan fitur terpisah. Gunakan hanya jika memang ingin mengirim laporan diagnostik.

---

⚠️ Kompatibilitas dan Batasan

Target utama adalah image Xbox Classic dengan filesystem XDVDFS/XISO yang tidak terenkripsi.

Hal-hal yang perlu diperhatikan:

- ISO Xbox 360 terenkripsi tidak otomatis didukung.
- Image dengan layout berbeda dapat gagal dideteksi.
- Tidak semua image hasil rebuild memiliki struktur yang sama.
- Nama file arsip yang hanya diketahui melalui hash mungkin belum dapat dikenali.
- Interpretasi posisi dan ukuran ZDIR masih perlu validasi lintas image.
- Ekstraksi payload arsip game tidak boleh dianggap berhasil hanya karena entri indeks berhasil dibaca.
- ZIP klasik memiliki batas ukuran 4 GB.
- Browser Android dapat memiliki batas memori dan penyimpanan tersendiri.

---

🛠️ Troubleshooting

ISO tidak terdeteksi

- Pastikan file merupakan image Xbox Classic.
- Pastikan image tidak terenkripsi.
- Coba image lain yang diketahui menggunakan XDVDFS.
- Simpan activity log dan debug export.

File atau folder tidak muncul

- Periksa apakah proses scanning selesai.
- Periksa pesan peringatan di activity log.
- Pastikan image tidak terpotong atau rusak.

Ekstraksi gagal

- Pastikan ruang penyimpanan mencukupi.
- Coba ekstrak file dalam kelompok lebih kecil.
- Periksa apakah browser membatasi proses download.

Nama file ZDIR tidak dikenali

- Muat daftar nama tambahan.
- Gunakan format satu path per baris.
- Gunakan huruf kapital dan pemisah backslash.
- Simpan hash untuk analisis lanjutan.

Hasil ZDIR tidak valid

- Simpan hasil Export CSV.
- Gunakan Export debug.
- Bandingkan nomor ZZDATA, posisi, ukuran, dan batas file.
- Jangan menganggap hasil pemetaan sebagai data valid sebelum diverifikasi.

---

🚀 Roadmap

Rencana pengembangan berikutnya:

- [ ] Meningkatkan akurasi deteksi XDVDFS.
- [ ] Memvalidasi parser ZDIR menggunakan berbagai ISO.
- [ ] Memastikan pemetaan posisi dan ukuran arsip.
- [ ] Meningkatkan pengenalan nama file berdasarkan hash.
- [ ] Mengembangkan ekstraksi payload ZZDATA.
- [ ] Mengidentifikasi format kompresi setiap jenis aset.
- [ ] Mendukung ekstraksi aset game secara individual.
- [ ] Meningkatkan kompatibilitas browser Android.
- [ ] Menambahkan validasi hasil ekstraksi.
- [ ] Meningkatkan performa untuk ISO berukuran besar.

---

📦 Repository

GitHub:
https://github.com/XuenVibe/XBOXISOEXTRACTOR

Branch utama: "main"

File aplikasi: "index.html"

---

👨‍💻 Credits

Project: NFSMW BIN Extractor
Developer / Repository: XuenVibe
Target: Need for Speed: Most Wanted — Xbox Classic

Dibuat untuk eksplorasi filesystem Xbox Classic, penelitian format arsip game, dan pengembangan tools modding NFSMW.

---

⚖️ Disclaimer

Proyek ini merupakan perangkat lunak eksperimental untuk keperluan edukasi, penelitian format file, interoperabilitas, dan modding.

Need for Speed: Most Wanted dan seluruh aset terkait merupakan hak milik pemegang hak cipta masing-masing. Proyek ini tidak berafiliasi dengan EA atau Microsoft.

Gunakan hanya image game dan file yang penggunaannya memang kamu miliki atau diizinkan.
