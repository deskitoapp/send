# Deskito Send: frequently asked questions

## How do I send files from Android to a Windows PC without a cable?

Install Deskito Send on both, connect them to the same network, pair once with the 6-digit code, then tap Files on the phone and choose the PC.

## Does it need internet?

No. It works on local networks without internet, and files never travel over the internet.

## Is there a size limit?

No practical limit: files of several GB and whole folders are supported, and interrupted transfers resume.

## Are photos compressed?

No. Photos and videos arrive in original quality.

## How is the transfer protected?

Everything is encrypted twice (AES-256-GCM inside ChaCha20-Poly1305) with post-quantum hybrid keys (X448 + ML-KEM-1024) that are new for every connection.

## How do I prove a file was delivered?

Every delivery has a receipt signed by the receiver with the time and the SHA-256 fingerprint of each file. Save it as PDF.

## Can I share the clipboard between phone and PC?

Yes. Copy on one device and paste on the other; on Android there is also a quick-settings tile.

## What if the PC is turned off?

The file waits on the phone and is sent automatically when the PC is back on the network.

## The devices don't see each other. What can I do?

Some networks block discovery. Connect by typing the other device's address, and allow the app through the Windows firewall on private networks.

## Do files pass through the internet or Deskito servers?

No. All traffic stays strictly on your local network (LAN), encrypted end to end between paired devices.

## Do password managers stay protected?

Yes: clipboard items flagged as sensitive by the OS are never shared.

## What is inside the PDF receipt?

Sender, receiver, timestamp, file names and a verifiable cryptographic fingerprint for each file.

## Is it free?

It is free for personal and educational use. For business use, see the licensing information on deskito.app.

---

**Download Deskito Send:** [Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoSend) · [Windows](https://github.com/deskitoapp/send/releases/latest)

More: [Deskito Send on deskito.app](https://www.deskito.app/en/send) · [Privacy and permissions](privacy-and-permissions.md)
