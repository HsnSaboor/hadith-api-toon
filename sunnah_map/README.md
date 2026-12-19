# sunnah.com ↔ our hadith numbers

sunnah.com and this dataset count hadiths differently:

- **sunnah.com (Muslim)** prints the *edition* number and splits repeat narrations with a letter: `298a`, `298b` share base `298`; a hadith with a single narration has no letter (`294`). Base numbers run 1-3033 across the 57 books. Each entry also has an "In-book reference" (`Book B, Hadith H`).
- **sunnah.com (Bukhari)** numbers are already plain 1-7563, plus 26 lettered alternates (`402b`, `1390c`).
- **This dataset** stores `hadithnumber`:
  - Bukhari: the sunnah.com number itself (plus combined labels such as `272, 273`, `5709-5712`).
  - Muslim: a sequential entry index 1-7563 over all entries, so `muslim:298a` is our 689 and `muslim:298b` is our 690.

Note: sunnah.com's Muslim in-book numbering ends at about 7371 entries, while this dataset has 7563 rows - our data carries roughly 190 extra entries relative to the site, so sunnah.com numbers and ours cannot be converted with a formula, only looked up.

## Files

| file | contents |
|---|---|
| `bukhari.toon` | `sunnah,ours` - complete (7589 entries = 7563 numbers + 26 lettered alternates). |
| `muslim.toon` | `sunnah,ours,confidence` - 7232 entries, each validated by text against sunnah.com's own page for that number. `exact` = taken from the printed-edition number embedded in the upstream source; `inferred` = aligned from sunnah.com's ordered page text. |
| `muslim_unresolved.toon` | the 331 Muslim entries with no reliable label, with the nearest mapped labels around them. |
| `muslim_unnumbered.toon` | the 84 Introduction entries that have **no hadith number on sunnah.com** (prose blocks), so there is nothing to map them to. |

## Usage

```
python3 sunnah_map/resolve.py muslim:298a      # -> our 689 (editions/muslim/sections/3.toon)
python3 sunnah_map/resolve.py bukhari:402b      # -> our 402b
python3 sunnah_map/resolve.py --ours muslim 689 # -> 298a
```

## Provenance / caveats

- Bukhari: sunnah.com's own book ranges (97 books, 1-7563) match ours exactly; `bukhari:402b` was checked against the live page.
- Muslim: sunnah.com's book ranges and the anchors `222a`=532, `298a`=689, `298b`=690, `3033a`=7562, `3033b`=7563 were checked against the live site. The rest comes from the edition numbers in `scripts/cache/eng-muslim.min.json`, aligned against the per-book hadith listings pulled from sunnah.com (`/muslim/1..56`, `/muslim/introduction`).
- sunnah.com's own listings are not fully consistent (missing entries, cross-references to other books, labels that skip letters such as `594a,594b,594c,594e`), which is why some entries remain unresolved.

## The Introduction (our 1-92)

The Introduction page on sunnah.com holds 91 Arabic blocks but numbers only 8 of them (`1`, `2`, `3`, `4a`, `4b`, `5`, `6`, `7`); the rest are unnumbered prose. This dataset numbers every block sequentially, which is why our numbering runs ahead of sunnah.com's from the very first hadith. The 8 numbered ones are mapped (`1`=2, `2`=3, `3`=4, `4a`=5, `4b`=6, `5`=7, `6`=8, `7`=16), and the other 84 rows are listed in `muslim_unnumbered.toon` - they have no sunnah.com number to open.
