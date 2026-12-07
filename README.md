# 🎥 YCB Recorder

**A modern, lightweight Windows screen recorder.**

Developed by **YCB Devlopment**

[![Version](https://img.shields.io/badge/version-1.5.0-blue)](https://github.com/)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D6)](https://www.microsoft.com/windows)
[![Architecture](https://img.shields.io/badge/architecture-x64-lightgrey)](https://github.com/)

YCB Recorder is a Windows desktop screen recording application built to make capturing your screen simple and convenient. It combines a modern dark interface with practical recording tools and customizable settings.

## ✨ Features

- 🖥️ Full desktop recording
- 🪟 Individual window capture
- 🎬 Live recording preview
- 📸 Screenshot capture (PNG)
- 🎞️ Video recording (MP4)
- 🎚️ Configurable recording quality
- 📐 Multiple resolution options
- ⚡ Adjustable FPS (15, 24, 30)
- 🎙️ Optional microphone recording
- 🔒 Microphone selection and consent prompt
- 📂 Custom output directory
- 🕘 Recording history
- 💾 Automatic settings persistence
- ⌨️ Global keyboard shortcuts

## ⌨️ Keyboard Shortcuts

| Shortcut | Function |
|---|---|
| `Ctrl + Alt + R` | Start / Stop Recording |
| `Ctrl + Alt + P` | Start / Stop Preview |

## 💻 System Requirements

- Windows 10 or Windows 11
- 64-bit operating system
- No separate .NET installation required for the packaged release

## 📦 Installation

1. Download the latest release ZIP.
2. Extract the archive.
3. Open the extracted folder.
4. Run `YCBRecorder.exe`.

**Important:** Keep the `tools` folder alongside the executable because it contains FFmpeg.

## 📁 Output Location

By default, recordings and screenshots are saved in:

`Videos\YCB Recorder`

You can change the output directory inside the application.

## 🛠️ Technology

- C#
- WPF
- .NET 8
- FFmpeg
- Windows API

## 📌 Release Information

| Property | Value |
|---|---|
| Application | YCB Recorder |
| Version | 1.5.0 |
| Release Type | Release Candidate |
| Platform | Windows |
| Architecture | x64 |
| Developer | YCB Devlopment |

## 🔐 File Verification

You can verify the downloaded ZIP using SHA-256.

**YCB Recorder 1.5.0 SHA-256:**

```text
85AFC4FDCFBD883BDF5A7FC9221F69E6F276D7309D1F773DB9D8434673EB6B7A
```

On Windows PowerShell:

```powershell
Get-FileHash ".\YCB-Recorder-1.5.0-win-x64.zip" -Algorithm SHA256
```

Compare the resulting hash with the value above.

## ⚖️ Third-Party Notices

YCB Recorder uses FFmpeg for media capture and encoding.

FFmpeg is a separate third-party project. Refer to `THIRD-PARTY-NOTICES.txt` and `FFMPEG-BUILD-INFO.txt` included in the release package for licensing and build information.

Before redistributing the bundled FFmpeg binary, verify and satisfy the applicable license and corresponding-source obligations.

## 🏢 Developer

**YCB Devlopment**

Website: https://ycblauncher.netlify.app

**Build. Learn. Do It.**

---

*YCB Recorder 1.5.0 Release Candidate. Thank you for checking out the project!* ⭐
