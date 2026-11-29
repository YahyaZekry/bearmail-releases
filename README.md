<p align="center">
  <img src="assets/bearmail-mascot.png" alt="BearMail" width="140" height="140" />
</p>

<h1 align="center">BearMail</h1>

<p align="center">
  A private, fast email client for Linux, Windows, macOS and Android.<br />
  Your mail lives on your device. No BearMail server ever sees it.
</p>

<p align="center">
  <a href="https://github.com/YahyaZekry/bearmail-releases/releases/latest"><strong>Download the latest version</strong></a>
</p>

---

## Which file do I need?

Open the [latest release](https://github.com/YahyaZekry/bearmail-releases/releases/latest) and pick the file for your device.

| Device | File | Notes |
|---|---|---|
| **Windows 10 / 11** | `BearMail_…_x64-setup.exe` | The `.msi` is the same app for managed installs |
| **macOS** (Intel and Apple Silicon) | `BearMail_…_universal.dmg` | Drag BearMail to Applications |
| **Linux** (any distro) | `BearMail_…_amd64.AppImage` | Make it executable, then run it |
| **Debian / Ubuntu** | `BearMail_…_amd64.deb` | `sudo apt install ./BearMail_…_amd64.deb` |
| **Fedora / openSUSE** | `BearMail-…x86_64.rpm` | `sudo dnf install ./BearMail-…x86_64.rpm` |
| **Android 7+** | `BearMail_…_android_arm64.apk` | Allow installs from your browser or file manager when asked |

Ignore the `.sig`, `.tar.gz` and `latest.json` files. They are for automatic updates.

### First launch

The desktop installers are not signed with a paid certificate yet, so your system asks before opening them once:

- **Windows:** if SmartScreen says "Windows protected your PC", choose **More info → Run anyway**.
- **macOS:** right-click BearMail in Applications and choose **Open**.

From version 0.1.3 on, desktop BearMail updates itself from this page. Install 0.1.2 by hand once.

## What you get

- **Gmail, Outlook, iCloud, Fastmail and any IMAP account**, side by side or in one combined inbox
- **Instant new-mail alerts on Android** through a push connection, even when the app is closed
- **Inbox filters** for people, newsletters and unread mail, sorted on your device
- **Snooze, Done, Undo**, swipe actions and quick bulk selection
- **Tracker blocking** and remote images off until you allow them
- **Offline first**: read, search and write without a connection; changes sync when you are back
- **Calendar**, rules, smart folders, keyboard shortcuts and optional AI help with your own provider

## Privacy

BearMail talks only to your mail provider. Messages, contacts and settings are stored in a local database on your device, and passwords are encrypted at rest. There is no BearMail account, analytics or cloud copy of your mail.

## Problems or ideas

Open an [issue on this repository](https://github.com/YahyaZekry/bearmail-releases/issues) with your device, BearMail version (Settings → About) and what happened.
