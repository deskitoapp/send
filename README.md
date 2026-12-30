<p align="center"><img src="assets/icon.png" width="112" alt="Deskito Send icon"></p>

<h1 align="center">Deskito Send</h1>

<p align="center"><strong>Send files, photos, text and the clipboard between phone and PC on your own network, with no cloud.</strong><br>
<em>Relax, we've got this.</em></p>

<p align="center">
<a href="https://github.com/deskitoapp/send/releases/latest"><img alt="Latest Windows release" src="https://img.shields.io/github/v/release/deskitoapp/send?label=windows&color=F26B3A"></a>
<img alt="Android and Windows" src="https://img.shields.io/badge/platforms-Android%20%7C%20Windows-444">
<img alt="Works offline" src="https://img.shields.io/badge/works-offline-2e7d32">
<img alt="No account" src="https://img.shields.io/badge/account-not%20needed-2e7d32">
<img alt="Free for personal use" src="https://img.shields.io/badge/personal%20use-free-1565c0">
</p>

<p align="center">
<a href="#download"><b>Download</b></a> ·
<a href="#features">Features</a> ·
<a href="docs/guides/README.md">Guides</a> ·
<a href="docs/faq.md">FAQ</a> ·
<a href="docs/privacy-and-permissions.md">Privacy</a> ·
<a href="https://www.deskito.app/en/send">Website</a>
</p>

<p align="center"><img src="assets/windows.png" width="420" alt="Deskito Send running on Windows"></p>

Deskito Send moves files, photos and text between Android phones and Windows PCs on the same home or office network. Devices find each other, pair once with a 6-digit code, and transfer at network speed: no USB stick, no oversized email, no chat app, no account. Every delivery comes with a signed receipt.

## At a glance

| Topic | Details |
| :--- | :--- |
| **Platforms** | Android (Google Play) · Windows 10/11 x64 (installer or portable ZIP) |
| **Account** | Not needed. No sign-up, no ads, no tracking, no analytics. |
| **Network** | Local network only. Files go directly from one device to the other, never through the internet. |
| **Your data** | On the device. App data on Android is encrypted with a key protected by Android Keystore. |
| **Languages** | English and Italian |
| **Price** | Free for personal, educational and non-commercial use |

## Who it's for

- Office workers moving files between phone and PC every day
- Engineering, legal and admin offices that need proof of delivery
- Teams on networks without internet access
- Anyone who wants a shared clipboard between phone and PC

## Download

