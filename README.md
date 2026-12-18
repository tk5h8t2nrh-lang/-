# Image Shelf — GitHub Pages package

## Privacy model
- The app shell is hosted as a static GitHub Pages site.
- Project titles, notes, and image blobs are stored in IndexedDB in the current browser on the current device.
- No project image or project record is uploaded to GitHub or any server by this app.
- A project URL uses a local hash route. It opens the matching project only in the same browser profile where that project was saved.
- Do not clear Safari website data unless you have exported a backup.

## Publish
1. Create a GitHub repository (public repository is simplest for GitHub Pages on a free plan).
2. Upload the contents of this folder to the repository root (index.html, manifest.webmanifest, sw.js, icons, README).
3. In Settings → Pages, set Build and deployment to Deploy from a branch, choose `main` and `/(root)`.
4. Wait for GitHub Pages to publish, then open the HTTPS URL on the iPad.
5. In Safari, use Share → Add to Home Screen.

The app code is publicly accessible in a public repository, but the saved projects are not included in the repository. Anyone with the app URL can use their own separate local library; they cannot see the projects stored in your iPad's Safari.

## Important
This is device/browser-local privacy, not account authentication. Anyone using the same unlocked iPad and same Safari profile may be able to open the saved projects. Keep the iPad passcode enabled and do not share the device profile.
