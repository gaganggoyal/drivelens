# DriveLens v2.0.0

DriveLens maps disk usage, finds duplicates and searches the text in screenshots. Preview every move, then sort and undo a batch locally. The desktop app and headless server both listen on `127.0.0.1` by default.

[Product site](https://drivelens.pages.dev/) · [Release notes and SHA-256 hashes](https://github.com/gaganggoyal/drivelens/releases/tag/v2.0.0)

## Downloads

| Platform | Packages | Checksums |
| --- | --- | --- |
| macOS · Apple Silicon | [Disk image](https://github.com/gaganggoyal/drivelens/releases/latest/download/DriveLens_v2_macOS_arm64.dmg) · [Standalone ZIP](https://github.com/gaganggoyal/drivelens/releases/latest/download/DriveLens_v2_macOS_arm64.zip) | [Mac SHA-256](https://github.com/gaganggoyal/drivelens/releases/latest/download/DriveLens_v2_macOS_arm64.sha256) |
| Windows 10/11 · x64 | [Setup EXE](https://github.com/gaganggoyal/drivelens/releases/latest/download/DriveLens_v2_Windows_x64_setup.exe) · [Portable ZIP](https://github.com/gaganggoyal/drivelens/releases/latest/download/DriveLens_v2_Windows_x64_portable.zip) | [Windows SHA-256](https://github.com/gaganggoyal/drivelens/releases/latest/download/DriveLens_v2_Windows_x64.sha256) |
| Linux VPS · x64 | [Headless tar.gz](https://github.com/gaganggoyal/drivelens/releases/latest/download/DriveLens_v2_Linux_x64_headless.tar.gz) | [Linux SHA-256](https://github.com/gaganggoyal/drivelens/releases/latest/download/DriveLens_v2_Linux_x64_headless.sha256) |

Verify your download before opening it. Stop if the filename is missing or its digest differs from the published SHA-256.

## macOS Apple Silicon

Save the checksum file beside the DMG or ZIP. In Terminal, run the following from that directory and check that your file is marked **OK**.

```sh
shasum -a 256 -c DriveLens_v2_macOS_arm64.sha256 --ignore-missing
```

Open the DMG or extract the ZIP, drag **DriveLens** into **Applications**, then launch it. This build is ad-hoc signed and hasn’t been notarized. If macOS cannot verify the developer, see [Apple’s Open Anyway instructions](https://support.apple.com/en-us/102445). Only if you trust the verified app, you can also run this once to clear all extended attributes, including quarantine, and launch it.

```sh
xattr -cr /Applications/DriveLens.app && open /Applications/DriveLens.app
```

## Windows 10/11 x64

Save the Windows checksum file and your chosen package together. Open PowerShell in the download directory and compare each hash with the matching filename in the checksum file.

```powershell
Get-ChildItem -File DriveLens_v2_Windows_x64_* | Get-FileHash -Algorithm SHA256 | Format-List Path, Hash
```

Run the installer, or extract the entire portable ZIP and open `DriveLens.exe` with its `engine` folder beside it. If SmartScreen appears, choose **More info → Run anyway** only if you trust the source and verified the hash. DriveLens uses Windows OCR when an OCR language is available and can fall back to an installed copy of Tesseract with English language data.

## Linux VPS Headless x64

Use an unprivileged account on Debian 12+ or Ubuntu 24.04+. In an empty directory on the VPS, run the following commands. The engine starts only after verification and extraction succeed.

```sh
url=https://github.com/gaganggoyal/drivelens/releases/latest/download
pkg=DriveLens_v2_Linux_x64_headless
curl -fLO "$url/$pkg.tar.gz" &&
curl -fLO "$url/$pkg.sha256" &&
sha256sum -c "$pkg.sha256" &&
tar -xzf "$pkg.tar.gz" &&
./drivelens-engine --headless
```

Keep the session token private. It grants file access as your server user. Leave the server terminal open. On **your computer**, substitute your SSH login for `user@vps` and open a tunnel.

```sh
ssh -L 8765:127.0.0.1:8765 user@vps
```

Open <http://127.0.0.1:8765/> on your computer and paste the token. Keep port 8765 private. For offline OCR, install `tesseract-ocr` on the server and restart the engine. Stop it with Ctrl+C or SIGTERM.

## Your first scan

1. Choose **Scan a Folder** or select a path on your server. Start with **Standard Clean** or use **Backup + Clean** to make a verified backup.
2. Compare folders by size in **Overview (X-Ray)**. In **Explore**, try `ext:pdf size:>50mb` or `is:duplicate -ext:png`. Offline OCR uses Apple Vision, Windows OCR or Tesseract.
3. Review **Organize → Before → After** and confirm the entire plan. Filters only change what you see. Automatic sorting never deletes files. Project Shield keeps Git repositories together. Extra copies go to `99_Quarantine_Review` and unrecognized files go to `98_Needs_Your_Eyes`.
4. Use **Safety & Undo** to inspect quarantine, reverse a batch, or restore a verified `.tar.zst` backup.

![DriveLens showing a sample drive map in Obsidian Studio](site/assets/sunburst-obsidian.png)

For optional classification, image captions, or Search by Meaning, install compatible local models in Ollama and select **Deep Local AI**. Without those models, offline rules and keyword search remain available.
