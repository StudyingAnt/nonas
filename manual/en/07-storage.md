# 07 · Backups and Google Drive

[Contents](README.md) · [한국어](../ko/07-storage.md) · [PDF](../Nonas-1.2.1-EN.pdf)

## Save, make a copy and recover a draft

![The upper-left project menu contains Save a copy. Saved at the top right refers to the local folder.](../images/project-menu.png)

1. Wait for **Saved** or press **Ctrl+S** (Mac **Command+S**). Nonas writes into the open project. If **Save failed** appears, keep the window open, check disk space and access, and use **Retry**.
2. To branch a draft, use **Project menu → Save a copy** and choose an empty folder. Nonas switches to that copy with a fresh history. Give it a distinct title.
3. For a full backup, close Nonas and copy the entire project folder. Keep `project.json`, `assets/` and `backups/` together.
4. If the current file is damaged or missing, choose **Recover a copy** when offered and select a separate empty folder. Review the recovered text and images before continuing.

> The app retains up to ten recent snapshots. If none opens, restore a known-good folder backup. Use **Relink panel** to replace a missing image.

## Move from one computer to another

![The Google Drive page before sign-in. A session-only notice appears if secure storage is unavailable.](../images/drive.png)

1. Drive sync is optional and limited to invited accounts during testing. On computer A, open **Projects & Google Drive → Google Drive → Connect Google Drive**. Complete sign-in in your browser and verify the account.
2. Open the manuscript and choose **Sync this project**. Check the destination. Sync includes comments, method notes, research sources, draft figures and retained image versions.
3. Before switching devices, choose **Sync now**, wait for **Synced** and close the project. **Saved** confirms the local copy only.
4. On computer B, use the same account, select **Refresh**, then **Open** next to the manuscript. Choose an empty folder for the first download. Check your last sentence before editing.

> Edit on one computer at a time. **Sync every 5 minutes** works while the project is open. If the session-only notice appears, you may need to reconnect after quitting.

## Resolve a missing project or a conflict

**A folder exists on Drive, but the list is empty.** Keep the local link. Check the signed-in account, refresh the list and check Drive trash. Nonas uses its own managed folder. Creating a second folder named Nonas does not reconnect files.

**After an upgrade.** Version 1.2.1 restores the Drive app identity used by 1.0.3. Projects first uploaded in 1.1.0 or 1.2.0 may still require those builds. Preserve both local copies and compare the latest text before changing links.

**Both copies changed.** Make an independent folder backup first. Compare the drafts and decide which one to keep.

- **Use local version** sends your local draft to Drive.
- **Use Drive version** replaces your local draft with the selected remote version. Nonas saves a local JSON backup before replacing it.
- To combine edits, keep both copies and merge the changes manually.

**Access denied or upload paused.** For a 403 during sign-in, check that your account was invited. If a managed folder is shared, inspect the permissions before retrying.

> **Unlink project** stops sync for that local project. **Disconnect** clears the local sign-in. Both actions leave the stored copies in place.

---

[← Export a draft](06-export.md) · [Contents](README.md) · [Research links with Aragal →](08-aragal.md)
