# Time-Tagger (My YT Bookmarks)

A lightweight **Manifest V3 Chrome extension** for bookmarking, labeling, and jumping to timestamps inside YouTube videos.

## Features

- Save timestamps on YouTube videos directly from the player or popup
- Jump straight back to any saved timestamp
- Delete bookmarks per video
- Persists bookmarks locally using `chrome.storage`

## Tech Stack

- JavaScript (Vanilla)
- Chrome Extensions API (Manifest V3 — `storage`, `tabs`)
- HTML / CSS

## Installation (Unpacked)

1. Clone this repository:
   ```bash
   git clone https://github.com/Aarav8861/Time-Tagger.git
   ```
2. Open Chrome and navigate to `chrome://extensions`.
3. Enable **Developer mode** (top-right toggle).
4. Click **Load unpacked** and select the `Time-Tagger` folder.
5. Open any YouTube video (`https://*.youtube.com/*`) and click the extension icon to view and jump between saved timestamps.

## Project Structure

```text
Time-Tagger/
├── manifest.json       # Manifest V3 configuration & permissions
├── background.js       # Service worker handling YouTube tab updates
├── contentScript.js    # Injected player button & timestamp controls
├── popup.html          # Extension popup UI
├── popup.css           # Popup styles
├── popup.js            # Bookmark listing, playback & deletion logic
├── utils.js            # Helper utilities
└── assets/             # Extension & player control icons
```

## License

MIT — see [LICENSE](LICENSE).