| Platform | Get it |
| :--- | :--- |
| **Windows 10/11 (x64)** | [**Installer (.msi)**](https://github.com/deskitoapp/send/releases/latest/download/DeskitoSend-windows-x64.msi) — recommended. Installs for your user only, no administrator rights, Start menu entry. |
| | [Portable ZIP](https://github.com/deskitoapp/send/releases/latest/download/DeskitoSend-windows-x64-portable.zip) — unzip anywhere and run `Deskito Send.exe`. |
| **winget** | `winget install Deskito.Send` — available once the package is approved in the winget catalog. |
| **Android** | [Get it on Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoSend) |

All versions, release notes and `SHA256SUMS`: [Releases](https://github.com/deskitoapp/send/releases). **Updating:** run the new installer over the old one, or replace the portable folder; your data lives in your user profile and is kept. **First launch:** the Windows build is not code-signed yet, so Windows may show an "unknown publisher" warning; compare the file's SHA-256 with `SHA256SUMS` on the release page.

<p align="center">
<img src="assets/01-home.png" width="190" alt="Deskito Send on Android: home">
<img src="assets/02-pair.png" width="190" alt="Deskito Send on Android: pair">
<img src="assets/03-progress.png" width="190" alt="Deskito Send on Android: progress">
<img src="assets/04-inbox.png" width="190" alt="Deskito Send on Android: inbox">
</p>

<a id="features"></a>

## Features

### How it works

- Open the app on phone and PC on the same network: they find each other.
- The first time, compare a 6-digit code on both screens. From then on, they trust each other.
- Tap Files, Photos or Text, or use Share → Deskito Send from any app.

### What you can send

- Files of any type and size, including several GB, and whole folders from the PC.
- Photos and videos in original quality.
- Text and links, which arrive already copied to the clipboard.
- A note with your files, and to several colleagues at once.

### Nothing gets lost

- Interrupted transfers resume where they stopped.
- If the PC is off, the file waits and leaves when it is back.
- Every file is checked on arrival against the original.

### Proof of delivery

- Each delivery has a receipt signed by the receiver: who, what, when and the fingerprint of every file.
- Save a receipt or the whole delivery register as PDF.

### Made for work

- Shared clipboard: copy on the PC, paste on the phone.
- Quick-settings tile and home-screen widget on Android.
- Trusted colleagues send without confirmation; everyone else asks first. Do-not-disturb mode.
- Works on networks without internet; connect by address where devices cannot see each other.

## How your data moves

```mermaid
flowchart LR
  phone["Send on Android"] <-->|"end-to-end encrypted<br/>local network"| pc["Send on Windows"]
  pc --> receipt[("Signed receipt<br/>SHA-256 of every file")]
  phone -.-x|"never via internet"| net(("Internet"))
```

Transfers go directly between your devices on the local network. Nothing passes through the internet or any server, Deskito's or anyone else's.

## Technical details

| Item | Specification |
| :--- | :--- |
| **Encryption** | AES-256-GCM inside ChaCha20-Poly1305, hybrid X448 + ML-KEM-1024 keys, new for every connection |
| **Receipts** | Ed448 signatures, SHA-256 fingerprint of every file |
| **Discovery** | Local network discovery, or connect by address |
| **Platforms** | Android ⇄ Windows, Windows ⇄ Windows, Android ⇄ Android |

## On Windows

- The Windows app sends and receives files, folders, photos, text and the clipboard.
- Windows may ask to allow the app through the firewall: allow it on private networks.
- Data folder: `%APPDATA%\Deskito Send`. Back it up to keep your work; it is not removed when you update or uninstall.

## Guides

- [How to share clipboard text and links between PC and Android on LAN with a delivery receipt](docs/guides/en/share-clipboard-text-links-between-pc-android-on.md)
- [How to transfer large files, photos and folders between phone and PC on your local network without cloud](docs/guides/en/transfer-large-files-photos-folders-between-phone-pc.md)

More languages: [docs/guides](docs/guides/README.md)

## Frequently asked questions

<details><summary><b>How do I send files from Android to a Windows PC without a cable?</b></summary>

Install Deskito Send on both, connect them to the same network, pair once with the 6-digit code, then tap Files on the phone and choose the PC.

</details>

<details><summary><b>Does it need internet?</b></summary>

No. It works on local networks without internet, and files never travel over the internet.

</details>

<details><summary><b>Is there a size limit?</b></summary>

No practical limit: files of several GB and whole folders are supported, and interrupted transfers resume.

</details>

<details><summary><b>Are photos compressed?</b></summary>

No. Photos and videos arrive in original quality.

</details>

<details><summary><b>How is the transfer protected?</b></summary>

Everything is encrypted twice (AES-256-GCM inside ChaCha20-Poly1305) with post-quantum hybrid keys (X448 + ML-KEM-1024) that are new for every connection.

</details>

All 13 answers: [docs/faq.md](docs/faq.md)

**This page in other languages:** [de-DE](docs/i18n/README.de-DE.md) · [es-ES](docs/i18n/README.es-ES.md) · [fr-FR](docs/i18n/README.fr-FR.md) · [id](docs/i18n/README.id.md) · [it-IT](docs/i18n/README.it-IT.md) · [nl-NL](docs/i18n/README.nl-NL.md) · [pl-PL](docs/i18n/README.pl-PL.md) · [pt-BR](docs/i18n/README.pt-BR.md) · [tr-TR](docs/i18n/README.tr-TR.md)

## License and support

- Free for personal, educational and non-commercial use. Business use requires a commercial license: see [LICENSE.md](LICENSE.md), the [terms](https://www.deskito.app/en/terms) or write to [licenze@deskito.app](mailto:licenze@deskito.app).
- Privacy policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy) · details for this app: [privacy and permissions](docs/privacy-and-permissions.md).
- Questions and feedback: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com).
- Source code is not public. This repository hosts the Windows releases, documentation and changelog.

## More Deskito apps

| App | What it does |
| :--- | :--- |
| [Deskito Factory](https://github.com/deskitoapp/factory) | Read machine and PLC tags from your phone — no heavy vendor suites. |
| [Deskito Flow](https://github.com/deskitoapp/flow) | Plan a real project with Gantt and deadlines without a steep course. |
| [Deskito Notes](https://github.com/deskitoapp/notes) | Do the inspection and hand over the PDF report before leaving. |
| [Deskito Print](https://github.com/deskitoapp/print) | Print labels, barcodes and packing forms right from the warehouse. |
| [Deskito Diff](https://github.com/deskitoapp/diff) | Return to the exact spot and see what changed between two photos. |
| [Deskito Space](https://github.com/deskitoapp/space) | Walk through a room and get a 2D floor plan and a 360° tour in one file. |
| [Deskito Measure](https://github.com/deskitoapp/measure) | Count and measure parts in seconds from a single photo. |
| [Deskito Pulse](https://github.com/deskitoapp/pulse) | Hear if a machine is unhealthy with your phone — before it breaks. |
| [Deskito Meeting](https://github.com/deskitoapp/meeting) | Real-time meeting minutes, offline and without recording. Nothing leaves the device. |
| [Deskito MQTT](https://github.com/deskitoapp/mqtt) | Local MQTT broker, live topic inspector, bridge and IoT dashboards offline. |
| [Deskito Expenses](https://github.com/deskitoapp/expenses) | Offline expense reports: receipts, mileage and trips ready in PDF and XLSX. |
| [Deskito Net](https://github.com/deskitoapp/net) | Your network explained on a live map: devices, open ports and checks offline. |

<p align="center"><sub>Deskito Send is part of <a href="https://www.deskito.app/en">Deskito</a>: simple apps for field and office work that run on your device, with no account and no cloud.</sub></p>
