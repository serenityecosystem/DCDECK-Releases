<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo/dcdeck-dark.gif">
    <img src="images/logo/dcdeck-light.gif" width="120" height="120" alt="Serenity Ecosystem">
  </picture>
  &nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo/hs-dark.gif">
    <img src="images/logo/hs-light.gif" width="120" height="120" alt="Logo hs">
  </picture>
  &nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo/orbit-dark.gif">
    <img src="images/logo/orbit-light.gif" width="120" height="120" alt="Logo orbit">
  </picture>
  &nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo/serenity-dark.gif">
    <img src="images/logo/serenity-light.gif" width="120" height="120" alt="Logo Serenity">
  </picture>
</p>

<h1 align="center">Serenity Ecosystem</h1>

<p align="center">
  Aplikasi Windows untuk mengelola bot Discord<br>
  dan Rich Presence akun Anda dari satu jendela, juga dari HP.
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Unduh</b></a> &nbsp;✦&nbsp;
  <a href="docs/Panduan%20Serenity%20Ecosystem.pdf"><b>📖 Panduan</b></a> &nbsp;✦&nbsp;
  <a href="CHANGELOG.md"><b>🕘 Riwayat versi</b></a> &nbsp;✦&nbsp;
  <a href="README.en.md"><b>🌐 English</b></a>
</p>

<p align="center"><sub>Windows 10 dan 11 (64-bit) · Indonesia dan Inggris</sub></p>

<p align="center"><img src="images/home-id.png" width="860" alt="Halaman Semua akun"></p>

<p align="center"><i>Serenity Ecosystem dipakai berdampingan dengan Discord, bukan menggantikannya.<br>Anda tetap butuh aplikasi Discord untuk memakai akun pribadi.</i></p>

> [!NOTE]
> Aplikasi ini sebelumnya bernama DCDECK Control. Pengaturan dan token dari versi lama langsung terbaca.

<p align="center">⋆ ─────── ✦ ─────── ⋆</p>

## ✦ Yang bisa dilakukan

### 🗂 Untuk semua akun

| Fitur | Kegunaan |
|---|---|
| **Semua akun** | Melihat status, ping, dan notifikasi tiap akun dan bot, lalu menyalakan atau mematikannya dari satu halaman |
| **Kirim sebagai** | Memilih nama pengirim langsung di kotak chat: bot, atau akun pribadi yang online |

### 🤖 Dengan bot

| Fitur | Kegunaan |
|---|---|
| **Chat** | Membaca server, mengobrol, dan membalas DM |
| **Voice** | Masuk voice channel memakai mikrofon dan speaker PC |
| **Admin** | Kick, ban, timeout, serta mengatur channel dan role sesuai role Anda di server |
| **Profil** | Mengganti nama, avatar, dan status bot |
| **Kabar otomatis** | Memposting kabar dari GitHub dan Vercel ke channel pilihan |

<p align="center"><img src="images/server-id.png" width="860" alt="Halaman Server & Chat"></p>

### 👤 Dengan akun pribadi

| Fitur | Kegunaan |
|---|---|
| **Rich Presence** | Mengatur aktivitas di profil dengan gambar dari PC, GIF, atau galeri, sampai tiga akun sekaligus |
| **Chat server** | Membaca lewat bot Anda, dan mengirim pesan dengan nama serta foto Anda (Discord menandainya APP) |

<p align="center"><img src="images/personal-id.png" width="860" alt="Rich Presence akun pribadi"></p>

### 📱 Dari HP

| Fitur | Kegunaan |
|---|---|
| **Aplikasi Android** | Mengendalikan semuanya dari HP di Wi-Fi yang sama: akun, Rich Presence, chat, voice, Admin Control, dan kabar otomatis |
| **Notifikasi** | Mention dan DM masuk sebagai notifikasi HP |

<p align="center"><img src="images/phone-id.png" width="860" alt="Aplikasi HP"></p>

PC harus menyala dengan aplikasinya terbuka. Bot, akun, dan token tetap di PC.

