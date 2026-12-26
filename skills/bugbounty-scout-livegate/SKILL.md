---
name: bugbounty-scout-livegate
description: Scout maraton program bug bounty berbayar yang fresh dengan strict gate, 3 lane, grep journal anti-ulang, top conditional probe, dan supervisor audit. Pakai saat mencari program baru, bukan saat menguji target.
---

# Bug Bounty Scout Livegate

Skill fondasi untuk mencari program bug bounty berbayar yang benar-benar bisa dibayar ke peneliti Indonesia, tanpa menguji apa pun dulu. Scout hanya membaca halaman resmi, menilai gate, dan menyiapkan probe. Scout tidak signup, tidak login, tidak live test, tidak bayar, tidak transaksi, dan tidak kirim email. Yang kirim probe adalah parent setelah audit.

## Prinsip dasar

1. Gratis dulu. Program yang minta pay-to-submit, deposit, beli credits, atau akun berbayar untuk ikut, lapor, atau cair adalah NO-GO kecuali Rafi memerintah lain secara eksplisit.
2. Bukti tertulis mengalahkan klaim. Tabel reward di halaman resmi, scope tertulis, safe harbour tertulis, dan kanal lapor verbatim adalah bukti. Postingan komunitas, direktori pihak ketiga, dan tebakan alamat email bukan bukti.
3. Floor binding mengalahkan range. Range Low 50 sampai 250 tidak berarti apa-apa kalau terms bilang sole discretion, indicative only, may reward, atau can pay zero. Itu conditional, bukan PASS.
4. KTP tanpa passport harus tertulis atau dikonfirmasi tertulis. Kalau belum tertulis, itu blocker, bukan asumsi lolos.
5. Satu ronde, satu top conditional. Jangan kirim probe ke semua conditional. Pilih yang paling dekat lolos, sisanya park sebagai runner up.

## Strict gate

Kandidat hanya PASS kalau semua poin ini terbukti tertulis di sumber resmi:

- Program berbayar resmi dengan nama persis, bukan program perusahaan induk atau produk saudara yang diasumsikan ikut.
- Kanal lapor eligible verbatim, email atau form resmi yang memang menerima laporan bounty, bukan privacy, sales, atau support umum.
- Floor cash binding untuk Low dan Medium, tidak bisa nol untuk laporan valid pertama yang in scope dan reproducible.
- Scope pinned, host, aplikasi, API, atau aset disebut eksplisit, plus yang out of scope jelas.
- Safe harbour tertulis untuk riset good faith di dalam scope dengan akun sendiri.
- Payout ke Indonesia dengan KTP tanpa passport terbukti, metode payout jelas, tidak ada syarat passport.
- Tidak ada pay-to-submit, deposit, credits, atau akun berbayar yang wajib.
- Ada jalur test gratis, akun gratis, sandbox, atau local fork, tanpa beli device atau langganan.

Kalau satu saja belum terbukti, hasilnya conditional atau NO-GO, bukan PASS. Tulis blocker-nya satu per satu, jangan diringkas jadi "kurang jelas".

## Pola maraton 3 lane

Satu ronde dibagi 3 lane supaya cakupan luas dan tidak tumpang tindih:

- Lane 1: devtools, cloud, infra, SaaS.
- Lane 2: fintech, crypto, commerce, travel, logistics.
- Lane 3: productivity, HR, CRM, education, health, gaming, media, SEA.

Tiap lane mengevaluasi sekitar 20 sampai 30 kandidat fresh, lalu melaporkan: jumlah dievaluasi, jumlah conditional, jumlah NO-GO, dan tabel kandidat dengan gate per poin. Lane tidak boleh mengulang nama yang sudah ada di journal.

## Grep journal anti-ulang

Sebelum nama masuk tabel, cek dulu nama itu belum pernah dievaluasi:

- Grep nama kandidat di journal bug bounty.
- Grep nama kandidat di file scout-livegate ronde sebelumnya.
- Grep nama kandidat di memory topik bug bounty.

