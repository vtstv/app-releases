# Murr Studio — Central Release Hub & Auto-Update Guide (`vtstv/app-releases`)

This document describes the standardized release hub hosted at **`https://github.com/vtstv/app-releases`** so every Murr Studio app (Android, desktop, CLI, etc.) shares one central distribution, auto-update, concise changelog, and website showcase pipeline (`https://apps.murr.li`).

---

## 1. Repository Layout (`vtstv/app-releases`)

- `catalog.json` — Root registry consumed by **`https://apps.murr.li`** to render the app showcase cards, icons, latest version badges, concise changelogs, and direct installer downloads without hitting GitHub API rate limits.
- `apps/<appId>/latest.json` — Lightweight per-app update feed fetched directly by the app's in-app updater via `https://raw.githubusercontent.com/vtstv/app-releases/main/apps/<appId>/latest.json`.
- `apps/<appId>/icon.png` — Optional 512×512 app icon used by `apps.murr.li`.
- **GitHub Releases (`tag`: `<appId>-v<versionName>`, e.g. `qrcode-v1.5.3`)** — Hosts compiled binaries (`*.apk`, `.exe`, `.dmg`, `.AppImage`) and `SHA256SUMS.txt`. Heavy binaries never bloat Git history.

---

## 2. Per-App Update Feed (`apps/<appId>/latest.json`)

```json
{
  "schemaVersion": 1,
  "appId": "qrcode",
  "name": "MurrQR",
  "packageName": "com.murr.qrcode",
  "channel": "stable",
  "tagName": "qrcode-v1.5.3",
  "versionName": "1.5.3",
  "versionCode": 10,
  "minSdk": 24,
  "publishedAt": "2026-12-09T10:30:00Z",
  "changelog": "- Short user-facing bullet 1\n- Short user-facing bullet 2",
  "changelogs": {
    "en": "- Short English user bullet 1\n- Short English user bullet 2",
    "ru": "- Короткий пункт для пользователя 1\n- Короткий пункт для пользователя 2"
  },
  "assets": {
    "apk": {
      "name": "MurrQR-v1.5.3-b10-release.apk",
      "url": "https://github.com/vtstv/app-releases/releases/download/qrcode-v1.5.3/MurrQR-v1.5.3-b10-release.apk",
      "sizeBytes": 24255794,
      "sha256": "..."
    }
  },
  "sha256SumsUrl": "https://github.com/vtstv/app-releases/releases/download/qrcode-v1.5.3/SHA256SUMS.txt",
  "releaseUrl": "https://github.com/vtstv/app-releases/releases/tag/qrcode-v1.5.3"
}
```

### Multi-Platform Asset Keys
For cross-platform projects, store each platform binary under `assets`:
- Android: `assets.apk`
- Windows: `assets.windows` (`.exe` / `.msi`)
- macOS: `assets.macos` (`.dmg`)
- Linux: `assets.linux` (`.AppImage` / `.deb`)

---

## 3. Concise User-Facing Changelog Rules

1. Write **3–5 short bullets max** describing **what improved for the user** (features, reliability, speed, visual polish, bug fixes).
2. Omit internal details (`spotless`, dependency bumps, `versionCode`, ProGuard rules, commit hashes, raw URLs, or SHA256 hex strings inside the changelog text).
3. Strip Markdown syntax (`##`, `**`, links) on the client before rendering in plain text UI widgets.
4. Provide localized summaries in `changelogs` (`en`, `ru`, `de`, etc.) with `en` / `changelog` fallback.

---

## 4. Client Update Flow (Android)

1. Check `https://raw.githubusercontent.com/vtstv/app-releases/main/apps/<appId>/latest.json` (`Cache-Control: no-cache`).
2. Fallback if 404/unavailable: query `https://api.github.com/repos/vtstv/app-releases/releases?per_page=25` and select the first non-draft, non-prerelease item whose `tag_name` starts with `<appId>-v`.
3. Compare semantic version `(major, minor, patch)` + optional `build` / numeric `versionCode`.
4. Display version badge, APK size, and concise localized changelog.
5. Download APK to `cacheDir/updates/`, verify **SHA-256** against `assets.apk.sha256` (or `SHA256SUMS.txt`), and install via `PackageInstaller` (`REQUEST_INSTALL_PACKAGES` permission checked up front).

---

## 5. Website Showcase Consumption (`apps.murr.li`)

```ts
const CATALOG_URL =
  "https://raw.githubusercontent.com/vtstv/app-releases/main/catalog.json";

const res = await fetch(CATALOG_URL, { cache: "no-store" });
const catalog = await res.json();
// catalog.apps[] provides: id, name, tagline, platforms, iconUrl,
// latest.versionName, latest.downloadUrl, latest.sizeBytes, latest.changelog
```

---

## 6. Copy-Paste Prompt for Other Murr Studio Projects

> Integrate this project with the central Murr Studio release hub at `https://github.com/vtstv/app-releases` (keeping source code in the project's own repository while publishing binaries and update metadata to `vtstv/app-releases`).
>
> Implement the following:
> 1. **App Identity (`<appId>`):** Assign a unique lowercase `appId` (for example `<APP_ID>`). Name GitHub Release tags in `vtstv/app-releases` as `<appId>-v<version>` (so multiple apps never collide in the shared repository).
> 2. **Per-App Update Manifest & Central Catalog:** During release publishing, upload the signed binary + `SHA256SUMS.txt` to a GitHub Release tagged `<appId>-v<version>` in `vtstv/app-releases`, update `apps/<appId>/latest.json` (with `versionName`, `versionCode`/build, `assets`, `sha256`, `publishedAt`, and concise `changelog` + localized `changelogs`), and upsert this app's card metadata (`id`, `name`, `tagline`, `platforms`, `iconUrl`, `sourceRepo`, `manifestUrl`, `latest`) in `catalog.json` so `https://apps.murr.li` can display all apps automatically.
> 3. **Seamless In-App Auto-Updater:** Query `https://raw.githubusercontent.com/vtstv/app-releases/main/apps/<appId>/latest.json` first (with `Cache-Control: no-cache`) and fall back to `https://api.github.com/repos/vtstv/app-releases/releases?per_page=25` filtered by tag prefix `<appId>-`. Compare semantic version and numeric build/versionCode, show the available version, file size, and concise changelog, download to app cache, verify SHA-256 before installing, and hand off to the native OS installer (`PackageInstaller` on Android / platform updater on desktop). Keep Play Store or sandboxed store flavors strictly free of self-update code and network permissions.
> 4. **Concise User-Facing Changelog Generation:** Automatically generate a short changelog (3–5 bullet points max) from recent changes focused purely on user-visible improvements and fixes—stripping commit prefixes (`feat:`, `fix:`, `chore:`, `build:`), build/lint noise, SHA hashes, and Markdown clutter, with client-side cleanup as a safeguard.
