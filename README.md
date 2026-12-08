# Raven Mail — Releases

Official installers for **Raven Mail**, an email and calendar client for macOS and Windows with first-class Exchange support.

## Download the latest version

👉 **[Latest release](https://github.com/hossein2436/flux-mail-releases/releases/latest)**

| Your system | Download |
|---|---|
| Mac with Apple Silicon (M1 and later) | `Raven.Mail-<version>-arm64.dmg` |
| Mac with Intel | `Raven.Mail-<version>-x64.dmg` |
| Windows 10/11, 64-bit (installer) | `Raven.Mail-<version>-win-x64-UNSIGNED.exe` |
| Windows 10/11, 64-bit (portable) | `Raven.Mail-<version>-win-x64-UNSIGNED.zip` |

Not sure which Mac you have? Apple menu → About This Mac. "Chip: Apple M…" means Apple Silicon. "Processor: Intel" means Intel.

## Installing

**Mac:** open the DMG and drag Raven Mail to Applications. The builds are not notarized, so open the app the first time with **right-click → Open → Open**.

**Windows:** run the `.exe` installer, or unzip the portable build and run `Raven Mail.exe`. SmartScreen may warn about an unknown publisher. Choose **More info → Run anyway**.

## Updates

Raven Mail checks this page from **Settings → About → Check for Updates**. It downloads the file for your system and CPU, and refuses any file whose SHA-256 checksum does not match `SHA256SUMS.txt`.

Only the latest version is kept here.

## Security

- The local mail database and cached attachments are encrypted. The key is held in the macOS Keychain, or protected with Windows DPAPI.
- Passwords and tokens never leave the system keychain.
- Verify a download yourself with `shasum -a 256 <file>` on a Mac or `certutil -hashfile <file> SHA256` on Windows, and compare against `SHA256SUMS.txt`.