Hanya nama dengan 0 hit yang boleh ditabelkan sebagai fresh. Kalau sudah pernah muncul, kandidat hanya boleh dinilai ulang kalau ada delta tertulis baru, misalnya policy baru, floor baru, atau balasan tertulis dari tim. Tanpa delta, lewati. Ini mencegah scout muter di program yang sama tiap ronde.

## Memilih top conditional

Kalau 0 strict PASS, pilih 1 top conditional untuk probe, urutan prioritas:

1. Amount Low dan Medium sudah dipublish, tinggal floor binding yang belum jelas.
2. Scope pinned dan safe harbour tertulis.
3. Kanal lapor verbatim dan eligible.
4. Blocker tinggal KTP, payout, atau konfirmasi akun gratis.
5. Payout cash atau crypto, bukan coins, points, swag, atau gift card.

Runner up cukup dipark dengan alasan singkat. Jangan deepen runner up sebelum top conditional dapat balasan atau ditutup.

## Probe top conditional

Probe adalah email koordinasi sebelum testing, bukan laporan kerentanan. Isi probe:

- Perkenalkan diri singkat, sebut halaman policy resmi yang dibaca, tegaskan belum testing dan tidak akan testing sebelum balasan tertulis.
- Tanya binding floor Low dan Medium, dan apakah laporan valid bisa dibayar nol.
- Tanya payout KTP Indonesia tanpa passport, metode payout, dokumen identitas dan pajak yang dibutuhkan.
- Tanya scope pinned persis dan host yang harus dihindari.
- Tanya safe harbour tertulis untuk testing good faith dengan akun sendiri.
- Tanya tidak ada fee, deposit, credits, atau akun berbayar, dan ada jalur test gratis.
- Tanya kanal lapor yang eligible kalau belum jelas, misalnya email vs form vs platform.

Aturan tulis probe:

- Tanpa em dash dan tanpa en dash, di subjek maupun isi. Pakai hyphen biasa atau koma.
- Signature persis: Asyrafi Alamsyah (yuki0x), Indonesia.
- Alamat tujuan harus verbatim dari sumber resmi. Jangan menebak alamat dari pola nama domain.
- Jangan klaim punya temuan. Probe tidak berisi finding.

## Supervisor audit

Sebelum probe dikirim parent, supervisor memeriksa:

- Semua nama kandidat grep 0 hit, tidak ada ulangan journal.
- Gate tiap kandidat dinilai dari sumber resmi, bukan direktori pihak ketiga.
- Top conditional memang yang paling dekat lolos, runner up dipark dengan alasan.
- Draft probe lengkap, alamat verbatim, subjek jelas, signature persis.
- Em dash dan en dash terverifikasi 0 di semua file ronde.
- Scout tidak signup, login, live test, bayar, transaksi, atau email.

Hasil audit ditulis di file supervisor ronde itu, bersama file lane 1, 2, dan 3. Parent membaca draft asli dari file supervisor sebelum mengirim, lalu memeriksa Gmail Sent untuk memastikan belum pernah terkirim ke alamat dan subjek yang sama.

## Setelah probe terkirim

- Hunt target itu HOLD sampai balasan tertulis mengkonfirmasi floor, KTP, scope, dan safe harbour.
- Auto-ack bukan jawaban substansi. Bounce berarti alamat mati, bukan penolakan, dan jangan kirim ulang ke alamat tebakan.
- Kalau balasan bilang email tidak eligible, floor discretionary, atau passport wajib, tutup target itu dan catat alasannya.
- Kalau balasan mengkonfirmasi semua gate, baru lanjut deepen dan hunt di scope yang dikonfirmasi saja.
- Lanjut scout ronde berikutnya dengan kandidat fresh, jangan berhenti di satu probe.

## Yang tidak boleh dibagikan ke publik

Skill ini fondasi dan boleh dibagikan. Yang tidak boleh masuk repo publik: target aktif, laporan privat, email tim, wallet, secret, dan skill bug class spesifik yang jadi rahasia dapur. Scout publik cukup mengajarkan cara menyaring program, bukan cara mengeksploitasi bug tertentu.
