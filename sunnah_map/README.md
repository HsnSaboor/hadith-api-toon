# sunnah.com ↔ our hadith numbers

sunnah.com and this dataset count hadiths differently:

- **sunnah.com (Muslim)** prints the *edition* number and splits repeat narrations with a letter: `298a`, `298b` share base `298`; a hadith with a single narration has no letter (`294`). Base numbers run 1-3033 across the 57 books.
- **sunnah.com (Bukhari)** numbers are already plain 1-7563, plus 26 lettered alternates (`402b`, `1390c`).
- **This dataset** stores `hadithnumber`:
  - Bukhari: the sunnah.com number itself (plus combined labels such as `272, 273`, `5709-5712`).
  - Muslim: a sequential entry index 1-7563 over all sunnah.com entries (lettered parts counted one by one), which is why `muslim:298a` is our 689 and `muslim:298b` is our 690.

## Files

| file | contents |
|---|---|
| `bukhari.toon` | `sunnah,ours` - complete (7589 entries = 7563 numbers + 26 lettered alternates). |
| `muslim.toon` | `sunnah,ours,confidence` - 7030 entries. `exact` = taken from the printed-edition number embedded in the upstream source; `inferred` = filled from sequence position. |
| `muslim_unresolved.toon` | the 533 Muslim entries with no reliable label, with the nearest mapped labels around them. |

## Usage

```
python3 sunnah_map/resolve.py muslim:298a      # -> our 689 (editions/muslim/sections/3.toon)
python3 sunnah_map/resolve.py bukhari:402b      # -> our 402b
python3 sunnah_map/resolve.py --ours muslim 689 # -> 298a
```

## Provenance / caveats

- Bukhari: sunnah.com's own book ranges (97 books, 1-7563) match ours exactly, and `bukhari:402b` was checked against the live page.
- Muslim: sunnah.com's book ranges, and the anchors `222a`=532, `298a`=689, `298b`=690, `3033a`=7562, `3033b`=7563 were checked against the live site. The remaining rows come from the edition numbers in `scripts/cache/eng-muslim.min.json` aligned against the per-book hadith listings on sunnah.com.
- The 533 unresolved rows are the Introduction (our 1-92) and stretches where sunnah.com's book listing was incomplete. They can be closed by walking sunnah.com's next/prev links.
