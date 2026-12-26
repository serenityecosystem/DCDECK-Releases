# Version history

Newest first. Each version lists what was added, what was wrong, and what was fixed.

Version 3.5.0 is the first public release. Earlier versions had limited use.

## 4.3.0 (26 December 2026)

New:

- **Phone app (Android).** Control the whole app from a phone on the same Wi-Fi: All accounts with profile pictures, Rich Presence and its images, chat, voice, Admin Control, GitHub, Vercel, notifications, and Performance. Bots, accounts, and tokens stay on the PC, so the PC has to be on. The **Phone control** chapter of the guide explains how to install it.
- **Encrypted phone connection.** The first time it connects, the phone shows a code to compare with the **PC code** on the PC screen. The PIN is only sent after that.
- **Admin Control from the phone** has its own switch in Settings, to turn off only the phone's admin pages.

Changed:

- The PC only sends the part that is open on the phone, and only when it changes.

Fixed:

- Profile pictures in voice channels now also show for servers you have not opened yet.

## 4.2.1 (26 December 2026)

New:

- **Rich Presence switch.** Turn Rich Presence off and on at any time without disconnecting the account. What you last set is kept. The switch is on the **All accounts** card and in the **Profile & Presence** tab.
- **Profile picture on personal account cards.** Cards in **All accounts** now show the Discord profile picture, just like bot cards. The Rich Presence image appears small in its corner.

Fixed:

- A personal account that is turned off and on again connects right away. Before, it could get stuck at "open but not answering yet".
- When Discord is limiting new connections, the app waits for its turn and shows how long it has been waiting.
- Cards no longer show "Competing in" without a name. Bots with no activity now say so.

## 4.2.0 (25 December 2026)

New:

- **New version notice.** When there is a new release, a button appears at the bottom left and opens the download page. The app only reads the version number on GitHub, sends no data, and installs nothing by itself. You can turn it off in Settings.
- **GitHub organization repositories** can be used for auto-posting, as long as your account is a member of the organization. For private ones, the app warns you before names and titles are posted.
- **The Rich Presence preview now matches Discord.** The card is laid out the way Discord does it, GIFs move, and the timer counts from the same moment. The app tells you when something is not applied yet. Cards in **All accounts** show what Discord is showing now.
- **A new icon for All accounts.**

Changed:

- The colours are back to dark grey with a blue accent. The layout stays the same.

Fixed:

- Notification numbers are now exactly in the middle of their circle.
- Pages no longer open at the scroll position of the page before them.

## 4.1.1 (25 December 2026)

- The **Join Serenity HUB** button is now at the top right of every page, not only on the About page.

## 4.1.0 (25 December 2026)

This version makes text sharper and the app lighter. Features and page layout are the same as in 4.0.0.

Look:

- Text is drawn sharper, most of all the small text in member lists and descriptions.
- The edge of a list fades when there is more to scroll, so you can see that it continues.

Performance:

- Busy servers use less CPU.

Behind the scenes:

- The interface library is now the latest version.
- The core code is split into small parts with more tests, so later fixes are safer.

## 4.0.0 (25 December 2026)

DCDECK Control is now called **Serenity Ecosystem**, with a new look that is easier on the eyes.

Name:

- The app name, window, tray icon, and download file have changed. Your existing settings and tokens are picked up right away, so there is nothing to enter again.
- Default Rich Presence text you never changed uses the new name too. Text you wrote yourself is left alone.

Look:

- The colours are now dark grey with cream labels. Text is larger and spacing is wider.
- The **All accounts** opening page shows the status, ping, notifications, and a switch for every account and bot.
- Personal accounts and bots are in the left column, and their pages are in the tabs on top. The **+** button adds an account or bot.
- Account cards use the active Discord name once that account or bot is online.
- The left column collapses by itself in a narrow window.

Chat:

- **Send as** under the chat box chooses the sender: the bot, or a personal account that is online.

Performance:

- Fast mouse movement no longer redraws the window more often than needed, to keep CPU use down.
- If Windows gives no GPU data, the Performance page says why.

