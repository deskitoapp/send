<p align="center"><img src="assets/icon.png" width="96" alt="Deskito Send icon"></p>

<h1 align="center">Deskito Send</h1>

<p align="center"><strong>Move files and notes between phone and PC — no cables, no cloud.</strong><br>
Fast offline WiFi & LAN file transfer, photos & clipboard: Android to PC.<br>
<em>Relax, we've got this.</em></p>

<p align="center">
<a href="#download">Download</a> ·
<a href="docs/guides/README.md">Guides</a> ·
<a href="docs/faq.md">FAQ</a> ·
<a href="#privacy">Privacy</a> ·
<a href="https://www.deskito.app/en/send">Website</a> ·
<a href="https://github.com/deskitoapp">More Deskito apps</a>
</p>

<p align="center"><img src="assets/feature-graphic-1024x500.png" width="720" alt="Deskito Send"></p>

<p align="center">
<img src="assets/01-home.png" width="200" alt="Deskito Send screenshot">
<img src="assets/02-pair.png" width="200" alt="Deskito Send screenshot">
<img src="assets/03-progress.png" width="200" alt="Deskito Send screenshot">
<img src="assets/04-inbox.png" width="200" alt="Deskito Send screenshot">
</p>

## Download

| Platform | How |
| :--- | :--- |
| **Android** | [Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoSend) |
| **Windows 10/11 (x64)** | [Download the installer](https://github.com/deskitoapp/send/releases/latest/download/DeskitoSend-windows-x64.msi) (recommended: for your user only, no administrator rights, Start menu entry) · [Portable ZIP](https://github.com/deskitoapp/send/releases/latest/download/DeskitoSend-windows-x64-portable.zip) — unzip anywhere and run `Deskito Send.exe`. All versions and checksums: [Releases](https://github.com/deskitoapp/send/releases) |

Updating on Windows: run the new installer over the old one (or replace the folder of the portable ZIP). Your data lives in your user profile, not in the app folder, and stays when you update or uninstall. The Windows build is not code-signed yet: Windows may warn about an unknown publisher on first launch; compare the file with `SHA256SUMS` on the release page.

## What it does

Deskito Send moves files, photos and text between your phone and your PC, on your home or office network. Copy here, paste there. No account, no cloud, no ads. It all stays here.

The file for the colleague next door no longer goes through USB sticks, oversized emails or chat apps: it goes straight from one device to the other, at network speed.

### How IT works

- Open Deskito Send on your phone and on your PC (Windows), on the same network: they find each other.
- The first time, compare a 6-digit code on both screens. Done: from now on they know each other for good.
- Tap Files, Photos or Text. Or, from any app, Share → Deskito Send.

### What you can send

- Files of any type and size, even several GB, and whole folders from the PC.
- Photos and videos in original quality, never compressed.
- Text and links: they arrive already copied to the clipboard. Links, phone numbers and emails open with a tap.
- A note with your files ("Final version, please sign by noon").
- To several colleagues at once.

### Nothing gets lost

- If the network drops, I resume where I left off.
- If the PC is off, the file waits and leaves by itself as soon as it is back.
- Every file is checked on arrival: if it is not identical to the original, I tell you.

### Proof IT arrived

- Every delivery has a receipt signed by the receiver: who, what, when and the fingerprint of every file.
- Save it as PDF, or save the register of all deliveries. Handy for engineering, legal and admin offices.

### Made for work

- Shared clipboard between your devices: copy on the PC, paste on the phone.
- "Send clipboard" quick-settings tile and a home-screen widget.
- Trusted colleagues: receive their files without confirming; for everyone else, you decide.
- Do not disturb: whoever sends you something waits until you resume.
- Works on networks without internet. Where devices do not see each other, connect them by address.

### IT all stays here

- Files go from one device to the other on your network: never through the internet or any server, ours or anyone else's.
- No account, no ads, no data collected, no analytics.
- Everything travels encrypted twice (AES-256-GCM inside ChaCha20-Poly1305) with post-quantum hybrid keys (X448 + ML-KEM-1024), new for every connection. Receipts are signed with Ed448 and carry the SHA-256 fingerprint of every file.
- The app's data on the phone is encrypted with a key protected by the system (Android Keystore).

Part of the Deskito family: simple apps that work offline, with no account. Privacy: https://deskito.app/en/privacy/send

## Guides

- [How to share clipboard text and links between PC and Android on LAN with a delivery receipt](docs/guides/en/share-clipboard-text-links-between-pc-android-on.md)
- [How to transfer large files, photos and folders between phone and PC on your local network without cloud](docs/guides/en/transfer-large-files-photos-folders-between-phone-pc.md)

All guides and languages: [docs/guides](docs/guides/README.md) · [FAQ](docs/faq.md)

**Other languages:** [de-DE](docs/i18n/README.de-DE.md) · [es-ES](docs/i18n/README.es-ES.md) · [fr-FR](docs/i18n/README.fr-FR.md) · [id](docs/i18n/README.id.md) · [it-IT](docs/i18n/README.it-IT.md) · [nl-NL](docs/i18n/README.nl-NL.md) · [pl-PL](docs/i18n/README.pl-PL.md) · [pt-BR](docs/i18n/README.pt-BR.md) · [tr-TR](docs/i18n/README.tr-TR.md)

## Privacy

- Works offline. No account, no ads, no tracking, no analytics.
- Your files stay on your device, or travel only over your own local network when you send them.
- Privacy policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy) · Terms: [www.deskito.app/en/terms](https://www.deskito.app/en/terms)

## About

Deskito Send is part of [Deskito](https://www.deskito.app/en), a family of offline-first apps for Android and Windows. Source code is not public; this repository hosts the Windows releases, documentation and changelog.

Questions: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com) · Website: [www.deskito.app/en/send](https://www.deskito.app/en/send)
