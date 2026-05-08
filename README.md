# Base64 Cleaner

> 🔗 **Live demo:** https://klyd.github.io/base64-cleaner/

Remove embedded base64 image payloads from `.txt`, `.html`, `.eml`, and mixed-content files **without** modifying any other content (text, spacing, separators, encoding, line endings, external URLs).

100% browser-based — files never leave your machine.

Made by [**klyd**](https://github.com/klyd).

## Features

- 🖱️ Drag & drop, multi-file & folder upload
- 🌊 Streaming engine (4 MB chunks + 8 MB tail buffer) — handles multi-GB files without crashing
- 🎯 Three replacement modes: empty `src`, placeholder, or remove entire `<img>` tag
- 📊 Stats: original size, cleaned size, blobs removed, processing time
- 📦 Download cleaned files individually or all as ZIP
- 📜 Live processing logs
- 🔒 100% client-side — no server, no upload, no tracking
- ☀️ Clean light-mode UI

## Supported image types

`png` · `jpg` / `jpeg` · `gif` · `webp` · `svg+xml`

## Detection regex

```
data:image\/(?:png|jpe?g|gif|webp|svg\+xml);base64,[A-Za-z0-9+/=\r\n\s]+?(?=["'\s)<>]|$)
```

## What is preserved

- All text content
- Whitespace and indentation
- Separators (e.g. `____NEWS_SEPARATOR____`)
- HTML structure
- MIME boundaries
- UTF-8 characters (`café`, `北京`, `☃`, emoji)
- Line endings (LF and CRLF)
- External image URLs (`<img src="https://...">`)

## Local use

Just open `index.html` in any modern browser. No build, no install.

## License

MIT — © klyd
