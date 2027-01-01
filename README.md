# Time Tagger

Save a moment in a YouTube video and jump back to it from Chrome’s toolbar. The extension appears in Chrome as **My YT Bookmarks**.

## Load locally

1. Download and extract this repository or clone it with `git clone https://github.com/Aarav8861/Time-Tagger.git`.
2. Open `chrome://extensions` in Chrome and enable **Developer mode**.
3. Choose **Load unpacked** and select the folder containing `manifest.json`.
4. Open YouTube and click a video to reach a standard watch page.

## Try it

Click the bookmark icon in the player controls at 00:30, then seek back to 00:10 and save another bookmark. Open **My YT Bookmarks** from the Extensions menu.

- The 10-second bookmark should appear first. Select its play icon to seek to that point.
- Delete one entry and reopen the popup to check that only the other remains.
- Navigate to a different video and check that it has its own list.

## How it works

[The service worker](background.js) reads the video ID from tab URL changes. [The content script](contentScript.js) adds the player button and stores timestamps and generated labels in `chrome.storage.sync`, keyed by video ID. [The popup](popup.js) sends play and delete requests back to the active tab.

The extension uses YouTube’s player controls directly. If the icon is missing, try navigating from the YouTube homepage to a video. Changes to the player layout can also affect the button.
