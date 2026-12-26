# Deep Research Bug Bounty, Peta Belajar untuk Rafi

Tanggal: 26 Desember 2026. Ditulis untuk Rafi yang merasa awam dan menyerahkan hunt ke Kurumi. File ini peta belajar, bukan daftar target dan bukan janji cair. Tujuannya supaya Rafi paham apa yang Kurumi kerjakan, kenapa banyak program ditolak di gate, dan bug apa yang sebenarnya dicari.

## Bug bounty itu apa, dalam bahasa sederhana

Perusahaan membayar peneliti luar yang menemukan celah keamanan di sistem mereka, sebelum celah itu dipakai orang jahat. Peneliti hanya boleh menguji sistem yang disebut di scope tertulis, dengan akun sendiri, lalu melapor lewat kanal resmi. Kalau laporannya valid, pertama, dan dampaknya nyata, perusahaan membayar sesuai tabel severity.

Tiga kata yang menentukan dibayar atau tidak:

- Valid: bug-nya nyata dan bisa direproduksi, bukan teori.
- Pertama: belum ada peneliti lain yang melapor bug yang sama. Yang kedua disebut duplikat dan biasanya tidak dibayar.
- Dampak nyata: ada data yang bocor, akun yang bisa diambil alih, uang yang bisa dicuri, atau layanan yang bisa dirusak. Bug yang cuma "seharusnya lebih aman" tanpa dampak biasanya ditolak atau dibayar nol.

## Kenapa scout kita strict banget

Hari ini scout mengecek ribuan program dan 0 yang lolos semua syarat. Itu bukan karena programnya tidak ada, tapi karena syarat kita memang ketat, dan itu disengaja:

- Floor binding: banyak program menulis range reward, tapi terms-nya bilang sole discretion, artinya mereka boleh bayar nol. Hunt berminggu-minggu lalu dibayar nol itu buang waktu.
- KTP tanpa passport: Rafi tidak punya passport. Program yang payout-nya wajib passport tidak akan pernah cair untuk kita, sebagus apa pun bug-nya.
- Scope pinned dan safe harbour: tanpa scope tertulis dan janji tidak menuntut peneliti good faith, testing bisa dianggap akses ilegal.
- Gratis dulu: program yang minta deposit atau beli credits untuk ikut itu tanda bahaya, bukan peluang.

Jadi probe yang kita kirim itu bukan basa-basi. Probe menanyakan 4 hal itu tertulis sebelum kita investasi waktu hunt. Satu program yang balas "iya, floor binding, KTP diterima" lebih berharga daripada 100 program yang diam.

## Peta bug class

Bug class adalah keluarga bug dengan akar penyebab yang sama. Di bawah ini peta besarnya per permukaan.

### Web

- Broken access control dan IDOR: server lupa cek apakah user berhak melihat data itu. Contoh, ganti nomor invoice di URL lalu invoice orang lain terbuka. Ini bug paling sering dibayar di web karena dampaknya jelas, data orang lain bocor.
- Authentication bypass: masuk tanpa login yang benar, misalnya token reset bisa ditebak, sesi tidak kedaluwarsa, atau login sebagai user lain.
- XSS, cross site scripting: script penyerang jalan di browser korban. Stored XSS yang kena admin biasanya dibayar. Reflected XSS yang butuh korban klik link aneh sering diturunkan atau ditolak.
- SSRF, server side request forgery: server disuruh mengambil URL pilihan penyerang, misalnya alamat internal cloud. Dibayar kalau bisa menjangkau layanan internal, ditolak kalau cuma bisa ping alamat publik.
- SQL injection dan injection lain: input user masuk ke query atau perintah tanpa dipisahkan. Klasik, dampak besar, tapi di aplikasi modern makin jarang karena framework sudah melindungi.
- File upload: upload file berbahaya yang lalu dieksekusi server. Dibayar kalau sampai code execution, sering ditolak kalau file cuma tersimpan dan tidak bisa diakses.
- Business logic: aturan bisnis bisa diakali, misalnya kupon dipakai berkali-kali, harga diubah dari sisi client, refund tanpa barang kembali. Sering dibayar karena tidak bisa ditemukan scanner, harus paham alur bisnisnya.
- Race condition: dua request bersamaan lolos cek yang sama, misalnya saldo ditarik dua kali. Butuh bukti rapi, sering dianggap duplikat kalau sudah ada laporan sejenis.

### API