## 3.7.0 (25 December 2026)

This version makes large servers smoother and the app smaller.

Speed:

- Server & Chat no longer stutters in servers with tens of thousands of members. Member search, Admin Control, and @ mention suggestions are faster too.
- Settings are saved in the background, so the window never waits for the disk.
- The app file is smaller than in the previous version.

Fixes:

- If settings cannot be saved, the message appears right away and saving is retried automatically.
- Member search text no longer carries over to the Role tab.

Performance page:

- Shows how long the app took to open.
- Shows how fast Discord Desktop answers Rich Presence for each account.

## 3.6.0 (25 December 2026)

Personal account Rich Presence can now use images from your PC.

Rich Presence images:

- In **Profile & Presence**, under **Images**, click **Choose from PC** for the large or small image. PNG, JPG, WebP, and animated GIF are accepted.
- The image is cropped to a square, made smaller, and previewed before it is used. GIFs that are too large are made smaller or lose some frames until they fit 4 MB.
- **Gallery** has 12 ready-made images. Your own links and asset names still work.
- The upload allowance is 5 times a day for each account, refilled at midnight WIB (UTC+7). The app shows how many are left.
- Images can be deleted from the server at any time, and are deleted automatically after 30 days without use.

Privacy:

- Discord only shows images that have an internet address, so the images you choose are stored on the DCDECK image server. The feature stays off until you agree to it.
- Only that image and a random key are sent. No Discord tokens, IDs, or names. All other data stays on your PC.

## 3.5.1 (25 December 2026)

This version protects settings and tokens from being lost, tightens Phone control, and rewrites the whole guide.

Settings and tokens:

- The settings file is backed up every time the app opens. If the main file is damaged, the backup is used and Notifications tells you.
- One damaged field only resets that field, not all settings.
- A token Windows cannot open is kept. Before, it was erased the next time settings were saved.
- Webhook addresses are now encrypted too. Old addresses are encrypted automatically the first time this version opens.

Phone control:

- A new layout on the Settings page: readable address and PIN, a clear status, and a list of connected phones.
- Each phone can be disconnected. **New PIN** removes every phone at once.
- A PIN is required, with at least 6 characters. Five wrong tries block that device for 10 minutes.
- Websites open in a browser are refused.

Guide:

- All content is rewritten in Indonesian and English, with new images. New sections: Server & Chat, Phone control, and Data, backup, and security.
- The Guide page has a search box, links between sections, and buttons to the previous and next section.

Other:

- If the app closes by itself, the cause is recorded on this PC and shown the next time it opens. The record is never sent anywhere.
- Windows libraries are only loaded from the system folder.

When updating: if your old PIN is shorter than 6 characters, the app asks for a new one before a phone can connect again.

## 3.5.0 (19 December 2026)

This version tidies up the Personal Account panel. Buttons that ended up sending you to Discord anyway are gone.

Removed:

- Changing a personal account's status, custom status, and avatar. All three only copied some text or an image, and you had to finish the job in Discord.
- The **Join voice** button in the Personal Account panel. It brought in the bot rather than your own account, which was confusing.
- The GitHub and Vercel menus in the Personal Account panel. Automatic posts now go through a bot only.
- The **Website link** field on Vercel routes.

Changed:

- GitHub and Vercel post titles are plain text and cannot be clicked. Repository and website addresses are no longer sent.
- The affected parts of the in-app guide and PDF were rewritten, with new pictures.

When updating: GitHub and Vercel routes created in the Personal Account panel are deleted and not moved to a bot. Avatar images the app once prepared are also cleared from the data folder.

## 3.4.1 (19 December 2026)

What was wrong in 3.4.0 and earlier: a GitHub account's repository list also showed repositories of other accounts it collaborates on, so a repository could end up under the wrong account.

- Each account can only choose its own repositories.
- Changing the account on a route clears the previous account's repository.
- A repository of another account typed by hand is refused, with a note naming the right account.
- Old routes under the wrong account move to the owner's account if it is connected.

Limitation: repositories owned by an organisation cannot be used.

