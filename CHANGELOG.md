# Riwayat versi

Catatan ini disusun dari versi terbaru ke yang paling lama. Tiap versi memuat apa yang ditambah, apa yang salah, dan apa yang diperbaiki.

Versi 3.5.0 adalah rilis publik pertama. Versi sebelumnya dipakai secara terbatas.

## 4.3.0 (26 Desember 2026)

Yang baru:

- **Aplikasi HP (Android).** Seluruh aplikasi bisa dikendalikan dari HP di Wi-Fi yang sama: Semua akun dengan foto profil, Rich Presence beserta gambarnya, chat, voice, Admin Control, GitHub, Vercel, notifikasi, dan Performa. Bot, akun, dan token tetap di PC, jadi PC harus menyala. Cara memasangnya ada di bab **Kontrol dari HP** pada panduan.
- **Sambungan HP dienkripsi.** Saat pertama kali tersambung, HP menampilkan kode yang dicocokkan dengan **Kode PC** di layar PC. PIN baru dikirim setelah itu.
- **Sakelar Admin Control dari HP** di Pengaturan, untuk mematikan halaman admin di HP saja.

Yang diubah:

- PC hanya mengirim bagian yang sedang dibuka di HP, dan hanya bila isinya berubah.

Yang diperbaiki:

- Foto profil di voice channel sekarang tampil juga untuk server yang belum dibuka.

## 4.2.1 (26 Desember 2026)

Yang baru:

- **Sakelar Rich Presence.** Rich Presence bisa dimatikan dan dinyalakan kapan saja tanpa memutus akun. Isi terakhirnya tetap tersimpan. Sakelarnya ada di kartu **Semua akun** dan di tab **Profil & Presence**.
- **Foto profil di kartu akun pribadi.** Kartu di **Semua akun** sekarang menampilkan foto profil Discord, sama seperti kartu bot. Gambar Rich Presence tampil kecil di sudutnya.

Yang diperbaiki:

- Akun pribadi yang dimatikan lalu dinyalakan lagi langsung tersambung. Sebelumnya bisa tertahan di "terbuka tetapi belum menjawab".
- Bila Discord sedang membatasi sambungan baru, aplikasi menunggu giliran dan menampilkan lamanya.
- Kartu tidak lagi menampilkan "Competing in" tanpa nama. Bot tanpa aktivitas diberi keterangan.

## 4.2.0 (25 Desember 2026)

Yang baru:

- **Pemberitahuan versi baru.** Bila ada rilis baru, tombolnya muncul di kiri bawah dan membuka halaman unduhan. Aplikasi hanya membaca nomor versi di GitHub, tidak mengirim data, dan tidak memasang apa pun sendiri. Bisa dimatikan di Pengaturan.
- **Repo organisasi GitHub** bisa dipakai untuk auto-posting, selama akun Anda anggota organisasinya. Untuk repo privat organisasi, aplikasi mengingatkan sebelum nama dan judulnya ikut diposting.
- **Pratinjau Rich Presence disamakan dengan Discord.** Susunan kartunya mengikuti Discord, GIF ikut bergerak, dan hitungan waktunya dimulai dari saat yang sama. Bila ada yang belum diterapkan, aplikasi memberi tahu. Kartu di **Semua akun** menampilkan isi yang sedang tampil di Discord.
- **Ikon baru untuk Semua akun.**

Yang diubah:

- Warna kembali ke abu gelap dengan aksen biru. Tata letaknya tetap.

Yang diperbaiki:

- Angka notifikasi kini tepat di tengah lingkarannya.
- Halaman yang dibuka tidak lagi mulai dari posisi gulir halaman sebelumnya.

## 4.1.1 (25 Desember 2026)

- Tombol **Join Serenity HUB** sekarang ada di kanan atas setiap halaman, bukan hanya di halaman Tentang.

## 4.1.0 (25 Desember 2026)

Versi ini membuat teks lebih tajam dan aplikasi lebih ringan. Fitur dan susunan halamannya sama dengan 4.0.0.

Tampilan:

- Teks digambar lebih tajam, terutama ukuran kecil di daftar member dan keterangan.
- Tepi daftar yang masih bisa digulir memudar, jadi terlihat ada isi di bawahnya.

Kinerja:

- Server yang ramai memakai CPU lebih sedikit.

Di balik layar:

- Pustaka tampilan dinaikkan ke versi terbaru.
- Kode inti dipecah menjadi bagian kecil dan ditambah pengujian, supaya perbaikan berikutnya lebih aman.

