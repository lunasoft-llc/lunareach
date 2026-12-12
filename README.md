<div align="center">

<img src="lunareach-mark.svg" alt="LunaReach mark" width="120" />

# LunaReach

**Remote support for Windows: see and control another computer, move files and reach devices behind it, only with the permission of the person at that computer.**

[![Latest release](https://img.shields.io/github/v/release/lunasoft-llc/lunareach?style=for-the-badge&label=release&color=3159C9)](https://github.com/lunasoft-llc/lunareach/releases/latest)
[![Windows 10 | 11](https://img.shields.io/badge/Windows%2010%20%7C%2011-x64-555?style=for-the-badge)](https://github.com/lunasoft-llc/lunareach/releases/latest)

[**Download**](https://github.com/lunasoft-llc/lunareach/releases/latest) · [Features](#features) · [Free and Pro](#free-and-pro) · [User guide](user-guide/en.md) · [Azərbaycan dilində](user-guide/az.md) · [LUNASOFT.AZ](https://lunasoft.az/en/products/lunareach)

</div>

---

## Why LunaReach

Helping someone with their computer should not mean handing a stranger the keys. In LunaReach the person being helped approves every connection on their own screen, sees which permissions are asked for, compares a verification code with the helper and can stop control, files or the tunnel at any moment. Everything between the two computers is encrypted end to end; the relay that connects them sees only who talks to whom and how much.

- **Remote screen and control** with monitor selection, full screen, fit, 1:1 and zoom.
- **Files and clipboard**: copy a file or folder on one computer and paste it on the other.
- **TCP tunnel** to one device behind the remote computer (a PLC, a panel, a web interface), fixed by the person being helped.
- **Unattended access** with a password to computers you look after, limited to the IDs you name.
- **QuickSupport**: a portable copy for the person being helped that keeps nothing on the computer.
- **Chat**, special keys, typing across keyboard layouts, several sessions at once.

## Features

| | |
|---|---|
| Consent | Every connection approved on the remote screen; separate permissions for control, files and clipboard, TCP tunnel and direct video; six-digit verification code against a substituted key |
| Security | P-256 ECDH and ECDSA identities, AES-256-GCM, pinned keys after first approval, SPAKE2+ password sign-in, lockout after wrong passwords, block and report a caller |
| Sessions | 15 minutes to 8 hours, extendable by the host; the host can stop any permission or the whole session, Ctrl+Alt+End ends it at once |
| Video | DXGI capture, JPEG or hardware H.264, up to 60 frames per second, original size up to 4K, direct WebRTC video when the network allows it |
| Unattended | Windows service, password with allowed IDs, separate control and file policies, lock the computer when a session ends |
| Languages | Azerbaijani, English, Russian and Turkish, in the app and the installer |
| Updates | Checked through lunasoft.az, downloaded from these releases and installed only after size, SHA-256, signature and version match |
| Privacy | Anonymous usage statistics only (no screen content, file names, chat or passwords); session history and diagnostics stay on the computer |

## Free and Pro

| | Free | Pro |
|---|---|---|
| Attended support with approval | 30 minutes a day | No limit |
| Unattended access with a password | | ✓ |
| File and folder transfer | | ✓ |
| TCP tunnel | | ✓ |
| Several sessions at once | | ✓ |

A license is per computer and is activated in Settings, General, License. Licenses are managed in your [lunasoft.az](https://lunasoft.az/) account.

## Install

1. Download `LunaReach_Setup_vX.Y.Z.exe` from the [latest release](https://github.com/lunasoft-llc/lunareach/releases/latest) and run it. Choose the unattended access service only if you need to reach the computer when nobody is at it.
2. For one-time help, the person being helped can run `LunaReach.QuickSupport_vX.Y.Z.exe` without installing anything.

Requirements: Windows 10 or 11, 64-bit, and an internet connection over HTTPS (port 443).

### Verify a download

Each release has `checksums.txt` with SHA-256 hashes:

```powershell
Get-FileHash .\LunaReach_Setup_vX.Y.Z.exe -Algorithm SHA256
```

Signed releases are signed by LUNASOFT.AZ: right-click the file, Properties, Digital Signatures. Releases marked "unsigned preview" are for testing only.

## Support

Read the [user guide](user-guide/en.md) ([Azərbaycan dilində](user-guide/az.md)) or contact us at [lunasoft.az/contact](https://lunasoft.az/contact). For a problem report, export Settings, Advanced, Diagnostic report and attach it; it contains no passwords or screen content.

This repository holds only the releases and their documentation. © LUNASOFT.AZ
