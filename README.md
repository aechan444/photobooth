# Photobooth

Life4Cuts-style photobooth web app: solo mode and long-distance duo mode.
Everything is in `index.html` (no build step).

## Run it in VS Code
1. Open this folder in VS Code (File → Open Folder…).
2. Install the **Live Server** extension (Extensions panel → search "Live Server" by Ritwick Dey).
3. Right-click `index.html` → **Open with Live Server** (or click **Go Live** in the bottom bar).
4. It opens at http://127.0.0.1:5500 — allow the camera once and the browser remembers it.
   Saving the file reloads the page automatically.

## Put it online (needed for phones and duo mode)
Phones only allow the camera on `https://` sites.
- Quickest: drag this whole folder onto https://app.netlify.com/drop
- To update later: in Netlify, open the site → Deploys → drag the folder in again.

## Duo mode test on one computer
Open the Live Server URL in two browser windows (e.g. Chrome + Edge),
create a room in one and join with the code in the other.
