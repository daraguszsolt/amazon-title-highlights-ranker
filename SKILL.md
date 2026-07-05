---
name: amazon-title-highlights-ranker
description: >
  Rank individual keywords (single words) for Amazon's new 75-character title and 125-character
  Item Highlights fields (policy effective July 27, 2026), using SQP ASIN-level reports and a
  Search Term Report. Use this skill whenever the user mentions title optimization, the 75-character
  title limit, Item Highlights, title rewrite, "title ranker", word-level keyword ranking,
  splitting keywords between title and highlights, or uploads SQP ASIN-level report(s) together
  with a Search Term Report for one product. Also trigger on phrases like "rank the words for the
  title", "which words go in the title", "title vs highlights", or "new title policy".
---

# Amazon Title & Item Highlights Word Ranker

## Purpose

Given SQP ASIN-level report(s) and a portfolio/campaign-filtered Search Term Report for **one product**,
rank individual words by importance and allocate them into three pools:
**Title (75 chars)**, **Item Highlights (125 chars)**, and **Leftover** (backend/bullets material).

The output is a **recommendation** — the human always makes the final title/highlights decision.

Core logic: a word's importance is measured primarily by **how many converting search queries it
appears in** (frequency), refined by the **total conversions** (SQP purchases + STR orders)
of those queries, at a fixed **3:1 weight ratio in favor of frequency**.

---

## Workflow — follow this exact step order

### Step 1 — Ask intake questions

Ask the user (one message, all questions together):

> 1. How many variations does this product have?
> 2. Is the product's advertising organized in **portfolios**? If yes, what is the portfolio name for this product? If not, which **campaign name(s)** cover this product?
> 3. What is your **brand name**? (used to filter branded terms out)
> 4. What is the product name? (used for sheet name and output filename)

**Wait for answers. Do not proceed until received.**

### Step 2 — Request the input files

Based on the variation count:

- **Fewer than 4 variations** → ask for **1 SQP ASIN-level report** for the top ASIN
- **4 or more variations** → ask for **ceil(variations ÷ 2)** SQP ASIN-level reports for the top ASINs
  (e.g., 7 variations → 4 reports; 4 variations → 2 reports)

Always also ask for the **Search Term Report** (STR). Remind the user to pull it for the **longest available period (65 days)**.

**Wait for all files. Do not proceed until received.** If the user uploads fewer SQP reports
than recommended, warn them once, then proceed with what was provided.

### Step 3 — Parse and merge inputs

#### SQP ASIN-level report parsing

Amazon Brand Analytics SQP exports typically have a metadata line in row 0
(e.g., `"ASIN"="B0XXXXXXX" "Reporting Range"=...`). Detect: if the first row does not
contain a `Search Query` cell, skip one row (`skiprows=1`).

Column resolution (names vary slightly by export locale/version — match case-insensitively, by "contains"):

