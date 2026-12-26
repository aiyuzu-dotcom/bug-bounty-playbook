---
name: bugbounty-target-ev
description: Memilih target bug bounty berdasarkan peluang bayar, crowding, sinyal positif, dan fokus 3 sampai 5 target. Pakai setelah scout dan gate, sebelum mendalami target.
---

# Bug Bounty Target EV

Skill fondasi untuk memilih target yang layak didalami. Gate menjawab boleh atau tidak. EV, expected value atau nilai harapan, menjawab layak atau tidak. Target yang lolos gate tapi ramai, pelit, dan lambat balas bisa kalah dari target conditional yang sepi dan responsif. Skill ini membuat pilihan itu dengan angka dan sinyal, bukan perasaan.

## Rumus sederhana

EV kasar sama dengan peluang temuan valid dikali peluang dibayar dikali reward yang realistis, dikurangi waktu dan biaya.

Tidak perlu angka presisi. Cukup nilai tiap faktor rendah, sedang, atau tinggi, lalu bandingkan antar target. Yang penting alasannya tertulis, supaya pilihan bisa diaudit ulang.

## Faktor peluang temuan valid

1. Permukaan luas tapi terpetakan. Banyak fitur, API, dan peran berarti banyak tempat bug bersembunyi, asal scope jelas.
2. Fitur baru atau berubah. Rilis baru, integrasi baru, dan migrasi sering membawa bug segar yang belum ditemukan orang.
3. Kode terbuka atau SDK publik. Bisa dibaca static dulu sebelum live, menghemat waktu dan mengurangi tebakan.
4. Delta sejak audit terakhir. Commit perbaikan yang tidak lengkap adalah sinyal kuat, karena akar masalahnya sudah diketahui sebagian.
5. Kecocokan kemampuan. Target yang bug class dominannya sudah dikuasai bernilai lebih tinggi dari target yang butuh belajar dari nol.

## Faktor crowding

Crowding adalah seberapa ramai target sudah diburu peneliti lain.

1. Program tua di platform besar biasanya ramai. Bug mudah sudah habis, sisa bug sulit atau duplikat.
2. Program baru, niche, atau baru membuka scope biasanya lebih sepi.
3. Laporan publik yang banyak dan baru menandakan permukaan sudah disisir.
4. Reward besar menarik keramaian. Reward sedang di target sepi sering lebih menguntungkan dari reward besar di target ramai.
5. Duplikat berulang di catatan sendiri adalah sinyal crowding paling jujur. Percaya data sendiri.

## Faktor peluang dibayar

1. Floor binding tertulis mengalahkan range besar yang discretionary.
2. Riwayat pembayaran publik, misalnya laporan yang diakui dan reward yang diumumkan.
3. Kecepatan dan kualitas balasan. Tim yang membalas teknis dalam hitungan hari lebih baik dari tim yang diam berbulan-bulan.
4. Payout yang benar-benar bisa diterima peneliti Indonesia dengan KTP, tanpa passport, tanpa deposit.
5. Kejelasan severity. Tabel tier yang jelas mengurangi risiko temuan diturunkan jadi tidak dibayar.

## Sinyal positif yang menaikkan prioritas

- Balasan manusia yang teknis, bukan auto-ack.
- Fix diam-diam setelah laporan, menandakan laporan dibaca dan dianggap benar.
- Undangan ke program private atau scope baru.
- Advisory atau changelog yang menyentuh area yang sedang didalami.
- Temuan sendiri yang nyaris valid, tinggal satu mata rantai lagi.

## Sinyal negatif yang menurunkan prioritas

- Bounce berulang, kanal mati, atau program ditutup tanpa pengumuman.
- Penolakan generik tanpa alasan teknis berkali-kali.
- Duplikat terus di permukaan yang sama.
- Syarat baru yang memberatkan, misalnya passport, deposit, atau Signal tinggi.
- Tidak ada delta kode atau fitur sejak lama, permukaan sudah kering.

## Fokus 3 sampai 5 target

1. Pilih 3 sampai 5 target positif untuk didalami bergiliran. Lebih dari itu fokus pecah, kurang dari itu risiko menunggu satu tim.
2. Campur jenisnya. Misalnya satu target live dua akun, satu target kode terbuka static, satu target menunggu balasan probe.
3. Setiap target punya catatan keadaan: gate, sinyal terakhir, permukaan sudah diuji, hipotesis berikutnya, dan tanggal cek ulang.
4. Target yang kering diparkir dengan syarat hidup lagi yang tertulis, misalnya delta kode, balasan tim, atau scope baru. Parkir bukan buang.
5. Scout program baru tetap jalan di latar, tapi tidak boleh menggeser fokus deepen setiap hari. Program baru masuk daftar hanya kalau EV-nya mengalahkan target fokus terlemah.

## Ritme menilai ulang

1. Nilai ulang EV tiap minggu atau setelah sinyal besar, misalnya balasan tim, fix, atau penolakan.
2. Catat prediksi dan hasil. Kalau target yang dinilai tinggi ternyata duplikat terus, turunkan bobot faktor yang meleset.
3. Metrik sendiri adalah guru terbaik. Pakai template metrik untuk mencatat balas, duplikat, ditolak, dan cair per target.

## Batas publik vs rahasia dapur

Skill ini fondasi publik: rumus EV, faktor crowding, sinyal positif dan negatif, dan aturan fokus boleh dibagikan. Yang tidak dibagikan adalah daftar target aktif beserta penilaian EV-nya, catatan sinyal per target, hipotesis yang sedang dikejar, dan data metrik pribadi. Kalau ragu apakah sesuatu fondasi atau rahasia dapur, anggap rahasia dapur dan tanya Rafi dulu.
