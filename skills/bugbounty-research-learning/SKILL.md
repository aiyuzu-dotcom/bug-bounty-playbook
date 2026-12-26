---
name: bugbounty-research-learning
description: Cara deep research bug class yang belum diketahui dari sumber resmi, CVE dan advisory, writeup publik, dan lab lokal, dengan hipotesis dan PoC aman. Pakai saat belajar kelas bug baru sebelum hunt.
---

# Bug Bounty Research Learning

Skill fondasi untuk belajar bug class yang belum dikuasai, sebelum dipakai hunt. Tujuannya paham akar bug, bukan menghafal payload. Belajar selalu di lab lokal atau akun sendiri, tidak pernah di sistem orang lain tanpa izin tertulis dan scope yang jelas.

## Urutan sumber, dari paling bisa dipercaya

1. Sumber resmi vendor dan standar: dokumentasi produk, halaman security, policy program, RFC, dan panduan resmi framework. Ini yang menentukan perilaku yang benar.
2. CVE dan advisory resmi: NVD, GitHub Security Advisories, advisory vendor, dan changelog rilis. Baca versi terdampak, versi fix, dan akar penyebabnya.
3. Writeup publik peneliti lain: laporan yang sudah disclose, blog riset, dan talk konferensi. Baca untuk pola pikir, bukan untuk copy payload mentah.
4. Kode sumber dan diff fix: commit perbaikan menunjukkan persis baris yang salah dan kenapa fix-nya begitu. Ini sumber belajar paling dalam.
5. Lab lokal: aplikasi latihan yang memang dibuat untuk dilatih, atau versi rentan yang dijalankan sendiri di mesin sendiri.

Kalau sumber bertentangan, sumber resmi dan kode menang atas writeup. Catat konfliknya, jangan dipilih yang paling enak didengar.

## Cara membaca satu bug class

Untuk tiap bug class baru, jawab 6 pertanyaan ini tertulis:

1. Apa akar penyebabnya, dalam satu kalimat sederhana.
2. Prasyarat apa yang harus ada supaya bug bisa terjadi, misalnya login, role tertentu, fitur aktif, atau konfigurasi khusus.
3. Dampak nyatanya apa, data apa yang bocor, aksi apa yang bisa dilakukan penyerang, dan siapa korbannya.
4. Bagaimana cara membuktikannya dengan aman, bukti minimal apa yang cukup tanpa menyentuh data orang lain.
5. Bagaimana fix yang benar, dan fix setengah jadi seperti apa yang masih menyisakan celah.
6. Kenapa bug ini sering duplikat atau ditolak di program bounty, misalnya sudah dilaporkan, dianggap fitur, atau dampaknya tidak terbukti.

Kalau 6 pertanyaan ini belum bisa dijawab, bug class itu belum siap dipakai hunt. Lanjut belajar dulu.

## Hipotesis sebelum PoC

Jangan mulai dari payload. Mulai dari hipotesis yang bisa dibuktikan salah:

- Tulis hipotesis: fitur X percaya input Y tanpa cek Z, jadi akun A bisa melihat data akun B.
- Tulis prediksi: kalau hipotesis benar, request ini menghasilkan data B. Kalau salah, server menolak.
- Tulis batas aman: hanya akun sendiri A dan B, hanya data sintetis, berhenti begitu terbukti.
- Uji satu variabel sekali jalan. Ubah satu hal, catat hasilnya, baru ubah hal berikutnya.

Hipotesis yang jelas membuat PoC pendek dan laporan meyakinkan. Payload tanpa hipotesis membuat laporan ditolak sebagai tebakan.

## PoC aman

- PoC lokal dulu: mock, unit test, atau lab lokal yang meniru perilaku rentan. PoC lokal yang bersih sering cukup untuk laporan SDK dan library.
- Live hanya di scope tertulis, akun sendiri, data sintetis sendiri, rate rendah, manual.
- Bukti minimal: cukup tunjukkan akses atau dampaknya, jangan ambil data asli orang lain, jangan ubah data produksi, jangan tinggalkan backdoor atau akun sisa.
- Berhenti setelah terbukti. Rantai eksploitasi lanjutan hanya kalau program mengizinkan dan dampaknya perlu dibuktikan, maksimal usaha wajar sebelum lapor sebagai Low.
- Catat langkah reproduksi persis, versi, konfigurasi, dan hasil yang diharapkan vs hasil nyata.

## Catatan Observed, Inferred, Confirmed

Pisahkan tiga tingkat kepastian di setiap catatan riset:

- Observed: yang benar-benar terlihat dari sumber atau pengujian, misalnya "versi 2.2.1 mengirim ulang stream kosong pada retry".
- Inferred: dugaan dari observasi, misalnya "kemungkinan semua jalur upload kena".
- Confirmed: yang sudah dibuktikan dengan pengujian terkontrol, misalnya mock menunjukkan attempt pertama 10016 byte, retry 0 byte.

Laporan ke tim hanya boleh mengklaim Observed dan Confirmed. Inferred boleh disebut sebagai dugaan yang perlu dicek tim, bukan sebagai fakta. Mencampur ketiganya adalah penyebab umum laporan ditolak atau diturunkan severity-nya.

## Anti-duplikat saat belajar

- Sebelum mendalami bug class di target tertentu, cek advisory, CVE, issue, dan PR publik target itu. Bug yang sudah ada fix atau issue terbuka hampir pasti duplikat.
- Pelajari pola fix tidak lengkap: fix untuk satu jalur sering menyisakan jalur saudara. Itu temuan baru yang sah kalau akar dan dampaknya bisa dibedakan dari laporan lama.
- Catat temuan lama kita sendiri di journal supaya tidak melapor ulang bug yang sama dengan baju berbeda.

## Ritme belajar yang realistis

- Satu bug class sekali jalan, sampai 6 pertanyaan di atas terjawab dan satu lab selesai.
- Urutan dari yang paling sering dibayar dan paling sering muncul di scope web dan API, baru ke mobile dan web3.
- Setiap sesi belajar menghasilkan satu file catatan: ringkasan akar bug, prasyarat, dampak, bukti aman, fix, dan alasan duplikat atau ditolak.
- Ulangi lab yang sama seminggu kemudian tanpa melihat catatan. Kalau masih bisa, bug class itu sudah nempel.

## Batas publik dan rahasia dapur

Yang boleh dibagikan ke publik: cara belajar, urutan sumber, format catatan, glosarium, dan peta bug class umum. Yang tidak boleh dibagikan: skill bug class spesifik hasil pengalaman hunt, target aktif, laporan belum disclose, email tim, wallet, dan secret. Belajar dari writeup publik itu sah. Menyalin teknik spesifik kita sendiri ke repo publik itu membuang keunggulan.

## Aturan tulis

- Tanpa em dash dan tanpa en dash di catatan, draft, dan laporan. Pakai hyphen biasa atau koma.
- Signature laporan persis: Asyrafi Alamsyah (yuki0x), Indonesia.
- Severity adalah permintaan, bukan janji. Tulis accept Low atau accept Info kalau dampaknya memang di perbatasan.