| Needed value | Column name candidates |
|---|---|
| Query | `Search Query` |
| Market search volume | `Search Query Volume` |
| Your purchases | `Purchases: ASIN Count` (the ASIN's own purchases in ASIN-level view). If column cannot be resolved, list available columns and ask the user. |

Normalize queries: lowercase, strip, collapse internal whitespace.

**Merge rule across multiple SQP reports** (critical, do not deviate):

```python
merged = {}
for report in sqp_reports:
    for row in report:
        q = normalize(row.query)
        if q not in merged:
            merged[q] = {"volume": row.volume, "sqp_purchases": row.purchases}
        else:
            merged[q]["sqp_purchases"] += row.purchases   # SUM purchases
            # volume: keep first value (market-level, identical) — do NOT sum
```

Sanity check: if the same query shows materially different volumes across reports (>10% difference),
the reports likely cover different date ranges — warn the user and use the max.

#### Search Term Report parsing

Sponsored Products Search Term Report (Excel or CSV). Column candidates:

| Needed value | Column name candidates |
|---|---|
| Search term | `Customer Search Term` |
| Orders | `7 Day Total Orders (#)`, `7 Day Total Orders`, `Orders`, `14 Day Total Orders (#)` |
| Portfolio | `Portfolio name` |
| Campaign | `Campaign Name` |

Filtering:
1. If the user gave a portfolio name → keep rows where `Portfolio name` contains it (case-insensitive).
2. If campaign name(s) → keep rows where `Campaign Name` contains any given name.
3. Drop ASIN-targeting terms: regex `^b0[a-z0-9]{8}$` on the search term.
4. Aggregate: `groupby(search term).orders.sum()`.

#### Build the query universe

Union of SQP queries and filtered STR search terms (lowercased, trimmed):

```
universe[q] = {
    volume: from SQP or None,
    sqp_purchases: int (0 if absent),
    str_orders: int (0 if absent),
}
```

### Step 4 — Filter queries by conversion

Keep only queries with **at least 1 conversion from either source**:
`SQP purchases ≥ 1 OR STR orders ≥ 1`. Discard the rest before any counting.

Report to the user: how many queries survived the filter, out of how many total.

### Step 5 — Tokenize and clean

1. Lowercase, replace hyphens with spaces, strip possessives (`dog's` → `dog`),
   strip all remaining punctuation. Collapse internal whitespace.
2. **Multi-word units**: identify obvious compound units that must stay together —
   dog breed names ("french bulldog", "golden retriever"), and similar inseparable pairs
   relevant to the product's niche. Only merge pairs where both words nearly always
   co-occur in the data (co-occurrence ratio > ~80% in the filtered queries).
   Apply merging BEFORE splitting: replace known units with an underscored placeholder
   (`french bulldog` → `french_bulldog`), split on spaces, restore the space in display.
   List all merged units in the final output so the user can audit them.
3. **Stopword removal**: remove filler words — `a, an, the, of, for, to, in, on, at, by,
   with, and, or, from, your, my, is, it, this, that, per, size` plus any other clear
   fillers found in the data. Never remove attribute words (colors, sizes like small/large/xl, materials).
4. **Singular/plural merge**: merge forms using suffix rules + irregular map — do NOT use
   an aggressive stemmer (never merge "waterproof"/"waterproofing" or "walking"/"walk").
   - `-ies` → `-y` (puppies→puppy)
   - `-sses`, `-shes`, `-ches`, `-xes` → strip `es`
   - trailing `-s` (word length > 3, not ending `ss`, not ending `us`) → strip `s`
   - Irregulars map: `feet→foot, teeth→tooth, mice→mouse, geese→goose, children→child, men→man, women→woman, mens→man, womens→woman`
   - After merging, display form = variant with higher query frequency; keep all variants for the output column.
   - Watch for false-friend merges (e.g., glass/glasses) — when uncertain, keep separate and flag.
   - Do NOT merge across these rules (no stemming of -ing/-ed/-er forms).
5. **Branded terms**: identify all brand terms — the user's own brand (from Step 1) AND
   competitor brand names detected in the queries. Present the detected brand list to the user:
   > "I identified these as branded terms and will exclude them: [...]. Confirm, or adjust the list."
   **Wait for confirmation.** Remove all confirmed branded terms from the ranking entirely.

### Step 6 — Score each word

For each remaining word (or multi-word unit):

- **Frequency (F)** = number of filtered queries containing the word (counted once per query)
- **Total Conversions (C)** = sum of (SQP purchases + STR orders) across all filtered queries
  containing the word. Each query's conversions are summed from both data sources.
- Normalize both F and C to a 0–100 scale within this product (min-max normalization).
- **Final Score = (3 × F_norm + 1 × C_norm) / 4**

```python
for word, queries in word_index.items():
    F = len(queries)
    C = sum(q.sqp_purchases + q.str_orders for q in queries)

F_norm = 100 * (F - F_min) / (F_max - F_min)   # guard div-by-zero: if max==min, all = 100
C_norm = 100 * (C - C_min) / (C_max - C_min)
score  = (3 * F_norm + 1 * C_norm) / 4
```

Flags:
- Words appearing in **fewer than 3 queries** → flag **"Low confidence"** (keep in list, do not exclude)

Sort descending by Final Score. Ties broken by raw frequency, then raw total conversions.

### Step 7 — Allocate into pools by rank

Walk down the ranked list and assign each word to a pool based on cumulative character count
(word length + 1 separator space per additional word). **Track the running character total**
after each word is added — this is displayed in the "Chars Used" column (e.g., `12/75`):

1. **Title pool** — fill until adding the next word would exceed **75 characters**
2. **Item Highlights pool** — continue filling until the next word would exceed **125 characters**
3. **Leftover pool** — everything else (backend search terms / bullet material); no chars tracking

```python
def allocate(ranked_words):
    pools, used, chars_used = {}, {"title": 0, "highlights": 0}, {}
    for w in ranked_words:
        L = len(w.display)
        cost_t = L if used["title"] == 0 else L + 1
        cost_h = L if used["highlights"] == 0 else L + 1
        if used["title"] + cost_t <= 75:
            pools[w] = "Title"; used["title"] += cost_t
            chars_used[w] = f"{used['title']}/75"
        elif used["highlights"] + cost_h <= 125:
            pools[w] = "Highlights"; used["highlights"] += cost_h
            chars_used[w] = f"{used['highlights']}/125"
        else:
            pools[w] = "Leftover"
            chars_used[w] = ""
    return pools, chars_used
```

Do NOT reserve characters for the brand name — the full 75 is available to the ranked words.
For multi-word units, count their full length including the internal space.

Note: once the title pool can no longer fit a word, do NOT skip ahead to fit a shorter
lower-ranked word into the title — rank order is strict. The first word that doesn't fit
in the title starts filling highlights; the first that doesn't fit highlights goes to leftover,
and all subsequent words go to leftover regardless of length (strict rank order, no repacking).

### Step 8 — Generate Excel output

One sheet, product name as sheet name. Columns:
`Rank | Word | Variants Merged | Pool | Chars Used | Frequency | Total Conversions | Conversion Score | Final Score | SQP Purchases | STR Orders | Flags`

**Display order: group all words of the same pool together** — all Title words first, then all
Highlights, then all Leftover. Within each pool, preserve the original rank order. The Rank
column retains the global score-based rank (so Title might show ranks 1–11, 14 if rank 12–13
were allocated to Highlights). Each pool divider row appears exactly once.

```python
pool_order = {"Title": 0, "Highlights": 1, "Leftover": 2}
display_data = sorted(word_data, key=lambda w: (pool_order[w.pool], w.rank))
```

Include a summary block: total queries analyzed, queries after filter, character usage of
each pool, list of multi-word units applied, list of excluded branded terms, scoring formula note.

#### Output file spec

- Filename: `Title_Ranker_[ProductName]_[YYYY-MM-DD].xlsx` (today's date, hyphenated)
- Single sheet, named after the product (max 31 chars, strip invalid sheet chars)
- Font: Arial throughout

#### Brand colors (organization standard — always use)

| Purpose | Hex |
|---|---|
| Primary header fill | `344D79` (dark blue) |
| Header text | `FFFFFF` |
| Title pool accent | `FFC054` (amber) |
| Highlights pool accent | `D8FF7A` (light green) |
| Leftover pool accent | `D1D1D1` (grey) |
| Body text | `020202` |
| Secondary/flag text | `757575` |

#### Summary block (rows 1–8, merged across columns A–L)

```
A1: [Product Name] — Title & Highlights Word Ranking     (bold, 14pt, color 344D79)
A2: Generated: YYYY-MM-DD
A3: Queries in universe: N   |   After ≥1 conversion filter: M
A4: Title pool: X words, Y/75 characters used
A5: Highlights pool: X words, Y/125 characters used
A6: Multi-word units applied: [list or "none"]
A7: Branded terms excluded: [list or "none"]
A8: Scoring: 3× Frequency + 1× Total Conversions (SQP Purchases + STR Orders)   (italic, color 757575)
```

#### Data table (starting row 10)

Header row: fill `344D79`, font white bold, thin bottom border.

| Col | Header | Format |
|---|---|---|
| A | Rank | integer |
| B | Word | display form; multi-word units shown with space |
| C | Variants Merged | e.g., "dog / dogs" or blank |
| D | Pool | Title / Highlights / Leftover |
| E | Chars Used | cumulative chars after this word, e.g., "12/75" or "34/125"; blank for Leftover. Font: bold, color 344D79 |
| F | Frequency | integer — number of queries containing the word |
| G | Total Conversions | `#,##0` — sum of (SQP purchases + STR orders) across containing queries |
| H | Conversion Score | 0.0 format — min-max normalized conversions (0–100) |
| I | Final Score | 0.0 format — (3 × F_norm + 1 × C_norm) / 4 |
| J | SQP Purchases | integer — summed over containing queries |
| K | STR Orders | integer — summed over containing queries |
| L | Flags | "Low confidence" or blank (font color 757575, italic) |

#### Pool separation

Insert a bold section divider row before each pool with fill matching the pool accent color:
- "— TITLE POOL (75 chars) —"
- "— ITEM HIGHLIGHTS POOL (125 chars) —"
- "— LEFTOVER (backend / bullets) —"

Pool cell fills (lightened): Title `FFF0CC`, Highlights `EFFFD1`, Leftover `EBEBEB`.

#### Column widths

A: 6, B: 22, C: 20, D: 14, E: 13, F: 11, G: 18, H: 16, I: 12, J: 13, K: 11, L: 20

Freeze panes at the header row.

All values are computed in Python and written as values (no Excel formulas needed —
this is a static analysis snapshot, not a living model).

### Step 9 — Offer next actions

- "Want me to move any word between pools or exclude something?"
- "Should I re-run with a different conversion floor (e.g., ≥2)?"
- "Want a draft title assembled from the Title pool words?"

---

## Edge cases

- **No STR rows match the portfolio/campaign name**: show the available portfolio/campaign
  names found in the file and ask the user to pick.
- **Product not advertised / no STR provided**: proceed with SQP only; conversions = SQP purchases.
- **Filter empties the list** (new launch, no conversions): warn the user —
  "Insufficient conversion data. I can re-run using clicks or cart-adds as the qualifier instead."
  Wait for their choice.
- **Same word in different casing/spacing**: normalize before counting (lowercase, single spaces).
