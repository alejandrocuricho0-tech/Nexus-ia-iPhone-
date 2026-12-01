# NEXUS AI — iPhone Personal Assistant

A first, zero-cost progressive web app prototype designed to be used from Safari on iPhone.

## Current features
- Responsive dark interface.
- Local conversation history in browser storage.
- Local notes and TXT export.
- Speech recognition when supported by Safari.
- Speech synthesis when supported.
- User-selected file picker (files are not uploaded).
- Web Share API when available.
- Basic offline cache through a service worker.

## Install on iPhone
1. Open the GitHub Pages URL in Safari.
2. Tap Share.
3. Choose **Add to Home Screen**.
4. Open NEXUS AI from the new home-screen icon.

## Publish with GitHub Pages
In the repository, open **Settings → Pages**.
Choose **Deploy from a branch**, select **main** and **/(root)**, then Save.
Wait for the Pages deployment to finish.

## Privacy and limitations
This prototype does not have unrestricted access to iOS or other apps. It does not read messages, contacts, photos, passwords, or background app data. File access is limited to files the user explicitly selects. Notes and chat are stored in the current browser's local storage.

No AI API key is embedded in the frontend. Connecting a real AI model requires a secure backend; never put secret API keys in public repository code.

## Development
Plain HTML, CSS, and JavaScript. No build step or paid dependency required.