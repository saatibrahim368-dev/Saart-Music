SAART MUSIC — iPHONE PWA STARTER

IMPORTANT
This is a web app (PWA), not a native iOS .ipa app. It is designed to be hosted free on GitHub Pages and added to the iPhone Home Screen from Safari.

FILES
- index.html: app interface and music-player logic
- manifest.webmanifest: app name and install settings
- sw.js: caches the app shell for offline opening
- icon-192.png / icon-512.png: app icons

PUBLISH WITH AN IPHONE
1. Sign in at https://github.com/ and create a free account.
2. Tap +, choose New repository.
3. Name it saart-music. Choose Public. Create repository.
4. In the new repository, choose Add file > Upload files.
5. Upload every file in this ZIP's folder (not the ZIP itself): index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png.
6. Tap Commit changes.
7. Open repository Settings > Pages.
8. Under Build and deployment, choose Deploy from a branch.
9. Branch: main. Folder: /(root). Save.
10. Wait for GitHub Pages to publish. The address will be https://YOUR-GITHUB-USERNAME.github.io/saart-music/
11. Open that address in Safari on iPhone. Tap Share > Add to Home Screen. Keep Open as Web App enabled if shown, then tap Add.

CURRENT FEATURES
- Import audio files from the iPhone file picker.
- Store imported audio in this browser app's local IndexedDB storage.
- Play/pause, previous/next, shuffle, seek bar.
- Import timed .lrc lyrics for the currently selected song.
- Offline app-shell caching.
- Try direct audio file URL download when the host allows browser access (CORS).

LIMITATIONS
- iOS may restrict or interrupt background playback for web apps; test on your own device. This cannot promise native-app reliability.
- Direct URL download only works for direct audio files whose server allows browser CORS access.
- This app does not extract audio from YouTube or other streaming services.
- Imported music and lyrics are stored locally in this browser app. Clearing website data or removing its stored data can erase them. Keep your original music files backed up.
- This starter has not been independently tested on your exact iPhone/iOS version. Expect iteration and bug fixes.
