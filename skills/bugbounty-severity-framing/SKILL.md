---
name: bugbounty-severity-framing
description: Menulis laporan bug bounty supaya severity diakui tim, dampak nyata dan terukur, tanpa lebay dan tanpa menyembunyikan prasyarat. Pakai saat menyusun laporan sebelum dikirim.
---

# Bug Bounty Severity Framing

Skill fondasi untuk menulis laporan yang dinilai adil oleh tim triage. Temuan yang sama bisa dibayar High atau ditolak sebagai Low, tergantung kejelasan dampak, bukti, dan kejujuran prasyarat. Skill ini bukan cara melebih-lebihkan. Lebay membuat tim tidak percaya. Yang bekerja adalah dampak nyata, terukur, dan mudah diulang.

## Prinsip dasar

1. Dampak dulu, nama bug kemudian. Judul dan paragraf pertama menyebut apa yang bisa dilakukan penyerang, bukan cuma nama kelas bug.
2. Angka mengalahkan kata sifat. Sebut jumlah akun, jenis data, nilai uang, atau skala akses, bukan kata parah atau kritis tanpa ukuran.
3. Prasyarat ditulis jujur. Butuh login, butuh peran tertentu, butuh korban klik, semua ditulis. Tim yang menemukan prasyarat tersembunyi akan menurunkan severity lebih jauh.
4. Bukti minimal yang lengkap. Langkah reproduksi bisa diulang tim tanpa menebak, dengan akun uji dan data sintetis.
5. Minta tier, terima penurunan. Sebut tier yang diminta berdasarkan tabel program, dan nyatakan menerima tier lebih rendah kalau tim menilai lain. Itu memudahkan triage, bukan melemahkan posisi.

## Struktur laporan

1. Judul. Format dampak plus lokasi. Contoh pola: akun pengguna biasa dapat membaca dokumen privat pengguna lain melalui endpoint ekspor. Hindari judul generik seperti IDOR ditemukan.
2. Ringkasan dampak. Dua sampai tiga kalimat: siapa penyerang, apa yang didapat, siapa yang dirugikan, seberapa luas.
3. Prasyarat. Akun jenis apa, peran apa, interaksi korban perlu atau tidak, konfigurasi khusus perlu atau tidak.
4. Langkah reproduksi. Bernomor, dari keadaan awal sampai hasil akhir, menyebut akun penyerang dan akun korban sintetis.
5. Bukti. Permintaan dan respons kunci disensor, screenshot atau video kalau diminta program, dan hasil akhir yang terlihat.
6. Dampak terukur. Data apa, berapa banyak, bisa diulang ke akun lain atau tidak, bisa digabung rantai atau tidak.
7. Akar masalah. Dugaan penyebab teknis satu paragraf, misalnya cek kepemilikan hilang di endpoint tertentu. Tandai sebagai dugaan kalau belum pasti.
8. Saran perbaikan. Singkat dan konkret, misalnya tambahkan cek kepemilikan di sisi server untuk setiap akses identifier.
9. Severity yang diminta. Tier menurut tabel program, alasan satu kalimat, dan pernyataan menerima penilaian tim.
10. Catatan pengujian. Akun sendiri, data sintetis, berhenti setelah bukti, artefak uji dibersihkan.

## Bahasa yang menaikkan kepercayaan

- Tulis teramati untuk yang benar-benar dilihat, dan dugaan untuk yang disimpulkan. Jangan campur.
- Sebut versi, tanggal uji, dan lingkungan, misalnya web produksi dengan akun gratis, atau fork lokal.
- Akui batas temuan. Misalnya hanya membaca, tidak bisa mengubah. Kejujuran batas membuat klaim sisanya dipercaya.
- Bandingkan dengan perilaku yang benar. Endpoint sejenis menolak akses silang, endpoint ini tidak. Kontras itu bukti bug, bukan fitur.
- Kalau ada laporan publik mirip, sebut bedanya secara spesifik. Mendahului tuduhan duplikat lebih baik dari membantah setelahnya.

## Bahasa yang menurunkan severity

1. Kata bisa tanpa bukti. Penyerang bisa mengambil alih akun, padahal yang terbukti cuma bocor identifier.
2. Skala tanpa angka. Semua data pengguna bocor, padahal yang diuji satu akun sintetis dan belum terbukti bisa diulang massal.
3. Prasyarat hilang. Tidak menyebut butuh peran admin atau korban harus klik tautan.
4. Judul lebay, isi tipis. Critical di judul, bukti screenshot alert di isi.
5. Ancaman atau tenggat. Menekan tim soal disclosure sebelum triage membuat laporan dinilai buruk.

## Menjawab penurunan severity

1. Minta alasan teknisnya dengan sopan, satu pertanyaan jelas.
2. Kalau alasan benar, terima dan catat untuk metrik. Penurunan yang adil bukan kegagalan.
3. Kalau ada bukti tambahan yang mengubah dampak, kirim satu balasan berisi bukti itu saja, bukan debat panjang.
4. Kalau rantai baru terbukti setelah laporan, laporkan sebagai pembaruan rantai dengan bukti ujung ke ujung, bukan klaim baru tanpa bukti.
5. Keputusan payout dan disclosure menunggu Rafi. Balasan teknis dan receipt boleh langsung sesuai aturan yang berlaku.

## Checklist sebelum kirim

- Judul menyebut dampak dan lokasi.
- Prasyarat lengkap dan jujur.
- Langkah reproduksi bisa diulang tanpa menebak.
- Bukti menunjukkan akun penyerang mengakses data akun korban sintetis.
- Dampak terukur dengan angka atau jenis data yang jelas.
- Tier yang diminta sesuai tabel program, dengan alasan.
- Tidak ada token penuh, data orang lain, atau rahasia di laporan.
- Tidak ada em dash, signature persis sesuai aturan, kanal dan alamat penerima terverifikasi.

## Batas publik vs rahasia dapur

Skill ini fondasi publik: struktur laporan, bahasa dampak, dan checklist boleh dibagikan. Yang tidak dibagikan adalah isi laporan aktif sebelum triage selesai, bukti dan token uji, negosiasi severity yang sedang berjalan, dan teknik spesifik per bug class. Kalau ragu apakah sesuatu fondasi atau rahasia dapur, anggap rahasia dapur dan tanya Rafi dulu.
