# Privacy in Nonas 1.2.1

[Back to downloads and installation](README.md)

## Local editing

You can create, edit, save and export a paper without signing in. Nonas stores manuscript text, notes, references, figures and backups in the project folder. Settings and recent project paths are kept in your local user profile. Project files are readable by anyone with access to that folder. Use an account and a folder appropriate for your research data. A folder managed by a separate cloud backup or sync service may be uploaded by that service.

Nonas has no built-in analytics or developer-operated manuscript server. Local edits, autosaves and exports do not require sending your manuscript to the developer.

## Reference lookups

When you choose **Look up**, Nonas sends the DOI to Crossref or the PMID to PubMed. The service can see the identifier and normal connection information such as your IP address. Opening a publication link uses your browser. You can also enter a reference manually or import local BibTeX offline.

## Optional Aragal transfers

Nonas can read a local evidence file from Aragal. If you link a source, the project can retain the source identifiers, version, label and method excerpt. Imported artwork becomes part of the project. A linked project can carry these details to Drive.

**Export for Aragal** writes a separate file with the manuscript title and revision, identifiers, labels and adopted source versions. It excludes body text, method excerpts and images. Review the file before sharing it. Opening the export in Aragal is a separate step.

## Google Drive

Drive is optional. Connecting a Google account leaves local projects unlinked until you choose to sync them. The app uses Google's [drive.file permission](https://developers.google.com/workspace/drive/api/guides/api-specific-auth) for files it creates or that you authorize. The desktop installer includes the application's OAuth configuration. You sign in through Google with your own account.

- **What gets uploaded** — A linked project stores version history and artwork under **My Drive / Nonas**. Snapshots include manuscript text, private comments, reference notes, method details, linked research sources, figure drafts, captions, original filenames and retained artwork versions. Older versions can retain deleted text or images. Files in Drive have no additional encryption by Nonas.
- **What stays local** — Unrelated files, the local backup folder, draft exports, app preferences and login tokens are excluded from project sync. Nonas uses operating system secure storage for a persistent sign-in where available. Otherwise it keeps the connection for the session.
- **Who can see it** — Check the signed-in account and Drive permissions. Nonas pauses uploads when Google reports a shared folder in the managed project path. Individual files can have their own permissions, and permissions can change later. Keep independent backups. Only use a cloud account approved for your work.
- **When it syncs** — Use **Sync now** for a linked project. If **Sync every 5 minutes** is enabled, Nonas also checks on open, while editing and at exit. Review conflicts before replacing a copy.
- **How to stop** — **Unlink project** stops sync for that local copy. **Disconnect** clears the local sign-in. You can also revoke access in your [Google Account connections](https://myaccount.google.com/connections). Existing local files, Drive copies and previous versions remain until you remove them. Back up your work before deleting a project or its history.

## Sharing a manuscript

Export a draft for a reader. Private comments, reference notes and method details are excluded from manuscript exports. Text written in the manuscript body, including a Methods section, is included. Word and LaTeX exports can retain the original artwork, including areas hidden by cropping and embedded metadata. Review images, authorship information, filenames and the final document before sharing, especially for anonymous review.

Sharing a whole project folder can expose private notes, earlier drafts, alternative figures and backups. When reporting an issue publicly, use the example paper or a minimal fictional project. Remove personal paths, account details, tokens and unpublished research from screenshots and logs.