> [!NOTE]
> Avatar, status, dan voice akun pribadi tetap diatur di Discord. Melakukannya dari aplikasi lain butuh token akun, dan Discord melarangnya. Serenity Ecosystem tidak pernah meminta kata sandi atau token akun pribadi Anda.

<p align="center">⋆ ─────── ✦ ─────── ⋆</p>

## ⬇ Unduh dan pasang

1. Ambil berkas `.exe` terbaru dari halaman [Releases](../../releases/latest).
2. Simpan di folder mana saja, lalu klik dua kali. Tidak ada installer.
3. Ikuti [panduan bergambar (PDF)](<docs/Panduan Serenity Ecosystem.pdf>). Isinya juga ada di menu **Panduan** di dalam aplikasi.

Untuk HP, ambil berkas `.apk` di halaman yang sama (Android 8.0 atau lebih baru), lalu ikuti bab **Kontrol dari HP** pada panduan.

Untuk bot, Anda perlu membuat bot sendiri di Discord Developer Portal. Langkahnya ada di bagian **Menyiapkan bot** pada panduan.

<details>
<summary><b>Muncul peringatan SmartScreen?</b></summary>

<br>

Berkasnya belum ditandatangani secara digital, jadi Windows bisa menampilkan peringatan saat pertama dibuka. Untuk memastikan berkasnya utuh, cocokkan hasil perintah ini dengan isi `SHA256.txt` di rilis yang sama:

```powershell
Get-FileHash .\serenity-ecosystem-4.3.0.exe
```

</details>

<p align="center">⋆ ─────── ✦ ─────── ⋆</p>

## 🔒 Data dan keamanan

| Hal | Penjelasan |
|---|---|
| **Penyimpanan** | Pengaturan dan token disimpan di PC Anda dan tidak dikirim ke kami |
| **Gambar Rich Presence** | Gambar yang Anda pilih dari PC disimpan di server gambar kami supaya Discord bisa menampilkannya, tanpa token atau identitas akun. Mati sampai Anda menyetujuinya, dan bisa dihapus kapan saja |
| **Enkripsi** | Token, PIN, dan alamat webhook dienkripsi oleh Windows dan hanya bisa dibuka lewat akun Windows yang sama |
| **Tujuan token** | Token bot hanya dikirim ke Discord, token GitHub ke GitHub, dan token Vercel ke Vercel |
| **Kontrol dari HP** | Terenkripsi dan hanya di jaringan Anda sendiri. Mati sampai Anda menyalakannya |
| **Isi posting** | Hanya judul dan satu baris keterangan. Token, email, dan kata sandi yang terbaca di judul disensor |

> [!WARNING]
> Sensor tidak sempurna, jadi jangan menulis rahasia di judul pull request atau nama branch. Vercel juga belum menyediakan token khusus baca. Batasi token Vercel ke satu proyek dan beri tanggal kedaluwarsa.

<p align="center">⋆ ─────── ✦ ─────── ⋆</p>

## 💬 Bila ada masalah

1. Cek bab terakhir panduan.
2. Bila belum selesai, buka [Issues](../../issues).

Jangan menyertakan token atau PIN di laporan Anda.

<p align="center">⋆ ─────── ✦ ─────── ⋆</p>

<p align="center">
  <sub>
    © 2026 Serenity Creative Lab · DCDECK Control by Serenity HUB (Serenity Ecosystem). Semua hak dilindungi.<br>
    Repo ini berisi rilis dan panduan; kode sumbernya tidak dibuka.<br>
    Lisensi pustaka pihak ketiga ada di <a href="THIRD-PARTY-NOTICES.txt">THIRD-PARTY-NOTICES.txt</a>.
  </sub>
</p>

<p align="center">
  <sub>
    Serenity Ecosystem bukan produk resmi dan tidak berafiliasi dengan Discord Inc., GitHub, Inc., maupun Vercel Inc.<br>
    Nama dan merek dagangnya milik pemilik masing-masing.
  </sub>
</p>
