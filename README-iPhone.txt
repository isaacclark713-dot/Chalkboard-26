THE CHALKBOARD — iPHONE PWA INSTALL

Important: iPhone cannot install this PWA directly from a ZIP or from the Files app.
It must be opened once from a web address in Safari. After that, it can work offline.

EASIEST WAY:
1. Upload this folder to a simple static host such as GitHub Pages, Netlify, Vercel, or your school web space.
2. Open that web address in Safari on your iPhone.
3. Tap Share.
4. Tap Add to Home Screen.
5. Open Chalkboard from the Home Screen once while online.
6. After that, it should open offline.

LOCAL NETWORK WAY:
1. Put this folder on a computer connected to the same Wi-Fi as your iPhone.
2. From inside this folder, run one of these:
   python3 -m http.server 8000
   or
   npx http-server . -p 8000
3. On the iPhone, open Safari to the computer's local IP address, for example:
   http://192.168.1.25:8000
4. Tap Share > Add to Home Screen.
5. Open it once from the Home Screen while still on Wi-Fi.
6. Then test Airplane Mode.

FILES INCLUDED:
index.html
app.js
manifest.webmanifest
sw.js
icon-180.png
icon-192.png
icon-512.png
