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
| `muslim.toon` | `sunnah,ours,confidence` - 7357 entries, each validated by text against sunnah.com's own page for that number. `exact` = taken from the printed-edition number embedded in the upstream source; `inferred` = aligned from sunnah.com's ordered page text. |
| `muslim_unresolved.toon` | the 206 Muslim entries with no reliable label, with the nearest mapped labels around them. |

## Usage

```
python3 sunnah_map/resolve.py muslim:298a      # -> our 689 (editions/muslim/sections/3.toon)
python3 sunnah_map/resolve.py bukhari:402b      # -> our 402b
python3 sunnah_map/resolve.py --ours muslim 689 # -> 298a
```

## Provenance / caveats

- Bukhari: sunnah.com's own book ranges (97 books, 1-7563) match ours exactly; `bukhari:402b` was checked against the live page.
- Muslim: sunnah.com's book ranges and the anchors `222a`=532, `298a`=689, `298b`=690, `3033a`=7562, `3033b`=7563 were checked against the live site. The rest comes from the edition numbers in `scripts/cache/eng-muslim.min.json`, aligned against the per-book hadith listings pulled from sunnah.com (`/muslim/1..56`, `/muslim/introduction`).
- hadithunlocked.com's JSON export carries sunnah.com's label sequence; aligning it against our rows
  resolves most of the map, but its Introduction section is incomplete, so a few early entries stay unmapped.
- the Sunnah Source API (sunnahsource.org) also exposes Muslim with a/b labels (7459 entries);
  its sequence is ordered by label and merges some parts, so it only contributed a few extra rows.
- sunnah.com's own listings are not fully consistent (missing entries, cross-references to other books, labels that skip letters such as `594a,594b,594c,594e`), which is why some entries remain unresolved.

## Lookup snippet

`resolve.py` is kept out of git by the repo's `*.py` ignore rule, so here is the logic inline:

```python
import csv, io, re

def read_toon(path):
    txt = open(path, encoding="utf-8").read()
    m = re.match(r"^[a-zA-Z_]+\[\d+\]\{([^}]*)\}:\n", txt)
    cols = m.group(1).split(",")
    return [dict(zip(cols, r)) for r in csv.reader(io.StringIO(txt[m.end():]), quotechar='"', doublequote=True) if r]

MAP = {r["sunnah"]: r["ours"] for r in read_toon("muslim.toon") if r.get("ours")}

def resolve(ref):                      # ref like "298a" or "muslim:298a"
    num = ref.split(":")[-1]
    if num in MAP:
        return MAP[num]
    # not mapped: fall back to the neighbours
    target = (int(re.match(r"\d+", num).group()), ord(num[-1]) - 96 if num[-1].isalpha() else 1)
    def pos(l):
        m = re.match(r"(\d+)([a-z]?)$", l)
        return (int(m.group(1)), ord(m.group(2)) - 96 if m.group(2) else 1)
    entries = sorted((pos(l), n, l) for l, n in MAP.items())
    prev = [e for e in entries if e[0] < target]
    nxt = [e for e in entries if e[0] > target]
    if prev and nxt and int(nxt[0][1]) - int(prev[-1][1]) == 2:
        return str(int(prev[-1][1]) + 1)      # exactly one row in between
    return None                              # show nearest match instead
```

`python3 sunnah_map/resolve.py muslim:450` prints the neighbours and infers our 1007, because exactly one row sits between `449` (our 1006) and `450b` (our 1008).
