# TikTok Watch-History Donation Page

Static page for the *Algorithmic Attitudes* study, hosted free on GitHub Pages.

What a participant does: **select their TikTok file → tap Send → enter the raffle.**

What the page does, all in the participant's browser:

1. Reads `rid` and `sid` from the link (`?rid=...&sid=12345`), or asks for the 5-digit study ID.
2. Opens the TikTok export **on their device**: either format TikTok offers (TXT or JSON), as the whole `.zip`, a `.json`, or the watch-history `.txt`. TXT is converted into the JSON structure, so both formats produce identical rows. In a TXT export, only files named Watch/Browsing History are opened; messages and searches are never read.
3. Keeps only video IDs and watch times from the watch-history section. Messages, searches, favorites, profile, and username are never kept or sent.
4. Shows a count and a **Send** button. "Review or remove videos" opens an optional list.
5. Sends the filtered rows to a Google Apps Script receiver, which saves a CSV into a private Google Drive folder. Large histories go in chunks of 50,000 rows, with up to 3 automatic retries.

GitHub stores no data. The receiver can only **add** files to one folder; nobody can read through it.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The donation page |
| `extract.js` | Extraction logic |
| `apps-script/Code.gs` | The Google receiver (paste into Apps Script) |
| `vendor/` | JSZip 3.10.1 (MIT), bundled so no outside server sees visitors |
| `test/` | `node test/test.js`, `node test/apps-script-test.js`, and `node test/browser-test.js` (full page; needs `npm i playwright jszip`) |

Saved files are named `<sid>_<rid>_<UTC time>_part1of1.csv`, with columns `rid, sid, video_id, watched_at`.

