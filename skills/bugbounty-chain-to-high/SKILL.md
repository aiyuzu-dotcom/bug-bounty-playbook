---
name: bugbounty-chain-to-high
description: Merantai temuan Low atau Medium menjadi High atau Critical dengan hipotesis rantai, bukti aman akun sendiri, dan berhenti sebelum dampak nyata ke orang lain. Pakai setelah satu temuan valid ditemukan, sebelum laporan dikirim.
---

# Bug Bounty Chain to High

Skill fondasi untuk menaikkan severity secara jujur. Satu bug kecil sering dibayar Low atau ditolak sebagai hardening. Rantai yang terbukti, misalnya bocor token lalu ambil alih akun, adalah dampak nyata yang diakui tim sebagai High. Skill ini mengajarkan cara mencari rantai itu tanpa mengarang dampak dan tanpa menyentuh akun atau data orang lain.

## Prinsip dasar

1. Rantai harus terbukti, bukan dibayangkan. Setiap mata rantai diuji sendiri dengan akun sendiri, lalu sambungannya dibuktikan ujung ke ujung satu kali.
2. Dampak menentukan severity, bukan nama bug. IDOR yang cuma membaca nama tampilan itu Low. IDOR yang membaca token reset lalu mengganti password akun korban sintetis itu High.
3. Berhenti setelah bukti. Buktikan ambil alih akun sintetis milik sendiri, lalu berhenti. Jangan lanjut ke data, saldo, atau aksi merusak.
4. Satu laporan, satu rantai. Kalau mata rantai berdiri sendiri sebagai bug terpisah, tanya dulu apakah tim menggabungkan laporan terkait. Jangan pecah rantai jadi banyak laporan Low demi jumlah.
5. Kalau rantai gagal setelah usaha wajar, kirim temuan aslinya apa adanya. Jangan tahan laporan valid berminggu-minggu demi rantai yang belum tentu ada.

## Kapan merantai

- Temuan awal valid tapi dampaknya kecil, misalnya bocor identifier, token lemah, redirect terbuka, atau izin yang terlalu longgar.
- Temuan awal memberi sesuatu yang bisa dipakai di tempat lain, misalnya token, URL bertanda tangan, peran, atau akses baca yang bisa jadi akses tulis.
- Program membayar High jauh lebih besar dari Low, dan scope mengizinkan pengujian akun sendiri.
- Ada waktu. Aturan praktis: beri usaha rantai sekitar 30 menit terfokus sebelum mengirim Low, lebih lama kalau sinyal sambungannya kuat.

Jangan merantai kalau temuan awal sudah High sendiri, kalau scope melarang langkah berikutnya, atau kalau langkah berikutnya butuh akun, data, atau persetujuan orang lain.

## Peta sambungan yang umum

Peta ini fondasi umum, bukan resep target tertentu.

1. Bocor identifier ke akses data. ID pengguna, ID dokumen, atau ID tenant bocor, lalu endpoint lain menerima ID itu tanpa cek kepemilikan.
2. Bocor token ke ambil alih akun. Token reset, token sesi, kunci API, atau tautan undangan bocor, lalu dipakai mengganti kredensial atau menambah peran.
3. Akses baca ke akses tulis. Endpoint baca mengembalikan field yang bisa dikirim balik ke endpoint tulis, misalnya peran, status verifikasi, atau saldo poin.
4. Redirect atau XSS terbatas ke pencurian sesi. Hanya kalau cookie sesi benar-benar bisa diambil atau aksi atas nama korban sintetis terbukti, bukan sekadar alert muncul.
5. Upload terbatas ke eksekusi atau XSS tersimpan. File yang diterima lalu disajikan dari origin tepercaya, atau diproses parser yang menjalankan isinya.
6. SSRF terbatas ke layanan internal. Hanya di dalam scope tertulis dan hanya membuktikan jangkauan, misalnya membaca metadata sintetis atau respons penanda, bukan mengunduh data internal.
7. Business logic kecil ke kerugian nyata. Kupon, refund, poin, atau batas kuota yang bisa diulang sampai nilai ekonomisnya jelas, dihitung dengan angka, bukan klaim.
8. Race condition ke duplikasi nilai. Dua permintaan bersamaan menggandakan saldo, tiket, atau hak, dibuktikan di akun sendiri dengan nilai sintetis.

