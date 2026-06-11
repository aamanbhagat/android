Hi everyone,

If you handle discovery productions, you’ve probably run into one of these headaches when trying to Bates-stamp PDFs:
1. **The Adobe Tax**: Acrobat Pro licenses are expensive, and firms hate buying them for temporary staff or every workstation.
2. **IT Blocks**: Locked-down corporate networks or Citrix/VDI environments block you from installing desktop stampers (like Bates Express).
3. **The Data Security Nightmare**: Free cloud-based PDF tools require you to upload client documents to their servers—which is a major ethical and data privacy risk.

To solve this, I built **BatesStamp.pro**—a free, open-source, in-browser Bates numbering tool designed specifically for legal professionals.

### How it works (Why it's secure):
Unlike other online tools, BatesStamp does **not** upload your PDFs. It uses WebAssembly (via `pdf-lib`) to do all the processing locally inside your browser's sandbox. 

*   **Verifiable Privacy**: You can open your browser's DevTools Network tab, drop a file, stamp it, and verify that exactly zero network requests are made.
*   **Works Offline**: Because of Service Worker caching, you can load the page, disconnect from the internet entirely, and the tool will continue to batch-stamp files.
*   **Citrix/VDI Friendly**: It is just a webpage, so it runs smoothly on thin clients and secure virtual desktops without needing administrator installation rights.

### Key Features:
*   Batch processing of multiple PDFs (downloads the output as a ZIP).
*   Continuous sequential numbering across files or "restart numbering per file".
*   Custom prefixes (e.g. `SMITH_000001`) and configurable digit padding.
*   All standard page-corner position presets (defaults match Adobe Acrobat's 0.5" margins).
*   Responsive layout & dynamic offline-ready rendering.

The tool is completely free, has no ads, requires no account, and is fully open-source.

*   **Check it out here**: https://www.batesstamp.pro/
*   **Source code (GitHub)**: https://github.com/aamanbhagat/BatesStamp.io

I’d love to hear your feedback, feature requests, or suggestions to make your litigation prep workflows easier!
