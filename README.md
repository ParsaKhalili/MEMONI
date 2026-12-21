# MEMONI

Local-first memory cards for moving context between AI chats. Alpha 0.2.0.

[Open the web app](https://memoni-studio.damplyric8.chatgpt.site/) · [Complete source code](https://memoni-studio.damplyric8.chatgpt.site/MEMONI-source.zip) · [Chromium extension](https://memoni-studio.damplyric8.chatgpt.site/MEMONI-Chromium.zip)

## Quick start
Choose Get the apps to install on a supported browser. For Chrome or Edge, extract the extension ZIP and use Load unpacked in developer mode. Select text, right-click, choose Review selection in MEMONI and save the draft.

## Move context
Select cards, then Review transfer. Copy for AI prepares a prompt. Export selected creates a JSON file for Backups → Import in another vault.

## Privacy
Local storage and exports are unencrypted. Avoid sensitive data. Website and extension have separate storage. No automatic sync or official model integration.

## Development
Extract the source archive, run python3 build.py and serve dist at the root of a dedicated HTTPS origin.