## Cara menyusun hipotesis rantai

Tulis hipotesis sebelum menguji, dalam format ini:

1. Temuan awal: apa yang terbukti, di endpoint atau fitur apa, dengan akun siapa.
2. Yang didapat: token, ID, peran, file, atau akses apa persisnya.
3. Pintu berikutnya: fitur apa yang menerima hasil itu, dan cek apa yang diduga hilang.
4. Dampak akhir: apa yang bisa dilakukan ke akun korban sintetis, dan kenapa itu High atau Critical menurut tabel program.
5. Bukti minimal: langkah paling kecil yang membuktikan dampak akhir tanpa merusak.
6. Titik berhenti: kondisi apa yang membuat pengujian dihentikan, misalnya menyentuh data bukan milik sendiri.

Kalau hipotesis tidak bisa ditulis sejelas itu, rantai belum siap diuji. Kembali ke research bug class terkait.

## Bukti aman dengan akun sendiri

1. Pakai dua akun sendiri, penyerang dan korban sintetis, keduanya milik peneliti, data sintetis, tanpa orang lain terlibat.
2. Buktikan mata rantai satu per satu, catat permintaan dan respons yang relevan, sensor token penuh di catatan bersama.
3. Buktikan sambungan ujung ke ujung satu kali saja. Ulangi hanya kalau bukti pertama tidak terekam.
4. Setelah dampak akhir terbukti di akun sintetis, berhenti. Jangan buka data lain, jangan ubah saldo nyata, jangan kirim pesan ke pengguna lain.
5. Bersihkan artefak uji kalau scope mengizinkan, misalnya hapus file uji dan cabut token uji, lalu catat pembersihannya di laporan.
6. Kalau di tengah jalan muncul data orang lain, berhenti, jangan dibaca lebih jauh, catat waktu dan endpoint saja, dan laporkan apa adanya.

## Menilai hasil rantai

- Critical: ambil alih akun admin, eksekusi kode di server, atau akses data semua pengguna, terbukti ujung ke ujung.
- High: ambil alih satu akun pengguna biasa, akses data sensitif pengguna lain dalam skala jelas, atau kerugian finansial nyata per akun.
- Medium: dampak nyata tapi terbatas, butuh interaksi korban yang tidak wajar, atau hanya sebagian data.
- Low: temuan valid tanpa sambungan dampak, atau rantai yang putus di tengah.

Sebutkan tier yang diminta dan tier yang diterima kalau diturunkan. Misalnya minta High, terima Medium. Itu jujur dan memudahkan triage.

## Kesalahan yang sering membuat rantai ditolak

1. Dampak dibayangkan. Menulis penyerang bisa mengambil alih akun padahal yang terbukti cuma bocor ID.
2. Prasyarat disembunyikan. Rantai butuh korban klik, butuh peran admin, atau butuh konfigurasi langka, tapi tidak ditulis.
3. Bukti dari akun orang lain. Sekali menyentuh data nyata, laporan bisa ditolak dan safe harbour bisa hilang.
4. Rantai dari dua bug yang sama-sama belum terbukti. Dua dugaan bukan satu bukti.
5. Mengulang eksploitasi berkali-kali demi video bagus. Satu bukti bersih lebih kuat dari sepuluh pengulangan.

## Batas publik vs rahasia dapur

Skill ini fondasi publik: peta sambungan umum, format hipotesis, dan aturan bukti aman boleh dibagikan. Yang tidak dibagikan adalah resep rantai spesifik per target, daftar endpoint dan parameter hasil recon target aktif, token atau data uji, dan teknik bug class rinci yang jadi keunggulan hunt sendiri. Kalau ragu apakah sesuatu fondasi atau rahasia dapur, anggap rahasia dapur dan tanya Rafi dulu.
