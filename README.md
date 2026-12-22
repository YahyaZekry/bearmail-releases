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

## Testers wanted: Windows and macOS

BearMail is made by one person, on Linux and Android. The Windows and macOS versions are built automatically, but **I don't own a Windows PC or a Mac, so nobody has properly tested them yet**. If you have one, 10 minutes of your time would help a lot:

1. Install BearMail and add an account. A spare one is best.
2. Read, search and send an email.
3. Quit BearMail completely, open it again, and check that your mail is still there. This matters most from version 0.1.6 on, which encrypts your mail and keeps the key in Windows Credential Manager or the macOS Keychain.
4. **[Tell me how it went](https://github.com/YahyaZekry/bearmail-releases/issues/new?title=Test%20report%3A%20&body=System%20(for%20example%20Windows%2011%20or%20macOS%2026%2C%20Intel%20or%20Apple%20Silicon)%3A%0ABearMail%20version%20(Settings%20%E2%86%92%20About)%3A%0AWhat%20worked%3A%0AWhat%20did%20not%3A%0A)**, even if everything worked. You need a free GitHub account. Reports are public, so leave out email addresses and private mail.

When you sign in with Google, you may see "Google hasn't verified this app". That is expected for now: choose **Advanced**, then continue. You can also add Gmail as an IMAP account with an app password.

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

Your mail travels directly between your device and your mail provider. Messages, contacts and settings are stored in a local database on your device, and passwords are encrypted at rest. From version 0.1.6 on, computers encrypt the whole database. There is no BearMail account, analytics or cloud copy of your mail.

BearMail also uses a few other services:

- **Instant Gmail alerts on Android** (your choice, from 0.1.6) use a small BearMail push server and Google's push service. They handle a signal that you have new mail, never the mail itself. Choose "On this phone only" to avoid them.
- **Sender pictures** come from Gravatar and Google's site icon service.
- **Update checks** go to GitHub.
- **AI features** send text to the provider you set up, only when you use them.

The [privacy policy](https://yahyazekry.github.io/bearmail-releases/privacy.html) has the details.

## Problems or ideas

Open an [issue on this repository](https://github.com/YahyaZekry/bearmail-releases/issues) with your device, BearMail version (Settings → About) and what happened.
