# alqurandata

Static on-demand data packs for the Al-Quran Android app, served via GitHub Releases.

Current release: `data-v1`

Assets in release `data-v1`:
- `madani_1441h.zip` — 604 King Fahd Complex 1441H pages (`001.svg.gz`..`604.svg.gz` + `001.json`..`604.json`)
- `hadith_core.db.gz` — Compressed Sahih al-Bukhari & Sahih Muslim SQLite database
- `quran_translations_catalog.json` + 123 flattened `quran-tr_<id>.json.gz` editions (`en.sahih` is built into the APK)
- `hadith_translations_catalog.json` + 14 flattened `hadith-tr_<id>.json.gz` editions
- `manifest.json` — Release index with URLs, byte sizes, and SHA-256 checksums

Audio recitations continue streaming from existing public audio CDNs.
