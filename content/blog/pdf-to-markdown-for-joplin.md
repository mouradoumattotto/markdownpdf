---
title: PDF to Markdown for Joplin - Import PDFs as Editable Notes
seoTitle: PDF to Markdown for Joplin
description: Turn PDFs into real Joplin notes you can edit, link and search. Convert to Markdown, import with images, handle scanned pages, and fix common import issues.
date: 2026-12-01
author: Mourad Oumita
---

Joplin stores every note as Markdown, but a PDF dropped into a note stays a PDF: an attachment you can open and read, not text you can edit, quote, split into smaller notes or link from elsewhere. If you want the content of a PDF to live *in* Joplin, you need to convert it to Markdown first and then import it.

## Attach the PDF or convert it? Pick the right approach

Joplin is good with PDF attachments. The desktop app can display them inside a note, and its built-in OCR scans attached images (PNG and JPEG) and PDF files so that search can find text inside them. According to [Joplin's OCR documentation](https://joplinapp.org/help/apps/ocr), the feature is on by default, runs on the desktop app (mobile gets the results through sync), and works offline.

So the real question is what you want to *do* with the document:

| You want to... | Attach the PDF | Convert to Markdown |
|---|---|---|
| Keep the original layout exactly | Yes | No — layout becomes plain structure |
| Find the document by searching a phrase | Yes, via OCR/text indexing | Yes, as normal note text |
| Edit, annotate or rewrite the text | No | Yes |
| Copy a section into another note | Awkward | Easy |
| Link to a specific heading | No | Yes |
| Use the text with plugins, templates or AI tools | Limited | Yes |

A common pattern is to do both: keep the original PDF attached for reference and put the converted Markdown in the note body, where you actually work with it.

## Step 1: Convert the PDF to Markdown

Open the [PDF to Markdown converter](/) and drop your file in. The conversion happens locally in your browser — the PDF is never uploaded.

What you get:

- **Headings, lists and emphasis** detected from font sizes and styles.
- **Tables** whose cells line up rebuilt as Markdown tables, which Joplin renders natively.
- **Multi-column layouts** reordered so columns read top to bottom instead of line-by-line across the page.
- **Scanned pages** read automatically with OCR (more on this below).

Leave **Extract images** unticked if you only need the text. Tick it if the PDF has diagrams, charts or photos you want to keep: the converter then links each image where it appears (`![](images/page-3-1.png)`) and offers a **Download .zip (with images)** button that contains the `.md` file plus an `images/` folder.

## Step 2: Import the Markdown into Joplin

Joplin's desktop app has two Markdown importers, both under **File > Import** ([official import docs](https://joplinapp.org/help/apps/import_export)):

- **MD - Markdown (file)** imports one `.md` file into the currently selected notebook. Select the target notebook first.
- **MD - Markdown (directory)** imports a whole folder. The folder structure is preserved: subfolders become sub-notebooks, files become notes.

### Text-only conversion

Download the `.md` file, select the notebook it should go into, and use **MD - Markdown (file)**. That is the whole job.

To add the text to an existing note instead, copy the Markdown from the result view and paste it into the editor.

### Conversion with images

Unzip the download first. Keep the `.md` file and the `images/` folder side by side — the links are relative, so the importer resolves `images/page-3-1.png` from the location of the `.md` file. Then import the `.md` file with **MD - Markdown (file)**. Joplin's importer picks up locally linked images and stores them as its own resources (attachments), so the note keeps working after the original folder is deleted.

Do not paste Markdown with image links into a note instead: Joplin does not know where `images/page-3-1.png` lives on your disk, so the images appear broken.

## Converting a stack of PDFs at once

For a folder of papers, manuals or old notes, use [Batch PDF to Markdown](/batch-pdf-to-markdown). Drop in as many PDFs as you like; they convert one after another and come back as a single `markdown.zip`.

The layout of that ZIP matters for Joplin's directory importer:

- PDFs **without** extracted images become `.md` files at the top of the ZIP.
- PDFs **with** extracted images each get their own folder (`report/report.md` plus `report/images/`) so the image paths stay valid.

Because **MD - Markdown (directory)** turns folders into notebooks, a document with images will land in its own sub-notebook. If you would rather have everything as flat notes in one notebook, run the batch without images, or import each image-bearing document separately with the single-file importer.

## Scanned PDFs and OCR

A scanned PDF has no text layer: each page is just a picture. The converter checks every page, and pages with almost no extractable text are sent through OCR (Tesseract, running in your browser). You can choose the OCR language — English, French, Spanish, German, Portuguese, Italian or Arabic — before converting.

After conversion, the result lists which pages were read with OCR so you can review them. OCR text is rarely perfect: expect occasional misread characters, lost formatting on scanned pages, and broken hyphenation. Fix those in Joplin after import, or clean them up before (see our guide to [cleaning up Markdown after PDF conversion](/blog/clean-up-markdown-after-pdf-conversion)).

If you only want a scanned PDF to be *searchable* as an attachment and do not need to edit the text, you have two options: rely on Joplin's own OCR, or run the file through [OCR a PDF](/ocr-pdf) to add a real text layer before attaching it. The second gives you a PDF whose text is selectable in any viewer, not only in Joplin.

## Common problems and fixes

**Images show as broken after import.** The `.md` file and `images/` folder were separated, or you pasted the Markdown instead of importing the file. Re-import the unzipped file with **MD - Markdown (file)**. Joplin users have also reported trouble when image paths contain spaces; the converter's own image names (`page-3-1.png`) do not, but if you renamed the folder, keep spaces out of it.

**Headings are wrong or missing.** Heading detection is based on font size. PDFs that use bold body-size text as headings will come through as bold paragraphs. Promote them with `##` in Joplin's editor.

**Headers, footers and page numbers repeated through the note.** Running headers on every page often survive as repeated lines. Search for the repeated string in the note and delete it.

**A huge PDF becomes one unwieldy note.** Joplin handles long notes, but a 300-page manual is easier to use as several notes. Split the converted Markdown at chapter headings into separate notes, or split the PDF into chapters before converting.

**The table is a mess.** Tables with merged cells or irregular columns may not rebuild cleanly. If the data matters, extract it with [PDF tables to CSV](/pdf-tables-to-csv) and rebuild the table, or keep it as an image.

## FAQ

### Can Joplin convert PDF to Markdown by itself?

No. Joplin can attach and display PDFs, and its OCR makes their text searchable, but it does not turn a PDF into editable Markdown note text. You need to convert the PDF first and then import or paste the result.

### Will Joplin import the images from the converted Markdown?

Yes, when you import the `.md` file with **File > Import** and the `images/` folder sits next to it. Joplin copies the linked images into its own resources. Pasting the Markdown into a note does not bring the images along.

### Does the converted note sync to Joplin mobile?

Yes. Once imported on desktop, the note is an ordinary Joplin note and syncs like any other. Markdown import itself is done from the desktop (or terminal) app.

### Should I delete the original PDF after converting?

Keep it if layout, signatures or exact page references matter — attach it to the same note. For lecture notes, articles and manuals you only read for content, the Markdown version is usually enough.
