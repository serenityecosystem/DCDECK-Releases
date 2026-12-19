<img src="images/icon.png" width="72" alt="DCDECK Control icon">

# DCDECK Control by Celes

[Bahasa Indonesia](README.md)

A Windows app for running your Discord bots and your account's Rich Presence from one window.

![The Server & Chat page](images/server-en.png)

DCDECK works alongside Discord and does not replace it. You still need the Discord app for your personal account.

## Download

Get the latest `.exe` from the [Releases](../../releases/latest) page, save it in any folder, and double-click it. There is no installer.

The app runs on Windows 10 and 11 (64-bit). The file is not digitally signed yet, so SmartScreen may show a warning the first time. To check that your copy is intact, compare it with `SHA256.txt` in the same release:

```powershell
Get-FileHash .\dcdeck-control-3.5.0.exe
```

## What it does

With a bot you can:

- read servers, chat, and answer DMs
- join voice channels with your PC's microphone and speakers
- kick, ban, time out members, and manage channels and roles, within your own server roles
- change the bot's name, avatar, and status
- post GitHub and Vercel news to a channel you choose

With a personal account you can:

- set Rich Presence, for up to three accounts at once
- read server chat through your bot, and send messages with your name and picture (Discord marks them APP)

![Rich Presence for a personal account](images/personal-en.png)

The interface is available in Indonesian and English.

## What it cannot do

A personal account's avatar, status, and voice stay in Discord. Doing that from another app needs the account token, which Discord forbids. DCDECK never asks for your password or personal account token.

## Getting started

The illustrated guide is in [DCDECK Control Guide (PDF)](<docs/DCDECK Control Guide.pdf>). You can also open it from the **Guide** menu inside the app.

For a bot, you need to create your own in the Discord Developer Portal and copy its token. The second chapter of the guide walks through it.

## Data and security

Settings and tokens are stored on your PC. Windows encrypts the tokens, and only the same Windows account can open them. Bot tokens are sent only to Discord, GitHub tokens to GitHub, and Vercel tokens to Vercel. We run no server that receives your data.

GitHub and Vercel posts contain a title and one line of detail. Tokens, emails, and passwords found in a title are masked before sending, but masking is not perfect. Do not put secrets in pull request titles or branch names.

Vercel does not offer read-only tokens yet. Limit your Vercel token to one project and give it an expiry date.

## If something goes wrong

Check the last chapter of the guide first. If that does not help, open an [issue](../../issues) or ask in the [Discord server](https://discord.gg/nVc4GVJu4m). Leave tokens and PINs out of your report.

Changes in each version are listed in [CHANGELOG.en.md](CHANGELOG.en.md).

## Copyright

© 2026 Celes. All rights reserved. This repository holds releases and guides; the source code is not published. Third-party library licenses are in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

DCDECK Control is not an official product and is not affiliated with Discord Inc., GitHub, Inc., or Vercel Inc. Their names and trademarks belong to their owners.
