# SILVIA — Her Little Universe (Phase 1)

## Deploy to the existing GitHub Pages repository
1. Open the existing `silvia-love` repository (do not create a new repository).
2. Replace `index.html`, `manifest.json`, `sw.js`, and `icon.svg` with these files.
3. Commit the changes to the same branch currently published by GitHub Pages (usually `main`).
4. In Settings → Pages, keep the existing deployment source unchanged.
5. Wait for GitHub Pages to publish, then open the same existing URL.

## Included in Phase 1
- Redesigned responsive luxury blush / champagne interface.
- Animated ambient background and floating particles.
- Four selectable visual atmospheres and custom background upload.
- Section layouts for memories, music, letters, goals, games and surprises.
- Local-device photo/audio upload previews.
- Daily note selected automatically using a 5:00 AM day boundary.
- PWA manifest, app icon, and service worker.

## Important limitations in this phase
- Uploaded photos, audio and custom backgrounds are saved only in that browser/device using local storage. They are NOT synchronized to another phone.
- The daily note is selected automatically when the app is opened; this static PWA does not guarantee a push notification at 5:00 AM while closed.
- The message collection is a small starter set, not the requested 1,000-message library yet.
- Shared accounts, permissions, cloud uploads, full goals, admin tools and push notifications are planned for later phases.
- For cross-device cloud uploads, configure Firebase and choose an appropriate storage plan before uploading large media files.
