# Offline Document Tools

Browser tools that do their work locally. No uploads, no account, no telemetry, no install.

**Live demo (free, runs in your tab):** https://witplay.github.io/offline-tools/

## Why

Most "free online PDF/image" sites ask you to upload the file, then hand you a quality
slider that still misses the size limit you actually need. The tools here copy pages
instead of re-rendering them (text stays selectable), and search for the highest quality
that fits a hard size cap, lowering resolution only when quality alone cannot get there.

## Tools

| Tool | What it does |
| --- | --- |
| Image Squeeze | Compress JPG/PNG/WebP to an exact KB target, batch |
| PDF Toolkit | Merge, extract page ranges, compress PDFs to a KB/MB cap |
| Format Converter | HEIC → JPG, images → PDF, PDF → JPG |

Each one ships as a **single HTML file** - double-click it and it works, even offline,
on Windows, macOS and Linux. Libraries (pdf-lib, pdf.js, heic2any, the PDF worker) are
inlined into the file, so there is no bundled server and no first-run download.

## Free vs offline

The demo above is the free web build of Image Squeeze. The offline single-file builds and
the PDF tools are paid, because each one is maintained and tested against real size limits:

- Format Converter - https://witplay.gumroad.com/l/format-converter
- PDF Toolkit - https://witplay.gumroad.com/l/pdf-toolkit
- All three in one kit - https://witplay.gumroad.com/l/offline-document-kit

## Write-ups

- Why no-upload matters (single-file PDF/image tools): https://dev.to/witplaytools/shipping-browser-pdf-tools-that-never-upload-your-file-c58
- HEIC + PDF in the browser, and the 4 MB cost of going offline: https://dev.to/witplaytools/heic-pdf-and-4-mb-of-javascript-shipping-file-tools-that-run-offline-20i4

## Notes

- Everything is client-side JavaScript; no file ever leaves the browser tab.
- Verified targets: 14.8 MB PNG -> 99 KB JPEG; 455 KB PDF -> 75 KB PDF (pages preserved);
  800x600 HEIC -> 800x600 JPEG.
- Issues and bugs: open an issue here. Support for purchased copies: the store link on
  your receipt.
