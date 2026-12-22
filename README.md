# Worthly for macOS

Download the app for your Mac, and it keeps itself up to date.

## Install
1. **Which Mac?** Apple menu → About This Mac.
   - "Chip: Apple M…" → **Worthly for Apple Silicon Macs.zip**
   - "Processor: … Intel" → **Worthly for Intel Macs.zip**
2. Download that zip from the latest [release](../../releases/latest), unzip it, and drag **Worthly** into Applications.
3. First launch only: macOS blocks apps that aren't from the App Store. Either double-click
   **"Open Worthly (first time).command"** from the download, or run in Terminal:
   ```
   xattr -dr com.apple.quarantine /Applications/Worthly.app
   ```
4. After that, Worthly updates itself — it asks before installing a newer version.

Your financial data stays on your own Mac. Nothing is uploaded.

---
This repository hosts only the app downloads and the signed update feed. The source code is kept private.