## 3.4.0 (19 December 2026)

Added automatic posts from Vercel to Discord: build started, succeeded, failed, or canceled, for production and preview.

- The Vercel token is stored encrypted on the PC, and the app only reads deployment status.
- Deployments that finish while the app is closed are posted once when it opens again.
- Sidebar spacing is tighter, because the new menu pushed the bottom out of view in small windows.

## 3.3.0 (18 December 2026)

What was fixed: Account 2's Rich Presence was reported as accepted while the Discord profile stayed the same. The fixes in 3.1.1 and 3.2.1 had not covered every cause.

- Accounts 1, 2, and 3 are paired with Discord Stable, Canary, and PTB. The pairs can be swapped.
- **RPC** and **Profile** are now separate statuses. The app used to say "active" even when the profile had not changed.
- Fields that Discord would reject are caught before sending, with the reason.
- Clicking **Apply** many times no longer loses the last update.
- **Turn off** responds right away. It could take up to 10 seconds before.
- The "Since applied" timer no longer jumps back after Discord is reopened.

## 3.2.1 (18 December 2026)

Version 3.2 was developed separately from 3.1.1, so it was missing the Rich Presence fix from 3.1.1. This version combines the two. The GitHub features from 3.2 are unchanged.

## 3.2.0 (18 December 2026)

- Several GitHub accounts can be used at once, and each route picks its own.
- Push and GitHub Actions posts appear sooner, usually within a minute.
- A GitHub sign-in from an older version becomes the first account.

What was missed: the Rich Presence fix from 3.1.1 was left out. See 3.2.1.

## 3.1.1 (18 December 2026)

What was fixed: the second personal account's Rich Presence did not change, or showed up on the first account. The app always used the first Discord it found open.

- Each personal account is tied to its own Discord account.
- "Accepted" only appears after Discord has actually replied.

## 3.1.0 (18 December 2026)

Added:

- GitHub integration: pushes, pull requests, issues, Actions, releases, and other events posted to a Discord channel.
- Privacy masking for all text that is about to be posted.
- Admin Control in the Personal Account panel.
- Help with changing a personal account's avatar and status. This was removed in 3.5.0.
- The About page.

Fixed:

- Deleting the personal account you had open threw you back to the BOT panel.
- Cards ran past the right edge in small windows.
- A message draft from the previous account carried over when switching accounts.

## 3.0.0 (18 December 2026)

The app became DCDECK Control by Celes, with a new icon and look.

Added:

- Indonesian and English, switchable without restarting.
- Admin Control: kick, ban, time out, and manage channels and roles, based on your server roles.
- Noise and echo reduction for voice, plus a microphone test.
- A guide inside the app and as a PDF.

Fixed:

- The first syllable was cut off when you started talking.
- Sound vanished without a message when a microphone or speaker was unplugged.
- Voice sounded muffled on some devices.
- The status got stuck on "Connecting" when the app was busy.
- The server list came back after a bot was turned off.
- Clicking outside a popup also pressed the button behind it.

## 2.0.0 (17 December 2026)

A rewrite of the original app, then called Discord Remote Tools. Most of the work went into fixing old mistakes.

Connection:

- Bots went down whenever the connection was interrupted and never came back. The "Reconnecting" label in the original was only for show.
- Connections that died silently were not noticed.
- A bot would not start if an intent was off. Now it stays connected and tells you what is missing.
- Rich Presence stopped after Discord was closed.

Ping and memory:

- Ping could show tens of seconds because of a calculation mistake.
- Memory use kept rising while the app was hidden in the tray.

Interface:

- Input fields were hard to read in Windows light mode.
- The member and role list was too narrow and could not be resized.
- Chat in voice channels could not be opened.
- Animated avatars did not show.

Security:

- Tokens were stored as plain text. They have been encrypted since this version.
- Phone control could be opened without a PIN. A PIN has been required since this version.

## Original version (before 17 December 2026)

It started as a project called Discord Studio, with bots, Rich Presence, and phone control in one app. Its version numbers and release dates were not recorded. The problems found in it are listed under 2.0.0.
