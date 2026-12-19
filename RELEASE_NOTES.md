# DriveLens v2.0.0 for macOS Apple Silicon

This release brings storage maps, content search, and reversible sorting into one offline Mac app. The local engine listens on `127.0.0.1`. No account is required.

## Highlights

- **Drive X-Ray** shows which folders and file types take up the most space in a treemap or sunburst.
- **Type-to-Filter Workbench** narrows a scan as you type. Combine `ext:pdf`, `size:>50mb`, `is:duplicate`, and exclusions like `-ext:png`. Inspect the reason for each proposed move.
- **Apple Vision OCR** reads text in screenshots and scanned receipts on your Mac. The helper is built in.
- **Optional local AI** uses installed Ollama models to classify documents, caption images, and power Search by Meaning with `sqlite-vec`. Offline rules and keyword search work without Ollama.
- **Zero-deletion sorting and 1-Click Undo** let you preview moves, review extra copies in `99_Quarantine_Review`, and reverse a sort. Project Shield keeps folders containing `.git` together.
- **Verified backups** let you create a compressed `.tar.zst` archive, check its SHA-256 digest, and restore in one click.

## SHA-256

Download either archive and the [checksum file](https://github.com/gaganggoyal/drivelens/releases/download/v2.0.0/DriveLens_v2_macOS_arm64.sha256) to the same folder.

| File | Size | SHA-256 |
| --- | ---: | --- |
| [DriveLens_v2_macOS_arm64.dmg](https://github.com/gaganggoyal/drivelens/releases/download/v2.0.0/DriveLens_v2_macOS_arm64.dmg) | 46.98 MB (46,980,963 bytes) | `8df376effe009522f9dec492456cfb63dae822ebee1ba894f6acc9598d7aa08c` |
| [DriveLens_v2_macOS_arm64.zip](https://github.com/gaganggoyal/drivelens/releases/download/v2.0.0/DriveLens_v2_macOS_arm64.zip) | 43.50 MB (43,495,715 bytes) | `a4b3c8c464b5ca7339c93bd16588fdec9c9e05f2b902c04fb31f2a58c87ac30d` |

Run this in Terminal from the download folder. Check for **OK** beside the name of the archive you downloaded. Stop if it fails or the file is missing from the results.

```sh
shasum -a 256 -c DriveLens_v2_macOS_arm64.sha256 --ignore-missing
```

## First launch on Mac

This build is ad-hoc signed and has not been notarized by Apple. Proceed only if you trust the source and verified the archive.

1. Open `DriveLens_v2_macOS_arm64.dmg` or extract the ZIP. Drag **DriveLens** into **Applications**.
2. Open DriveLens. If macOS cannot verify the developer, see [Apple’s instructions for Open Anyway](https://support.apple.com/en-us/102445). The following one-time Terminal alternative clears all extended attributes, including quarantine, from the app and its contents before opening it.

```sh
xattr -cr /Applications/DriveLens.app && open /Applications/DriveLens.app
```