## 4.0.0 (25 Desember 2026)

DCDECK Control sekarang bernama **Serenity Ecosystem**, dengan tampilan baru yang lebih nyaman di mata.

Nama:

- Nama aplikasi, jendela, ikon tray, dan berkas unduhan berubah. Pengaturan dan token lama langsung terbaca, jadi tidak ada yang perlu diisi ulang.
- Teks Rich Presence bawaan yang belum pernah Anda ubah ikut memakai nama baru. Teks buatan Anda tidak disentuh.

Tampilan:

- Warna diganti menjadi abu gelap dengan label krem. Teks lebih besar dan jaraknya lebih lega.
- Halaman pembuka **Semua akun** menampilkan status, ping, notifikasi, dan sakelar tiap akun dan bot.
- Akun pribadi dan bot ada di kolom kiri, halamannya di tab atas. Tombol **+** menambah akun atau bot.
- Kartu akun memakai nama Discord yang sedang aktif begitu akun atau bot itu online.
- Kolom kiri menciut sendiri di jendela yang sempit.

Chat:

- **Kirim sebagai** di bawah kotak chat memilih pengirimnya: bot, atau akun pribadi yang online.

Kinerja:

- Gerakan mouse yang cepat tidak lagi menggambar ulang jendela lebih sering dari yang diperlukan, supaya CPU tidak terbebani.
- Bila Windows tidak memberi data GPU, halaman Performa menuliskan alasannya.

## 3.7.0 (25 Desember 2026)

Versi ini membuat server besar lebih lancar dan ukuran aplikasi lebih kecil.

Kecepatan:

- Server & Chat tidak lagi tersendat di server dengan puluhan ribu member. Pencarian member, Admin Control, dan saran sebutan @ ikut lebih cepat.
- Pengaturan disimpan di latar belakang, jadi tampilan tidak pernah menunggu disk.
- Berkas aplikasi lebih kecil dari versi sebelumnya.

Perbaikan:

- Bila pengaturan gagal disimpan, pesannya langsung muncul dan penyimpanan dicoba lagi otomatis.
- Kata pencarian member tidak lagi terbawa ke tab Role.

Halaman Performa:

- Menampilkan waktu membuka aplikasi.
- Menampilkan kecepatan Discord Desktop membalas Rich Presence untuk tiap akun.

## 3.6.0 (25 Desember 2026)

Rich Presence akun pribadi sekarang bisa memakai gambar dari PC Anda.

Gambar Rich Presence:

- Di **Profil & Presence**, bagian **Gambar**, klik **Pilih dari PC** untuk gambar besar atau kecil. PNG, JPG, WebP, dan GIF bergerak diterima.
- Gambar dipotong menjadi persegi, dikecilkan, dan ditampilkan pratinjaunya sebelum dipasang. GIF yang terlalu besar dikecilkan atau dikurangi framenya sampai muat 4 MB.
- **Galeri** berisi 12 gambar siap pakai. Tautan sendiri dan nama aset tetap bisa dipakai.
- Jatah unggah 5 kali sehari untuk tiap akun, terisi lagi pukul 00.00 WIB. Sisanya tertulis di aplikasi.
- Gambar bisa dihapus dari server kapan saja, dan terhapus sendiri setelah 30 hari tidak dipakai.

Privasi:

- Discord hanya menampilkan gambar yang punya alamat internet, jadi gambar pilihan Anda disimpan di server gambar DCDECK. Fitur ini mati sampai Anda menyetujuinya.
- Yang dikirim hanya gambar itu dan satu kunci acak. Token, ID, dan nama akun Discord tidak ikut. Semua data lain tetap di PC Anda.

## 3.5.1 (25 Desember 2026)

Versi ini menjaga pengaturan dan token agar tidak hilang, memperketat Kontrol dari HP, dan menulis ulang seluruh panduan.

Pengaturan dan token:

- Berkas pengaturan dicadangkan setiap aplikasi dibuka. Bila berkas utamanya rusak, cadangannya dipakai dan Anda diberi tahu lewat Notifikasi.
- Satu isian yang rusak hanya mengembalikan isian itu ke nilai awal, bukan seluruh pengaturan.
- Token yang gagal dibuka Windows tetap disimpan. Sebelumnya token itu terhapus saat pengaturan disimpan lagi.
- Alamat webhook sekarang ikut dienkripsi. Alamat lama dienkripsi otomatis saat versi ini pertama dibuka.

Kontrol dari HP:

