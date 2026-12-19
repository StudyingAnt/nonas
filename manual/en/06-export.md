# 06 · Export a draft

[Contents](README.md) · [한국어](../ko/06-export.md) · [PDF](../Nonas-1.2.1-EN.pdf)

## Decide which parts to send

![Manuscript View assembles the paper in reading order with the selected figure appendix.](../images/manuscript.png)

1. Open the view menu and select **Manuscript View**. Read the headings, paragraph joins, equation numbers and bibliography. Use **Return to editing** for corrections.
2. Check **Figures and captions**. Choose **Manuscript + all figures** under **Export contents** for a complete review draft. Follow the preview to the appendix and verify that A and B appear together under Figure 1.
3. For a separate main document, choose **Manuscript + main figures**. For a figure supplement, choose only the required group. The group-only output omits manuscript text and references.
4. Clear **Figures and captions** for a text draft. Check the preview each time you switch the scope.

> A panel missing from the chosen scope can block export. Relink it or change the scope. A draft Figure stays out of the appendix.

## Save a Word, PDF or LaTeX draft

![Export draft offers three file formats. Here the preview contains only Main Figures.](../images/export-figures.png)

1. Select **Export draft** and choose the format. Give the file a name that distinguishes the full paper from a separate figure appendix.
2. **Word document** creates an editable DOCX with formatted paragraphs and Word equations. Citations are formatted text. Keep the Nonas project for later reference changes.
3. **PDF document** produces A4 pages with selectable prose. Open the saved file and check line breaks, caption placement and plot labels.
4. **LaTeX project** saves a ZIP with `main.tex`, instructions and any included artwork. Extract it and run XeLaTeX twice with the listed packages.
5. To send a main document and a supplement, change the scope and export a second file.

> Check the final files for identifying information and hidden artwork metadata. Comments and private notes are excluded. Anything you wrote in Body is part of the paper.

---

[← References and equations](05-citations.md) · [Contents](README.md) · [Backups and Google Drive →](07-storage.md)
