# Challenge — browser/PWA edition (foundation build)

This is a static Progressive Web App. It runs on modern mobile and desktop browsers and stores its data locally in IndexedDB/localStorage. No account or backend is required.

## Deploy with GitHub Pages

1. Create a **separate repository** for the browser edition (keep the Android v14 repository unchanged).
2. Upload the contents of this folder to the repository root, including `.github/workflows/deploy.yml`.
3. In the repository, open **Settings → Pages** and select **GitHub Actions** as the build/deploy source.
4. Open **Actions**, run **Deploy Challenge PWA** if it did not run automatically.
5. Open the published Pages URL on phone or PC. On supported browsers use **Install app / Add to Home Screen**.

## Included in this foundation build

- Responsive browser UI and installable PWA shell.
- Local media storage in IndexedDB; media is not uploaded to a server.
- Media filters for JPG/JPEG, GIF and MP4, search, sort, pin/favorites and preview.
- Virtualized media grid: only visible rows are rendered; thumbnails are lazy-loaded and full media is opened on demand.
- Challenge creation/editing, rounds/cards, task/media assignments, round shuffle and cross-round card shuffle.
- Random Challenge generation with task list, selected media pool and completion media.
- Basic gameplay and finish screen.
- Full/challenges-only/media-only `.challenge` ZIP export and additive restore.
- Android v14 formatVersion 3 backup metadata and media paths are used for compatibility. The browser writes uncompressed ZIP entries (valid ZIP method 0) and reads stored or DEFLATE ZIP entries.

## Not yet ported from Android v14

This is a first browser foundation, not a claim of full feature parity. Remaining work includes the full instruction-screen editor, card-back/logo/task-background customization, all per-card countdown/pace cue controls, exact GIF one-play behavior, advanced transition settings, and a full UI/backup stress test with large media libraries. The Android app remains the stable version while these are added.

## Storage and backups

Browser data is local to the browser profile/device. Clearing site data or browser storage can erase it. Export a full `.challenge` backup regularly. A full backup can be moved to another browser/device and restored there. GitHub Pages hosts only the application files; user media and challenge data are never sent to GitHub.