- Tampilan baru di halaman Pengaturan: alamat dan PIN mudah dibaca, status jelas, dan daftar HP yang terhubung.
- Tiap HP bisa diputuskan. **Buat PIN baru** mengeluarkan semua HP sekaligus.
- PIN wajib diisi, minimal 6 karakter. Lima kali salah memblokir perangkat itu selama 10 menit.
- Situs web yang dibuka di browser ditolak.

Panduan:

- Seluruh isi ditulis ulang dalam bahasa Indonesia dan Inggris, dengan gambar baru. Ada bagian baru: Server & Chat, Kontrol dari HP, serta Data, cadangan, dan keamanan.
- Halaman Panduan punya kotak pencarian, tautan antarbagian, dan tombol ke bagian sebelum dan sesudahnya.

Lainnya:

- Bila aplikasi tertutup sendiri, sebabnya dicatat di PC ini dan diberitahukan saat dibuka lagi. Catatan itu tidak dikirim ke mana pun.
- Pustaka Windows hanya dimuat dari folder sistem.

Saat memperbarui: bila PIN lama kurang dari 6 karakter, aplikasi meminta PIN baru sebelum HP bisa tersambung lagi.

## 3.5.0 (19 Desember 2026)

Versi ini merapikan panel Akun Pribadi. Tombol yang ujungnya tetap menyuruh pindah ke Discord dihapus.

Dihapus:

- Ubah status, status kustom, dan ganti avatar akun pribadi. Ketiganya hanya menyalin teks atau gambar, lalu pengguna menyelesaikannya sendiri di Discord.
- Tombol **Masuk voice** di panel Akun Pribadi. Tombol itu memasukkan bot, bukan akun pribadi, sehingga membingungkan.
- Menu GitHub dan Vercel di panel Akun Pribadi. Posting otomatis sekarang hanya lewat bot.
- Kolom **Tautan website** pada rute Vercel.

Berubah:

- Judul posting GitHub dan Vercel menjadi tulisan biasa dan tidak bisa diklik. Alamat repo dan website tidak lagi ikut terkirim.
- Panduan dalam aplikasi dan PDF ditulis ulang di bagian yang terdampak, dengan gambar baru.

Saat memperbarui: rute GitHub dan Vercel yang dulu dibuat di panel Akun Pribadi ikut terhapus dan tidak dialihkan ke bot. Gambar avatar yang pernah disiapkan aplikasi juga dibersihkan dari folder data.

## 3.4.1 (19 Desember 2026)

Kesalahan di 3.4.0 dan sebelumnya: daftar repo sebuah akun GitHub ikut menampilkan repo milik akun lain tempat ia menjadi kolaborator. Akibatnya satu repo bisa dipasang pada akun yang salah.

- Setiap akun hanya bisa memilih repo miliknya sendiri.
- Mengganti akun pada sebuah rute mengosongkan repo akun sebelumnya.
- Repo milik akun lain yang diketik manual ditolak, dengan keterangan akun yang benar.
- Rute lama yang salah akun dipindah ke akun pemiliknya bila akun itu terhubung.

Batasan: repo milik organisasi tidak bisa dipakai.

## 3.4.0 (19 Desember 2026)

Menambah posting otomatis dari Vercel ke Discord: build dimulai, berhasil, gagal, atau dibatalkan, untuk produksi dan pratinjau.

- Token Vercel disimpan terenkripsi di PC dan aplikasi hanya membaca status deployment.
- Deployment yang selesai saat aplikasi ditutup menyusul satu kali ketika dibuka lagi.
- Jarak menu di sidebar dirapatkan karena menu baru membuat bagian bawahnya terpotong di jendela kecil.

## 3.3.0 (18 Desember 2026)

Kesalahan yang diperbaiki: Rich Presence Akun 2 tertulis diterima, tetapi profil Discord-nya tidak berubah. Perbaikan di 3.1.1 dan 3.2.1 ternyata belum menyentuh semua penyebabnya.

- Akun 1, 2, dan 3 masing-masing dipasangkan ke Discord Stable, Canary, dan PTB. Pasangannya bisa ditukar.
- Status **RPC** dan **Profil** dipisah. Sebelumnya aplikasi menulis "aktif" padahal profil belum tentu berubah.
- Isian yang pasti ditolak Discord dicegah sebelum dikirim, dengan alasannya.
- Klik **Terapkan** berkali-kali tidak lagi membuat pembaruan terakhir hilang.
- Tombol **Matikan** langsung ditanggapi. Sebelumnya bisa menunggu sampai 10 detik.
- Penghitung waktu "Sejak diterapkan" tidak lagi mundur setelah Discord dibuka ulang.

