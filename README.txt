Charlotte & Nigel's Honeymoon app - how to put it online (about 10 minutes, free)

1. Go to github.com and sign up (or sign in).
2. Click the + (top right) > New repository. Name it something hard to guess, e.g. honeymoon-cn-2026.
   Choose Public, then click Create repository.
3. On the next page click "uploading an existing file".
   Drag in ALL SIX files from this folder (index.html, sw.js, manifest.webmanifest and the three .png icons).
   Click "Commit changes".
4. Go to Settings > Pages. Under "Build and deployment", set Source to "Deploy from a branch",
   Branch to "main" and folder to "/ (root)", then click Save.
5. Wait 1-2 minutes. Refresh the page and the link appears at the top, e.g.
   https://YOURNAME.github.io/honeymoon-cn-2026/
6. Open that link on your own phone and tap the "Setup" tab. It shows a QR code.
   Charlotte (iPhone, Safari) and Nigel (Android, Chrome) scan it and follow the steps on screen.

To update the app later: upload the changed index.html again, and change VERSION in sw.js
(e.g. honeymoon-v2) so phones pick up the new copy next time they're online.
