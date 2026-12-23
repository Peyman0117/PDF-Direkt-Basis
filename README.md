**English** | [Deutsch](README.de.md)

# PDF Direkt Basis

Arrange PDF pages, scan, print and make passport photos, right on your own PC with Windows 10 or 11 (64-bit). Free, no account. Your files are not sent to the internet.

**[Download the latest version](https://github.com/Peyman0117/PDF-Direkt-Basis/releases/latest)**

The app starts in German. Choose **English** on the start page. Turkish and Russian are included too.

![Pages: five pages from four PDF files in one overview, page 3 is selected](screenshots/pages-overview.png)

## New in 2.3.0

### Remove background

The person or object stays. Behind it you put white, light grey, light blue, a colour of your own or nothing. A brush wipes away leftovers and brings back missing parts. It works for passport photos, whole pictures, pages and layers.

![Portrait in front of a wall with a shelf and a window, next to it the same portrait on a light blue background](screenshots/remove-background.png)

The first time, the app asks before it downloads an add-on (42 MB) from GitHub. After that it works offline.

### Layers

Place pictures and pages anywhere on a sheet, crop them and turn them to any angle. Handy for putting the front and back of an ID card on one page.

![Front and back of a sample card lie as two layers on an A4 sheet](screenshots/layers.png)

### Brighten scan

Grey paper turns white, shadows and dark edges disappear, stamps and photos stay in colour. You compare before and after, then you decide.

![Brighten scan window: the grey scan on the left, the result with white paper on the right](screenshots/brighten-scan.png)

### Also new

- Photo: crop freely, improve colours automatically, adjust warmth
- Split a document with scissors between the pages and save the parts as a ZIP file
- Scanning: blank pages are detected, and pages already scanned are kept after a paper jam
- Fetch photos from your phone with a QR code
- Toolbars and windows now fit small laptop screens

All changes are listed under [Releases](https://github.com/Peyman0117/PDF-Direkt-Basis/releases) (in German).

## Print passport photos

Choose the size, line up the face with the template, print the sheet. Six passport photos (35 × 45 mm) with cut marks fit on 10 × 15 cm photo paper.

![Print sheet with six identical passport photos on 10 × 15 cm photo paper](screenshots/print-sheet.png)

## Right-click in Explorer

Select PDFs or pictures, right-click, choose "PDF Direkt Basis": merge them, make them smaller or convert them without opening the app. In Windows 11 the menu is under "Show more options".

When you make a file smaller, you choose resolution and image quality. The smaller copy is saved in the same folder, the original stays as it is.

## Install

1. Open **[Releases](https://github.com/Peyman0117/PDF-Direkt-Basis/releases/latest)** and download `PDF-Direkt-Basis-Setup-….exe`.
2. If the browser says the file "isn't commonly downloaded": **… → Keep**.
3. Start the setup. If you see "Windows protected your PC": **More info → Run anyway**. This message appears because the setup is not digitally signed.
4. In the setup wizard keep "Only for me". Then neither the installation nor updates need administrator rights.

## Updates

The installed app looks for new versions shortly after it starts and every six hours after that, and downloads them in the background. It installs them when you click "Restart now" or the next time you close the app.

## Source code and open-source software

This repository holds the description and the downloads. The source code of the app is not published.

The app uses open-source software, for example [PDFium](https://pdfium.googlesource.com/pdfium/) for page previews and [ONNX Runtime](https://onnxruntime.ai) for "Remove background". The licence notes are installed with the app, in the folder `resources\licenses`.

The documents, cards and people in the pictures are invented and drawn.
