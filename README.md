# DriveLens v2.0.0 for Apple Silicon

See what takes up space on your Mac, find files by their contents, and preview a new folder structure before you move anything. DriveLens works offline on internal and external drives. Scans are read-only.

[Product site](https://drivelens.pages.dev) · [Latest release](https://github.com/gaganggoyal/drivelens/releases/latest) · [Release notes](RELEASE_NOTES.md)

## Download for macOS

| Package | Size | Installation |
| --- | ---: | --- |
| [Disk image (.dmg)](https://github.com/gaganggoyal/drivelens/releases/download/v2.0.0/DriveLens_v2_macOS_arm64.dmg) | 46.98 MB | Open the disk image and drag **DriveLens** into **Applications**. |
| [Standalone archive (.zip)](https://github.com/gaganggoyal/drivelens/releases/download/v2.0.0/DriveLens_v2_macOS_arm64.zip) | 43.50 MB | Unzip the archive and move **DriveLens** into **Applications**. |

### Verify your download

Save the [SHA-256 checksum file](https://github.com/gaganggoyal/drivelens/releases/download/v2.0.0/DriveLens_v2_macOS_arm64.sha256) beside your download. Open Terminal in that folder and run

```sh
shasum -a 256 -c DriveLens_v2_macOS_arm64.sha256 --ignore-missing
```

Check that your archive's name appears with **OK**. The command skips files you did not download. Stop if the archive fails verification or is missing from the results. Both expected hashes are in the [release notes](RELEASE_NOTES.md#sha-256).

### First launch on Mac

DriveLens v2.0.0 is ad-hoc signed and has not been notarized by Apple. Try opening the installed app. If macOS cannot verify the developer, review [Apple’s guidance](https://support.apple.com/en-us/102445) before using **System Settings → Privacy & Security → Open Anyway**.

If you trust the release and verified the download, you can also use this one-time Terminal command. It clears all extended attributes, including quarantine, from the installed app and its contents, then opens DriveLens.

```sh
xattr -cr /Applications/DriveLens.app && open /Applications/DriveLens.app
```

## Your first scan

1. Choose **Scan a Folder**. Start with **Standard Clean** or choose **Backup + Clean** to make a verified backup.
2. Use **Overview (X-Ray)** to compare folders by size. In **Explore**, try `ext:pdf size:>50mb` or `is:duplicate -ext:png`. Apple Vision OCR can make text in screenshots searchable.
3. Review **Organize → Before → After** and confirm the entire plan. Search filters only change what you see. Automatic sorting never deletes files. Project Shield protects Git repositories and extra copies go to `99_Quarantine_Review`.
4. Use **Safety & Undo** to inspect quarantine, reverse a batch, or restore a verified `.tar.zst` backup. For files you manually sent to Trash, use **Put Back** in Finder.

![DriveLens showing a sample drive map in Obsidian Studio](site/assets/sunburst-obsidian.png)

The local engine listens on `127.0.0.1`. For optional classification, image captions, or Search by Meaning, install compatible local models in Ollama and select **Deep Local AI**. Without those models, offline rules and keyword search remain available.
