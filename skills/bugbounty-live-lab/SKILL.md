---
name: bugbounty-live-lab
description: Lab live aman dengan dua akun sendiri dan data sintetis, differential testing, scope tertulis, dan berhenti setelah bukti. Pakai saat pengujian live diizinkan program, bukan untuk target tanpa izin tertulis.
---

# Bug Bounty Live Lab

Skill fondasi untuk pengujian live yang aman dan diakui program. Banyak temuan static ditolak karena dampaknya teori. Bukti live dengan dua akun sendiri mengubah teori jadi fakta. Skill ini mengatur cara menyiapkan lab itu tanpa melanggar scope, tanpa menyentuh data orang lain, dan tanpa mengulang eksploitasi berlebihan.

## Syarat sebelum live

Pengujian live hanya jalan kalau semua ini terpenuhi:

1. Scope tertulis menyebut host, aplikasi, atau API yang akan diuji, dari sumber resmi program.
2. Safe harbour tertulis, atau balasan tertulis tim yang mengizinkan pengujian dengan akun sendiri.
3. Akun uji gratis atau disediakan program. Tidak ada deposit, beli credits, atau akun berbayar tanpa perintah eksplisit Rafi.
4. Kanal lapor resmi jelas, supaya bukti yang didapat punya tempat pulang.
5. Aturan program dibaca penuh, termasuk larangan automated scanning, batas rate, dan larangan menyentuh data pengguna lain.

Kalau satu saja belum ada, jangan live. Kirim probe dulu, atau kerjakan analisis static dan lokal.

## Menyiapkan dua akun

1. Akun A penyerang dan akun B korban sintetis, keduanya milik peneliti, email dan data sintetis, nama jelas penanda uji kalau program mengizinkan.
2. Samakan kondisi awal keduanya, misalnya paket gratis yang sama, peran yang sama, dan data awal yang sebanding, supaya perbedaan hasil bisa dipercaya.
3. Catat identifier kedua akun di catatan pribadi, bukan di laporan publik. Di laporan cukup sebut akun penyerang dan akun korban sintetis.
4. Jangan pakai akun utama pribadi untuk uji yang mengubah data. Akun uji terpisah melindungi akun utama dan membuat bukti bersih.
5. Kalau program membatasi jumlah akun, ikuti batas itu. Dua akun cukup untuk kebanyakan differential testing.

## Differential testing

Differential testing artinya melakukan aksi yang sama dari dua posisi berbeda lalu membandingkan hasil.

1. Baseline: akun B melakukan aksi sah ke datanya sendiri. Catat permintaan, respons, dan hasil.
2. Uji silang: akun A melakukan aksi yang sama ke data akun B, hanya mengganti identifier atau token yang relevan.
3. Bandingkan. Kalau A berhasil membaca, mengubah, atau menghapus data B, itu temuan. Kalau A ditolak dengan benar, itu hasil negatif yang juga dicatat.
4. Uji peran: ulangi dari peran lebih rendah ke fitur peran lebih tinggi, misalnya pengguna biasa ke endpoint admin.
5. Uji tanpa login: ulangi tanpa sesi, untuk cek endpoint yang seharusnya wajib login.
6. Satu variabel sekali jalan. Ganti satu hal, catat hasil, baru ganti berikutnya. Mengganti banyak hal sekaligus membuat penyebab tidak jelas.

Catat setiap uji dalam tabel sederhana: waktu, akun, aksi, target data, hasil, dan catatan. Tabel ini jadi bahan laporan dan bukti bahwa pengujian terkendali.

## Aturan main selama live

1. Manual dan pelan. Tidak ada automated scanning, brute force, atau fuzzing massal kecuali program mengizinkan tertulis.
2. Data sintetis saja. Buat dokumen, pesanan, atau profil uji sendiri. Jangan buka, ubah, atau hapus data yang bukan milik akun uji.
3. Berhenti setelah bukti. Satu keberhasilan silang yang terekam cukup. Jangan mengulang ke banyak data demi memperbesar kesan.
4. Kalau muncul data orang lain, berhenti, jangan dibaca lebih jauh, jangan diunduh, catat endpoint dan waktu saja.
5. Hormati batas rate dan jam yang wajar. Kalau server melambat atau error massal, berhenti dan catat.
6. Jangan uji pembayaran nyata, pengiriman pesan ke pengguna lain, atau aksi yang tidak bisa dibatalkan, kecuali program menyediakan sandbox dan mengizinkan tertulis.
7. Token, cookie, dan kunci API akun uji diperlakukan seperti rahasia. Sensor di screenshot dan laporan bersama.

## Bukti yang dikumpulkan

1. Langkah reproduksi bernomor, dari login akun A sampai hasil akhir, bisa diulang tim tanpa menebak.
2. Permintaan dan respons kunci, disensor seperlunya, menunjukkan identifier akun B diakses akun A.
3. Screenshot atau video pendek kalau program memintanya, menampilkan akun dan hasil dalam satu frame.
4. Dampak dalam satu kalimat, misalnya akun A membaca dokumen privat akun B tanpa izin.
5. Catatan pembersihan, misalnya data uji dihapus dan token uji dicabut setelah bukti diambil.

## Setelah pengujian

1. Bersihkan artefak uji yang aman dibersihkan, dan catat yang tidak bisa dibersihkan.
2. Tulis laporan selagi ingatan segar, pakai skill severity framing.
3. Simpan tabel differential testing sebagai arsip pribadi, bukan dibagikan publik.
4. Kalau tidak ada temuan, catat permukaan yang sudah diuji supaya tidak diulang tanpa delta. Hasil negatif yang tercatat menghemat waktu ronde berikutnya.

## Batas publik vs rahasia dapur

Skill ini fondasi publik: syarat live, cara dua akun, differential testing, dan aturan berhenti boleh dibagikan. Yang tidak dibagikan adalah kredensial akun uji, identifier dan token, daftar endpoint hasil recon target aktif, tabel differential target yang sedang dikerjakan, dan teknik spesifik per bug class. Kalau ragu apakah sesuatu fondasi atau rahasia dapur, anggap rahasia dapur dan tanya Rafi dulu.
