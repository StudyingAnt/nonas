# Nonas

Write a scientific paper with the figure you are describing right beside the text. Keep each passage connected to its panels, references and methods, then read the whole manuscript in one view.

## Download Nonas 1.0.1

| Your computer | Installer | How to install |
| --- | --- | --- |
| Windows 11 · x64 | **[Download Windows Setup](https://github.com/StudyingAnt/nonas/releases/download/v1.0.1/Nonas-1.0.1-Windows-x64-Setup.exe)** | Run Setup, then open **Nonas** from Start. |
| Mac · Apple silicon | **[Download for Apple silicon](https://github.com/StudyingAnt/nonas/releases/download/v1.0.1/Nonas-1.0.1-macOS-arm64.dmg)** | Open the DMG and drag **Nonas** to **Applications**. |
| Mac · Intel | **[Download for Intel Mac](https://github.com/StudyingAnt/nonas/releases/download/v1.0.1/Nonas-1.0.1-macOS-x64.dmg)** | Open the DMG and drag **Nonas** to **Applications**. |

**[Try the example paper](https://github.com/StudyingAnt/nonas/releases/download/v1.0.1/Nonas-1.0.1-Example.zip)** · [Installation help](#installation-help) · [SHA-256 checksums](https://github.com/StudyingAnt/nonas/releases/download/v1.0.1/SHA256SUMS.txt) · [All releases](https://github.com/StudyingAnt/nonas/releases) · [Privacy](PRIVACY.md)

Local editing works offline without an account. These are **test builds**. Windows Setup is unsigned and the Mac apps have ad-hoc signatures without Apple notarization. You may see a security warning. Review the [installation notes](#installation-help) before opening a download.

![Nonas Full View with a passage beside Figure 1A, a linked method, a citation and the panel caption](images/workspace.png)

## Try a manuscript in five minutes

1. **Open the example.** Extract the [example ZIP](https://github.com/StudyingAnt/nonas/releases/download/v1.0.1/Nonas-1.0.1-Example.zip) into Documents. In Nonas, choose **Open project** and select the **Figure Library example** folder containing `project.json`. The paper and the data are fictional. Nonas autosaves edits in this folder.
2. **Read a result beside its evidence.** In **Full View**, select a passage in **Outline**. Click **A**, **B** or **Whole** above the artwork. Read the linked method without leaving the paragraph.
3. **Compare a different plot.** Open **Versions** beside the artwork. Preview a candidate and compare it with the current panel. Adopting a version updates the other passages linked to that panel.
4. **Read the paper from start to finish.** Choose **Text and Figure View** to edit continuous prose. The shaded passage follows the caret. Press **F6** to return to a writing unit.
5. **Export a draft.** In **Manuscript View**, enable **Figures and captions** if you want the figure appendix. Choose **Export draft** and save a Word document, PDF or LaTeX project ZIP. Keep the project folder for future editing.

## Start your own paper

Choose **New project** and select an empty folder you can write to. Give the paper a title. Use **Outline** to add sections and drag passages into order. Each writing unit holds a passage and the material you need beside it.

| To do this | In Nonas |
| --- | --- |
| Link a figure | Open **View → Figure Library → New Figure**. Choose **Import artwork** or **Add empty panel**. Use **Link to unit**, select the whole figure or a set of panels, then choose **Link and cite**. |
| Cite papers | Open **View → Reference library** to import BibTeX or add a paper. Press **Ctrl+Shift+C** or **⌘⇧C** in the text. Select papers and choose **Cite selected**. The bibliography follows your citations. |
| Insert an equation | Press **Alt+=** or **⌘⌥=**, enter a LaTeX expression and review the preview. |
| Save a backup | Press **Ctrl+S** or **⌘S** to save locally. Use **Save a copy** for a separate editable copy. Keep the entire project folder together. |

### Optional Google Drive sync

Drive access is currently limited to invited Google accounts. Each tester signs in to **their own Drive**. No developer file or desktop sync software is needed. If Google reports `403 access_denied`, check that you selected the invited account and ask the person who invited you to confirm access privately.

1. Choose **Projects & Google Drive → Connect Google Drive** and sign in through your browser.
2. Open a project, choose **Sync this project** and check the destination account. This sends the complete project, including notes and retained artwork versions, to **My Drive / Nonas**. [Review what gets uploaded](PRIVACY.md#google-drive).
3. Before switching computers, sync and wait for **Synced**. On the second computer, sign in with the same account and open the project from the Drive list. Choose an empty local folder.

**Saved** confirms a local save. **Synced** confirms a completed sync. Edit on one computer at a time. Google may ask you to reconnect during testing.

## Installation help

Use the installers in the table above. GitHub's automatic **Source code** archives contain this guide and its images. They cannot install Nonas.

- **Windows** — Setup installs for your Windows account and offers a desktop shortcut. SmartScreen may show an unknown publisher warning. Check the source and checksum below before deciding whether to run the file.
- **Mac** — Requires macOS 12 or later. In **Apple menu → About This Mac**, choose the Apple silicon download for an Apple chip and the Intel download for an Intel processor. After copying the app, eject the disk image and launch Nonas from Applications. If macOS cannot verify the developer and you trust the verified download, follow [Apple's instructions for Open Anyway](https://support.apple.com/en-us/102445). Stop if the system reports malware or a damaged app.
- **Update** — Back up your projects and quit Nonas. Run the new Windows installer or replace the app in Applications on Mac. Older portable copies remain separate. Always keep projects outside the app folder.
- **Uninstall** — Disconnect Drive if connected. Quit Nonas, then use **Settings → Apps → Installed apps** on Windows or move the Mac app to the Trash. Your project folders, user settings and Drive copies remain.

<details>
<summary>Verify your download</summary>

Open your download folder in PowerShell or Terminal. Run the command for your file and compare the result with the matching line in [SHA256SUMS.txt](https://github.com/StudyingAnt/nonas/releases/download/v1.0.1/SHA256SUMS.txt). If the values differ, discard the download. A checksum verifies the bytes against this release. It does not certify the publisher.

**Windows PowerShell**

```powershell
Get-FileHash .\Nonas-1.0.1-Windows-x64-Setup.exe -Algorithm SHA256
```

**Mac Terminal**

```sh
shasum -a 256 Nonas-1.0.1-macOS-arm64.dmg
```

For an Intel Mac, replace `arm64` with `x64`.

</details>
