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
  A Windows app for running your Discord bots<br>
  and your account's Rich Presence from one window, or from your phone.
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Download</b></a> &nbsp;✦&nbsp;
  <a href="docs/Serenity%20Ecosystem%20Guide.pdf"><b>📖 Guide</b></a> &nbsp;✦&nbsp;
  <a href="CHANGELOG.en.md"><b>🕘 Version history</b></a> &nbsp;✦&nbsp;
  <a href="README.md"><b>🌐 Indonesia</b></a>
</p>

<p align="center"><sub>Windows 10 and 11 (64-bit) · Indonesian and English</sub></p>

<p align="center"><img src="images/home-en.png" width="860" alt="The All accounts page"></p>

<p align="center"><i>Serenity Ecosystem works alongside Discord and does not replace it.<br>You still need the Discord app for your personal account.</i></p>

> [!NOTE]
> This app used to be called DCDECK Control. Settings and tokens from older versions are picked up right away.

<p align="center">⋆ ─────── ✦ ─────── ⋆</p>

## ✦ What it does

### 🗂 For all accounts

| Feature | What it does |
|---|---|
| **All accounts** | See the status, ping, and notifications of every account and bot, and turn them on or off from one page |
| **Send as** | Choose the sender right in the chat box: the bot, or a personal account that is online |

### 🤖 With a bot

| Feature | What it does |
|---|---|
| **Chat** | Read servers, chat, and answer DMs |
| **Voice** | Join voice channels with your PC's microphone and speakers |
| **Admin** | Kick, ban, time out members, and manage channels and roles, within your own server roles |
| **Profile** | Change the bot's name, avatar, and status |
| **Automatic news** | Post GitHub and Vercel news to a channel you choose |

<p align="center"><img src="images/server-en.png" width="860" alt="The Server & Chat page"></p>

### 👤 With a personal account

| Feature | What it does |
|---|---|
| **Rich Presence** | Set the activity on your profile with images from your PC, GIFs, or a gallery, for up to three accounts at once |
| **Server chat** | Read through your bot, and send messages with your name and picture (Discord marks them APP) |

<p align="center"><img src="images/personal-en.png" width="860" alt="Rich Presence for a personal account"></p>

### 📱 From your phone

| Feature | What it does |
|---|---|
| **Android app** | Control everything from a phone on the same Wi-Fi: accounts, Rich Presence, chat, voice, Admin Control, and automatic news |
| **Notifications** | Mentions and DMs arrive as phone notifications |

<p align="center"><img src="images/phone-en.png" width="860" alt="The phone app"></p>

The PC has to be on with the app open. Bots, accounts, and tokens stay on the PC.

> [!NOTE]
> A personal account's avatar, status, and voice stay in Discord. Doing that from another app needs the account token, which Discord forbids. Serenity Ecosystem never asks for your password or personal account token.

<p align="center">⋆ ─────── ✦ ─────── ⋆</p>

## ⬇ Download and run

1. Get the latest `.exe` from the [Releases](../../releases/latest) page.
2. Save it in any folder and double-click it. There is no installer.
3. Follow the [illustrated guide (PDF)](<docs/Serenity Ecosystem Guide.pdf>). It is also in the **Guide** menu inside the app.

For your phone, get the `.apk` from the same page (Android 8.0 or later), then follow the **Phone control** chapter of the guide.

For a bot, you need to create your own in the Discord Developer Portal. **Setting up a bot** in the guide walks through it.

<details>
<summary><b>Seeing a SmartScreen warning?</b></summary>

<br>

The file is not digitally signed yet, so Windows may show a warning the first time. To check that your copy is intact, compare the result of this command with `SHA256.txt` in the same release:

```powershell
Get-FileHash .\serenity-ecosystem-4.3.0.exe
```

</details>

<p align="center">⋆ ─────── ✦ ─────── ⋆</p>

## 🔒 Data and security

| Topic | Details |
|---|---|
| **Storage** | Settings and tokens are stored on your PC and are not sent to us |
| **Rich Presence images** | Images you choose from your PC are stored on our image server so Discord can show them, without tokens or account identity. Off until you agree to it, and you can delete them at any time |
| **Encryption** | Windows encrypts tokens, the PIN, and webhook addresses, and only the same Windows account can open them |
| **Where tokens go** | Bot tokens only to Discord, GitHub tokens to GitHub, and Vercel tokens to Vercel |
| **Phone control** | Encrypted, and only inside your own network. Off until you turn it on |
| **Post content** | A title and one line of detail. Tokens, emails, and passwords found in a title are masked |

> [!WARNING]
> Masking is not perfect, so do not put secrets in pull request titles or branch names. Vercel also has no read-only tokens yet. Limit your Vercel token to one project and give it an expiry date.

<p align="center">⋆ ─────── ✦ ─────── ⋆</p>

## 💬 If something goes wrong

1. Check the last chapter of the guide.
2. If that does not help, open an [issue](../../issues).

Leave tokens and PINs out of your report.

<p align="center">⋆ ─────── ✦ ─────── ⋆</p>

<p align="center">
  <sub>
    © 2026 Serenity Creative Lab · DCDECK Control by Serenity HUB (Serenity Ecosystem). All rights reserved.<br>
    This repository holds releases and guides; the source code is not published.<br>
    Third-party library licenses are in <a href="THIRD-PARTY-NOTICES.txt">THIRD-PARTY-NOTICES.txt</a>.
  </sub>
</p>

<p align="center">
  <sub>
    Serenity Ecosystem is not an official product and is not affiliated with Discord Inc., GitHub, Inc., or Vercel Inc.<br>
    Their names and trademarks belong to their owners.
  </sub>
</p>
