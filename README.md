# OSW Themes

Public watchface catalog for the OSW companion app (Oraimo Watch 2R).
This repo contains only theme files: `.bin` watchfaces, preview PNGs,
and `manifest.json`. No source code.

Stable manifest URL (never changes):

https://raw.githubusercontent.com/hassan0765764/osw-themes/main/manifest.json

## Add a theme

1. Upload `<id>.bin` and `<id>.png` (preview) to this repo root.
2. Add an entry to `manifest.json`:
   `{"id": "<id>", "name": "واجهة <id>", "file": "<id>.bin", "preview": "<id>.png", "size": <bytes>}`
3. Commit. The app picks it up on the next list refresh — no app update needed.
