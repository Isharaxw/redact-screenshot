# RedactShot — 100% Browser-Local Screenshot Blur & Redaction Tool

Live app: https://redact-screenshot.pages.dev

A zero-dependency, single-file browser utility to blur, pixelate, or permanently black out sensitive information in screenshots and strip EXIF metadata — **100% locally in your browser with zero uploads**.

## Features
- **Instant Paste & Copy**: `Ctrl+V` / `⌘+V` to paste any screenshot, drag to redact, `Ctrl+C` / `⌘+C` to copy clean PNG.
- **3 Redaction Modes**: Gaussian Blur (`1`), Pixelate Mosaic (`2`), and Irreversible Solid Black Out (`3`).
- **Automatic EXIF & Metadata Stripping**: Re-encodes raw Canvas pixels via `toBlob()` so GPS, camera, and PNG text metadata are removed.
- **Works Offline**: Zero external scripts, fonts, analytics, or API calls.

## Local Run
Open `index.html` directly in any modern browser, or serve statically:

```bash
python3 -m http.server 8080
```