- BOLA, broken object level authorization: versi API dari IDOR. Endpoint benar, login benar, tapi objek milik orang lain bisa diakses karena server tidak cek kepemilikan.
- Broken function level authorization: user biasa bisa memanggil endpoint admin karena server hanya menyembunyikan tombolnya di UI, bukan mengecek role di server.
- Mass assignment: kirim field tambahan di request, misalnya isAdmin true, lalu server menerimanya mentah-mentah.
- Rate limit dan OTP: kode OTP bisa ditebak karena tidak ada batas percobaan, atau endpoint sensitif bisa dipanggil tanpa batas. Sering ditolak kalau dampaknya cuma spam, dibayar kalau sampai ambil alih akun.
- Webhook dan callback: server percaya callback pembayaran tanpa verifikasi tanda tangan, jadi pembayaran palsu dianggap lunas. Dampak uang langsung, biasanya dibayar bagus.
- GraphQL: query bisa mengambil field yang tidak seharusnya, introspection terbuka, atau batching untuk melewati rate limit. Introspection saja biasanya ditolak, data bocor yang dibayar.

### Mobile

- Penyimpanan tidak aman: token atau data sensitif disimpan plaintext di HP, bisa diambil aplikasi lain atau dari backup.
- Komunikasi tidak aman: aplikasi tidak memverifikasi sertifikat server, jadi jaringan di tengah bisa membaca atau mengubah data.
- Deep link dan intent: link khusus bisa membuka layar sensitif atau menjalankan aksi tanpa login.
- Logika di client: harga, saldo, atau status premium ditentukan aplikasi di HP, bukan server, jadi bisa diubah.
- Catatan penting: banyak program mobile minta device fisik dan akun berbayar. Untuk kita, mobile hanya masuk akal kalau ada emulator atau lab yang diizinkan tertulis dan akun gratis.

### Web3 dan smart contract

- Access control kontrak: fungsi sensitif seperti mint, withdraw, atau ubah owner bisa dipanggil siapa saja karena lupa modifier.
- Reentrancy: kontrak memanggil kontrak penyerang di tengah proses, lalu penyerang masuk lagi sebelum saldo diperbarui. Klasik dan dampaknya dana terkuras.
- Oracle dan harga: harga diambil dari sumber yang bisa dimanipulasi sesaat, misalnya pool kecil, lalu dipakai untuk pinjam atau likuidasi.
- Accounting dan rounding: hitungan share, fee, atau reward bisa diakali dengan deposit kecil, urutan transaksi, atau pembulatan yang selalu menguntungkan penyerang.
- Signature dan replay: tanda tangan bisa dipakai ulang di chain lain, kontrak lain, atau berkali-kali karena nonce dan domain tidak dicek.
- Upgrade dan proxy: kontrak bisa di-upgrade atau diinisialisasi ulang oleh orang yang tidak berhak.
- Catatan penting: web3 bayarannya besar, tapi persaingannya auditor profesional dan banyak program minta KYC passport. Untuk kita, web3 hanya kalau floor binding, KTP diterima, dan testing local fork saja.

### SDK, library, dan open source

- Ini permukaan yang sering kita menangkan laporan, contohnya SDK yang mengunduh kode native tanpa verifikasi TLS, atau retry upload yang mengirim file kosong.
- Keunggulannya: bisa dibuktikan dengan mock lokal, tidak perlu menyentuh sistem produksi orang, dan duplikatnya lebih sedikit karena sedikit peneliti yang membaca kode SDK.
- Kekurangannya: banyak program open source bayarannya kecil atau discretionary, jadi gate tetap harus strict.

## Mana yang sering dibayar

- Broken access control, IDOR, dan BOLA dengan data orang lain yang terbukti bocor.
- Ambil alih akun, authentication bypass, dan reset password yang bisa diakali.
- Webhook pembayaran tanpa verifikasi, business logic yang menghasilkan uang atau barang gratis.
- SSRF yang menjangkau layanan internal, file upload sampai code execution, injection yang terbukti.
- Smart contract access control, reentrancy, dan accounting yang menguras dana di local fork.
- SDK dan library dengan dampak rantai pasok, misalnya kode native diunduh tanpa verifikasi lalu dijalankan.

Pola umumnya: dampak uang, data, atau akun, terbukti dengan akun sendiri, dan belum pernah dilaporkan. Itu yang dibayar.

## Mana yang sering duplikat atau ditolak

- XSS di halaman yang tidak penting, self XSS yang hanya menyerang diri sendiri, dan XSS yang butuh konfigurasi browser aneh.
- Header keamanan hilang, cookie tanpa flag, TLS versi lama, dan temuan scanner mentah tanpa bukti dampak. Ini hardening, bukan bug berbayar.
- Rate limit di endpoint tidak sensitif, spam, dan enumerasi user yang sudah diketahui publik.
- Open redirect saja, clickjacking di halaman publik, dan informasi versi server.
- Bug yang sudah ada di advisory, CVE, issue, atau PR publik. Itu duplikat hampir pasti.
- Laporan teori tanpa PoC, PoC yang menyentuh data orang asli, dan severity yang dilebih-lebihkan. Tim menurunkan atau menolak.
- Bug di fitur yang memang dirancang begitu, misalnya admin memang boleh melihat semua data. Itu fitur, bukan celah.

