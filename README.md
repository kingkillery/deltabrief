# DeltaBrief

**Live Offline Preview:** https://kingkillery.github.io/deltabrief/

Zero-upload, single-file before/after change auditor for **PDF (selectable text)**, **DOCX**, **XLSX**, **CSV/TSV**, **Markdown**, and plain text. Enforces `connect-src 'none'` via Content-Security-Policy so files never leave your browser.

## Highlights
- **6-Class AI-Edit Risk Radar:** Highlights changes to money, percentages, dates/deadlines, legal polarity (`shall not` → `shall`, `capped` → `uncapped`, `refundable` → `non-refundable`), quantities, and emails/URLs/IDs.
- **Spreadsheet Audit Engine:** Key-matched row diffing (reordered rows produce zero noise), duplicate-key warnings, Excel shared-formula expansion & hardcoded-override detection, and **Equal-Total Swap Alerts**.
- **100% Local:** Zero external scripts, zero trackers, zero server uploads.
