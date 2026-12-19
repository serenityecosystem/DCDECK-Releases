<img src="images/icon.png" width="72" alt="Ikon DCDECK Control">

# DCDECK Control by Celes

[English](README.en.md)

Aplikasi Windows untuk mengelola bot Discord dan Rich Presence akun Anda dari satu jendela.

![Halaman Server & Chat](images/server-id.png)

DCDECK dipakai berdampingan dengan Discord, bukan menggantikannya. Anda tetap butuh aplikasi Discord untuk memakai akun pribadi.

## Unduh

Ambil `.exe` terbaru dari halaman [Releases](../../releases/latest), simpan di folder mana saja, lalu klik dua kali. Tidak ada installer.

Aplikasi berjalan di Windows 10 dan 11 (64-bit). Berkasnya belum ditandatangani secara digital, jadi SmartScreen bisa menampilkan peringatan saat pertama dibuka. Untuk memastikan berkasnya utuh, cocokkan dengan isi `SHA256.txt` di rilis yang sama:

```powershell
Get-FileHash .\dcdeck-control-3.5.0.exe
```

## Yang bisa dilakukan

Dengan bot:

- membaca server, mengobrol, dan membalas DM
- masuk voice channel memakai mikrofon dan speaker PC
- kick, ban, timeout, serta mengatur channel dan role sesuai role Anda di server
- mengganti nama, avatar, dan status bot
- memposting kabar dari GitHub dan Vercel ke channel pilihan

Dengan akun pribadi:

- mengatur Rich Presence, sampai tiga akun sekaligus
- membaca chat server lewat bot Anda, dan mengirim pesan dengan nama serta foto Anda (Discord menandainya APP)

![Rich Presence akun pribadi](images/personal-id.png)

Tampilannya tersedia dalam bahasa Indonesia dan Inggris.

## Yang tidak bisa dilakukan

Avatar, status, dan voice akun pribadi tetap diatur di Discord. Melakukannya dari aplikasi lain butuh token akun, dan Discord melarangnya. DCDECK tidak pernah meminta kata sandi atau token akun pribadi Anda.

## Mulai memakai

Panduan bergambar ada di [Panduan DCDECK Control (PDF)](<docs/Panduan DCDECK Control.pdf>). Isinya juga bisa dibuka dari menu **Panduan** di dalam aplikasi.

Untuk bot, Anda perlu membuat bot sendiri di Discord Developer Portal dan menyalin tokennya. Langkahnya ada di bab kedua panduan.

## Data dan keamanan

Pengaturan dan token disimpan di PC Anda. Token dienkripsi oleh Windows dan hanya bisa dibuka lewat akun Windows yang sama. Token bot hanya dikirim ke Discord, token GitHub ke GitHub, dan token Vercel ke Vercel. Kami tidak punya server yang menerima data Anda.

Posting GitHub dan Vercel hanya berisi judul dan satu baris keterangan. Token, email, dan kata sandi yang terbaca di judul disensor sebelum dikirim, tetapi sensor tidak sempurna. Jangan menulis rahasia di judul pull request atau nama branch.

Vercel belum menyediakan token khusus baca. Batasi token Vercel ke satu proyek dan beri tanggal kedaluwarsa.

## Bila ada masalah

Cek bab terakhir panduan lebih dulu. Bila belum selesai, buka halaman [Issues](../../issues) atau tanya di [server Discord](https://discord.gg/nVc4GVJu4m). Jangan menyertakan token atau PIN di laporan Anda.

Perubahan di setiap versi ada di [CHANGELOG.md](CHANGELOG.md).

## Hak cipta

© 2026 Celes. Semua hak dilindungi. Repo ini berisi rilis dan panduan; kode sumbernya tidak dibuka. Lisensi pustaka pihak ketiga ada di [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

DCDECK Control bukan produk resmi dan tidak berafiliasi dengan Discord Inc., GitHub, Inc., maupun Vercel Inc. Nama dan merek dagangnya milik pemilik masing-masing.