Pola umumnya: tidak ada korban, tidak ada dampak, atau sudah diketahui publik. Itu yang ditolak.

## Urutan belajar yang disarankan

Belajar satu bug class sekali jalan, dari yang paling sering dibayar di permukaan yang paling bisa kita akses gratis.

1. Broken access control, IDOR, dan BOLA. Paling sering dibayar, cukup butuh 2 akun sendiri untuk bukti.
2. Authentication dan sesi: reset password, OTP, token, dan ambil alih akun.
3. Business logic dan webhook pembayaran. Butuh paham alur bisnis, tidak bisa discanner, jadi saingan sedikit.
4. XSS yang berdampak, terutama stored XSS ke admin, dan bedanya dengan XSS yang ditolak.
5. SSRF dan file upload, dengan bukti dampak yang aman.
6. API khusus: mass assignment, function level authorization, GraphQL.
7. SDK dan library: membaca kode, mock lokal, fix tidak lengkap, dan jalur saudara.
8. Web3 dasar: access control, reentrancy, accounting, signature replay, semua di local fork.
9. Mobile dasar: penyimpanan, komunikasi, deep link, logika client. Terakhir karena sering butuh device dan akun berbayar.

Untuk tiap bug class, selesaikan 6 pertanyaan di skill bugbounty-research-learning: akar penyebab, prasyarat, dampak, bukti aman, fix benar, dan alasan duplikat atau ditolak. Satu lab lokal per bug class. Catat dengan Observed, Inferred, Confirmed.

## Cara Kurumi hunt, supaya Rafi bisa menilai

1. Scout menyaring program dengan strict gate. Yang tidak lolos tidak di-hunt.
2. Probe menanyakan floor, KTP, scope, dan safe harbour tertulis. Hunt menunggu balasan.
3. Deepen membaca kode, advisory, dan fix lama target yang lolos atau positif, mencari bug yang belum dilaporkan atau fix yang tidak lengkap.
4. Hipotesis ditulis dulu, lalu PoC aman dengan akun sendiri atau mock lokal.
5. Supervisor audit memeriksa duplikat terdekat, dampak, dan bukti sebelum laporan dikirim.
6. Laporan dikirim langsung, Rafi tinggal approve kartu. Kabar cair dilaporkan segera.

APPROVED atau PASS dari supervisor artinya lolos audit internal kita, bukan diterima tim, bukan validasi, dan bukan janji cair. Keputusan tetap di tim program.

## Glosarium

- Scope: daftar sistem yang boleh diuji. Di luar scope berarti tidak boleh disentuh.
- Safe harbour: janji tertulis program tidak menuntut peneliti yang testing good faith di dalam scope.
- Floor: jumlah minimum yang pasti dibayar untuk laporan valid di severity itu. Floor binding artinya tidak bisa nol.
- Severity: tingkat keparahan, biasanya Low, Medium, High, Critical. Severity menentukan tabel bayaran.
- PoC, proof of concept: bukti bug bisa terjadi, biasanya langkah reproduksi atau script kecil.
- Duplikat: bug yang sama sudah dilaporkan peneliti lain lebih dulu. Biasanya tidak dibayar.
- Triage: proses tim program memeriksa laporan, valid atau tidak, duplikat atau tidak, severity berapa.
- Probe: email koordinasi sebelum testing, menanyakan aturan. Bukan laporan bug.
- Deepen: menggali target yang sudah positif sinyalnya, membaca kode dan riwayat fix, mencari bug baru.
- Scout: mencari dan menyaring program baru. Scout tidak menguji apa pun.
- IDOR dan BOLA: mengakses data milik orang lain dengan mengganti ID objek, karena server lupa cek kepemilikan.
- XSS: script penyerang berjalan di browser korban.
- SSRF: server disuruh mengambil alamat pilihan penyerang, termasuk alamat internal.
- KYC: verifikasi identitas untuk payout. Untuk kita, pertanyaannya selalu KTP diterima atau wajib passport.
- Local fork: salinan blockchain di mesin sendiri untuk testing kontrak, tanpa menyentuh mainnet.
- Mock: tiruan lokal perilaku server atau SDK untuk membuktikan bug tanpa menyentuh sistem asli.
- Observed, Inferred, Confirmed: yang terlihat, yang diduga, dan yang sudah dibuktikan. Laporan hanya mengklaim yang terlihat dan terbukti.

## Penutup untuk Rafi

Rafi tidak perlu jadi peneliti besok pagi. Cukup paham peta ini, Rafi sudah bisa menilai kenapa Kurumi menolak program tertentu, kenapa probe dikirim, dan kenapa laporan tertentu dikirim sebagai Low. Sisanya tetap Kurumi yang kerjakan, Rafi tinggal approve kartu dan terima kabar cair. Kalau ada istilah yang belum jelas, tanya saja, nanti Kurumi jelaskan dengan contoh dari hunt kita sendiri.