## 3.2.1 (18 Desember 2026)

Versi 3.2 dikerjakan terpisah dari 3.1.1, sehingga perbaikan Rich Presence di 3.1.1 tidak ikut di dalamnya. Versi ini menggabungkan keduanya. Fitur GitHub dari 3.2 tidak berubah.

## 3.2.0 (18 Desember 2026)

- Beberapa akun GitHub bisa dipakai sekaligus, dan setiap rute memilih akunnya sendiri.
- Posting push dan GitHub Actions muncul lebih cepat, biasanya dalam satu menit.
- Login GitHub dari versi lama otomatis menjadi akun pertama.

Yang terlewat: perbaikan Rich Presence dari 3.1.1 tidak terbawa. Lihat 3.2.1.

## 3.1.1 (18 Desember 2026)

Kesalahan yang diperbaiki: Rich Presence akun pribadi kedua tidak berubah saat diterapkan, atau malah muncul di akun pertama. Penyebabnya, aplikasi selalu memakai Discord pertama yang terbuka.

- Setiap akun pribadi diikat ke akun Discord-nya.
- Tulisan "diterima" hanya muncul setelah Discord benar-benar membalas.

## 3.1.0 (18 Desember 2026)

Ditambah:

- Integrasi GitHub: push, pull request, issue, Actions, rilis, dan kejadian lain diposting ke channel Discord.
- Sensor privasi untuk setiap teks yang akan diposting.
- Admin Control di panel Akun Pribadi.
- Bantuan ganti avatar dan status akun pribadi. Fitur ini dihapus lagi di 3.5.0.
- Halaman Tentang.

Diperbaiki:

- Menghapus akun pribadi yang sedang dibuka melempar tampilan ke panel BOT.
- Kartu melebar melewati tepi kanan di jendela kecil.
- Draft pesan akun sebelumnya terbawa saat berganti akun.

## 3.0.0 (18 Desember 2026)

Nama aplikasi menjadi DCDECK Control by Celes, dengan ikon dan tampilan baru.

Ditambah:

- Bahasa Indonesia dan Inggris, bisa diganti tanpa membuka ulang aplikasi.
- Admin Control: kick, ban, timeout, kelola channel dan role, sesuai role pengguna di server.
- Peredam noise dan gema untuk voice, serta tes mikrofon.
- Panduan di dalam aplikasi dan dalam bentuk PDF.

Diperbaiki:

- Suku kata pertama terpotong saat mulai bicara.
- Suara hilang tanpa pesan ketika mikrofon atau speaker dicabut.
- Suara terdengar mendam pada sebagian perangkat.
- Status berhenti di "Menyambung" ketika aplikasi sedang sibuk.
- Daftar server muncul lagi setelah bot dimatikan.
- Klik di luar jendela kecil ikut menekan tombol di belakangnya.

## 2.0.0 (17 Desember 2026)

Penulisan ulang dari versi awal, saat itu bernama Discord Remote Tools. Sebagian besar pekerjaannya memperbaiki kesalahan lama.

Koneksi:

- Bot mati setiap kali koneksi terganggu dan tidak pernah menyambung ulang. Tulisan "Reconnecting" di versi awal hanya tampilan.
- Koneksi yang mati diam-diam tidak terdeteksi.
- Bot gagal menyala bila ada intent yang belum aktif. Sekarang bot tetap tersambung dan kekurangannya disebutkan.
- Rich Presence berhenti setelah Discord ditutup.

Ping dan memori:

- Angka ping bisa tampil puluhan detik karena salah hitung.
- Pemakaian memori terus naik ketika aplikasi disembunyikan ke tray.

Tampilan:

- Kolom isian sulit dibaca di Windows mode terang.
- Daftar member dan role terlalu sempit dan tidak bisa digeser.
- Chat di voice channel tidak bisa dibuka.
- Avatar animasi tidak muncul.

Keamanan:

- Token disimpan sebagai teks biasa. Sejak versi ini dienkripsi.
- Kontrol dari HP bisa dibuka tanpa PIN. Sejak versi ini PIN wajib.

## Versi awal (sebelum 17 Desember 2026)

Berawal dari proyek bernama Discord Studio: bot, Rich Presence, dan kontrol dari HP dalam satu aplikasi. Nomor versi dan tanggal rilisnya tidak tercatat. Masalah yang ditemukan di dalamnya tercantum di bagian 2.0.0.
