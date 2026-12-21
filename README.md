# AuraPlayer Originals - Song & Cover CDN

Public media hosting repository for AuraPlayer Android and AuraPlayer PC (by sez / @im_sahil_sez).

> Only upload original songs or music you have full rights/permission to distribute.

## Folders

- `songs/` - Audio files (`.m4a` or `.mp3`, recommended 160 kbps AAC `.m4a`, under 20 MB per file)
- `covers/` - Cover artwork (`.jpg`, `.png`, or `.webp`, recommended 500x500 px, under 500 KB)
- `catalog.json` - Optional backup index

## How to Upload a New Song (Live on Android + PC)

1. Rename files cleanly (lowercase, hyphens, no spaces): `raat-ki-baatein.m4a` and `raat-ki-baatein.jpg`.
2. Open `songs/` on GitHub -> Add file -> Upload files -> Commit changes.
3. Open `covers/` on GitHub -> Add file -> Upload files -> Commit changes.
4. Build your fast jsDelivr CDN URLs:
   - Audio URL: `https://cdn.jsdelivr.net/gh/sahilsahilhusainnh88gzb-netizen/auraplayer-songs@main/songs/<filename>.m4a`
   - Cover URL: `https://cdn.jsdelivr.net/gh/sahilsahilhusainnh88gzb-netizen/auraplayer-songs@main/covers/<filename>.jpg`
   - Raw fallback: `https://raw.githubusercontent.com/sahilsahilhusainnh88gzb-netizen/auraplayer-songs/main/songs/<filename>.m4a`
5. Open Aura Admin APK (or Firebase Firestore `/songs`) and create a document with `title`, `artist`, `artistIg` (optional), `album`, `language`, `year`, `duration` (seconds), `imageUrl`, `audioUrl`, and `status: "approved"`.
6. Save - the song goes live immediately on both AuraPlayer Android and AuraPlayer PC without rebuilding either app.

## Updating an Existing Song

- Upload the new audio/cover with a new filename (example: `raat-ki-baatein-v2.m4a`) so the CDN serves the new file immediately without cache delay.
- Update `audioUrl` / `imageUrl` in Aura Admin APK or Firestore `/songs/{songId}`.
- For files larger than 20 MB, upload as a GitHub Release asset instead of inside `songs/`.