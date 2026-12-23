# Deskito Send: privacy and permissions

Deskito apps work on your device. There is no Deskito account, no advertising, no tracking and no analytics, and no usage data is collected. This page lists exactly what the app can access and why.

## Network

Transfers go directly between your devices on the local network. Nothing passes through the internet or any server, Deskito's or anyone else's.

```mermaid
flowchart LR
  phone["Send on Android"] <-->|"end-to-end encrypted<br/>local network"| pc["Send on Windows"]
  pc --> receipt[("Signed receipt<br/>SHA-256 of every file")]
  phone -.-x|"never via internet"| net(("Internet"))
```

## Android permissions

| Permission | Why |
| :--- | :--- |
| **INTERNET, ACCESS_NETWORK_STATE, ACCESS_WIFI_STATE** | To open connections to your other devices on the local network. |
| **CHANGE_WIFI_MULTICAST_STATE** | To discover your devices on the network. |
| **FOREGROUND_SERVICE, FOREGROUND_SERVICE_CONNECTED_DEVICE** | To keep a transfer running with a visible notification. |
| **POST_NOTIFICATIONS** | To show incoming files and transfer progress. |
| **BIND_QUICK_SETTINGS_TILE** | For the "Send clipboard" tile. |

You can check them on your phone in **Settings → Apps → Deskito Send → Permissions**, or in the "About this app" section of the Google Play listing.

## Where your data is stored

- **Android:** in the app's private storage, readable only by the app.
- **Windows:** `%APPDATA%\Deskito Send`. The program itself is installed separately, so updating or uninstalling keeps your data. Delete this folder to reset the app.
- **Stored as:** On the device. App data on Android is encrypted with a key protected by Android Keystore.

## What is never collected

- No account, e-mail or phone number.
- No analytics, crash reporting or advertising identifiers.
- No contacts, location or call logs.

Full policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy). Questions: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com).
