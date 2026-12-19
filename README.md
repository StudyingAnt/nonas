# Nonas

Write a scientific paper with the figure you are describing right beside the text. Keep each passage connected to its panels, references and methods, then read the whole manuscript in one view.

**[Illustrated user manual](manual/en/README.md)** · **[한국어 매뉴얼](manual/ko/README.md)** · [English PDF](manual/Nonas-1.2.1-EN.pdf) · [한국어 PDF](manual/Nonas-1.2.1-KO.pdf)

## Download Nonas 1.2.1

| Your computer | Installer | How to install |
| --- | --- | --- |
| Windows 11 · x64 | **[Download Windows Setup](https://github.com/StudyingAnt/nonas/releases/download/v1.2.1/Nonas-1.2.1-Windows-x64-Setup.exe)** | Run Setup, then open **Nonas** from Start. |
| Mac · Apple silicon | **[Download for Apple silicon](https://github.com/StudyingAnt/nonas/releases/download/v1.2.1/Nonas-1.2.1-macOS-arm64.dmg)** | Open the DMG and drag **Nonas** to **Applications**. |
| Mac · Intel | **[Download for Intel Mac](https://github.com/StudyingAnt/nonas/releases/download/v1.2.1/Nonas-1.2.1-macOS-x64.dmg)** | Open the DMG and drag **Nonas** to **Applications**. |

**[Try the example paper](https://github.com/StudyingAnt/nonas/releases/download/v1.2.1/Nonas-1.2.1-Example.zip)** · [Installation help](#installation-help) · [SHA-256 checksums](https://github.com/StudyingAnt/nonas/releases/download/v1.2.1/SHA256SUMS.txt) · [All releases](https://github.com/StudyingAnt/nonas/releases) · [Privacy](PRIVACY.md)

Local editing works offline without an account. These are **test builds**. Windows Setup is unsigned and the Mac apps have ad-hoc signatures without Apple notarization. You may see a security warning. Review the [installation notes](#installation-help) before opening a download.

![Nonas Full View with a passage beside Figure 1A, a linked method, a citation and the panel caption](images/workspace.png)

## Follow the example

Extract the [example ZIP](https://github.com/StudyingAnt/nonas/releases/download/v1.2.1/Nonas-1.2.1-Example.zip). In **Open project**, select the **Figure Library example** folder containing `project.json`. Follow the [first walkthrough](manual/en/01-start.md) to check the 48-hour result in the text against Figure 1A and open the method behind it. The example uses fictional data. Edits save automatically.

The [manual](manual/en/README.md) has eight chapters with screenshots. Jump to [linking a panel](manual/en/03-figures.md), [comparing plots](manual/en/04-artwork.md), [exporting a draft](manual/en/06-export.md) or [connecting research from Aragal](manual/en/08-aragal.md).

**Google Drive is optional** and currently limited to invited accounts. A linked project includes private notes and retained artwork. Read [what syncs](PRIVACY.md#google-drive) and [how to switch computers or recover a missing project](manual/en/07-storage.md) before changing a link.

## Installation help

Use the installers in the table above. GitHub's automatic **Source code** archives contain this guide and its images. They cannot install Nonas.

- **Windows** — Setup installs for your Windows account and offers a desktop shortcut. SmartScreen may show an unknown publisher warning. Check the source and checksum below before deciding whether to run the file.
- **Mac** — Requires macOS 12 or later. In **Apple menu → About This Mac**, choose the Apple silicon download for an Apple chip and the Intel download for an Intel processor. After copying the app, eject the disk image and launch Nonas from Applications. If macOS cannot verify the developer and you trust the verified download, follow [Apple's instructions for Open Anyway](https://support.apple.com/en-us/102445). Stop if the system reports malware or a damaged app.
- **Update** — Back up your projects and quit Nonas. Run the new Windows installer or replace the app in Applications on Mac. Update all computers before saving projects with new features. Older portable copies remain separate. Always keep projects outside the app folder.
- **Uninstall** — Disconnect Drive if connected. Quit Nonas, then use **Settings → Apps → Installed apps** on Windows or move the Mac app to the Trash. Your project folders, user settings and Drive copies remain.

<details>
<summary>Verify your download</summary>

Open your download folder in PowerShell or Terminal. Run the command for your file and compare the result with the matching line in [SHA256SUMS.txt](https://github.com/StudyingAnt/nonas/releases/download/v1.2.1/SHA256SUMS.txt). If the values differ, discard the download. A checksum verifies the bytes against this release. It does not certify the publisher.

**Windows PowerShell**

```powershell
Get-FileHash .\Nonas-1.2.1-Windows-x64-Setup.exe -Algorithm SHA256
```

**Mac Terminal**

```sh
shasum -a 256 Nonas-1.2.1-macOS-arm64.dmg
```

For an Intel Mac, replace `arm64` with `x64`.

</details>
