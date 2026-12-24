# A company's story — Tarangini Packaging Private Limited

A take-home project for the FileSure AI Builder internship. One page that turns one made-up
company's MCA filings into a story a business owner can read in a minute: what happened year by
year, how revenue and profit moved, and every place the raw data would mislead you if you read it
straight.

**Live page:** https://snehauppula.github.io/filesure-company-story/
**Code:** https://github.com/snehauppula/filesure-company-story
**Data:** `data/filings.json`, exactly as supplied by FileSure
(https://careers.filesure.in/public/data/filings.json). The file itself says the company and every
figure are made up.

---

## What is here

```
index.html          the whole site: markup, styles, the reading logic, one embedded copy of the data
data/filings.json   the supplied filings, untouched
ai-chats/           the AI conversations behind this build (see ai-chats/README.md)
README.md           this file
```

`index.html` is self-contained on purpose. The data FileSure supplied is embedded in it, so the page
works when opened as a file, from GitHub Pages, from Netlify, from anywhere, with no build step, no
dependencies and no fetch that can fail. The `data/` copy is there so the source is readable next to
the code, and the page also accepts a file of the same shape through **Load a file** at the bottom.

## The reading rules

Every number on the page is computed from the filings in the browser at load. Nothing is typed in by
hand, so the page cannot drift from its data.

1. **One unit, everywhere.** Accounts are filed in rupees, lakhs and crores, sometimes in the same
   company's consecutive years. Each filing's own `unit` field converts it to ₹ crore before anything
   is compared, charted or summed. The as-filed number stays visible in the table under the chart.
2. **One row per year.** Rows are de-duplicated on id, form, date and figures. Where a financial year
   was filed twice, the later filing wins and the earlier one is kept in the table, marked *revised*.
3. **Missing is not zero.** A year with no accounts filing gets no bar and no carried-forward figure.
   Late-but-filed is kept apart from not-filed: each accounts filing is checked against the 30 October
   due date that follows its year end.
4. **Judgements are visible.** Where the data cannot be read straight, the page re-reads it, marks the
   spot in amber and says why in the section *What the data gets wrong*. It never silently corrects a
   figure.

## Every problem in the data, and how it is handled

| # | Problem | Where it shows | How the page handles it |
|---|---------|----------------|-------------------------|
| 1 | The unit changes across years: rupees (FY2016-17), lakhs (FY2017-18 to FY2019-20), crores (FY2022-23), lakhs again (FY2023-24, FY2024-25) | Chart, table, every money figure | Converted to ₹ crore from each filing's own `unit` before use; the raw number is printed in the table |
| 2 | FY2023-24 revenue is filed in lakhs (8.91) but only makes sense in crores: as filed it is a 99% fall and then a 126-fold jump, with profit still positive | Amber bar, `unit` flag, problem 2 | Re-read in the unit that fits the years either side (crores → ₹8.91 cr); both numbers shown; the rule and the reasoning are stated on the page |
| 3 | The same filing, `S1081`, appears twice with identical figures, dated `29/10/2019` and `2019-10-29` | Problem 3, filings count | Both date formats parsed to the same day; identical rows counted once |
| 4 | FY2021-22 accounts were filed twice: `S1166` (revenue ₹4.03 cr, profit ₹0.32 cr) and `S1171`, marked *Revised* (₹4.13 cr, ₹0.30 cr) | Table (*revised* flag), problem 4, year row | The later filing wins; the replaced figures stay visible in the table |
| 5 | The ₹1.20 cr loan from Sample Bank is registered on 20 Jan 2020 and shown repaid on 30 Jun 2019 — 204 days before it existed | Problem 5, FY2019-20 row | Both dates shown as filed; the loan is not netted to zero; labelled a chronology conflict, not a repayment |
| 6 | Two directors change on one day: Arvind Rao leaves and Farah Khan joins on 2 Dec 2020 | Problem 6, FY2019-20 row | Shown as one swap in date order, with both names |
| 7 | No annual return for 5 of the 8 years with accounts (FY2018-19, FY2019-20, FY2021-22, FY2023-24, FY2024-25); no accounts at all for FY2020-21 | Problem 7, year list, chart note | Gaps are shown as gaps; the year list says which years have no return |
| 8 | FY2019-20 accounts were filed 12 Jan 2021, 74 days after the 30 October 2020 due date; FY2021-22 was 46 days late | Problem 8, *late* flag on rows | Each year is checked against its own due date and the delay is printed |

## Design decisions

- **It borrows FileSure's own design system.** The colour tokens (lavender brand, rust for warnings,
  the text greys, the chart green and amber), the six-step type scale, the 14px card radius and the
  spacing scale come from FileSure's public token sheet
  (`careers.filesure.in/public/ds/tokens.css`), so the page looks like it belongs on filesure.in
  rather than like a portfolio piece.
- **One number per screen first.** The hero answers "how big is this company and is it healthy" in
  four figures before any chart. A business owner who reads nothing else still leaves with the story.
- **The chart is the argument, the table is the proof.** Bars are revenue, the line is profit, the
  flagged year is amber. Everything drawn has its as-filed row one click away under the chart, because
  a reader who does not trust a chart should be able to check it in ten seconds.
- **Problems are written as a CA would ask them**: what the raw data says, what the page does instead,
  and the filing ids to check. Naming the ids is the difference between an assertion and evidence.
- **Mobile is not a squeezed desktop.** Below 560px the chart redraws at its own viewBox with smaller
  labels rather than scaling a 900px drawing down to 4px text, and year rows become stacked cards with
  inline labels instead of a five-column table.
- **Empty, wrong and very long are designed states, not accidents.** No filings: the page says so
  instead of drawing an empty chart that looks real. Wrong shape: it names the missing `filings` array
  and stops. Very long: the same 19 filings repeated 40 times (720 rows) to prove the year grouping
  and the layout hold, with the year list capped at 12 rows and a *Show all* control.
- **No invented numbers.** Every figure comes from the supplied JSON or from arithmetic on it. The
  only text written by hand is the prose that explains the data, and every number inside it is
  interpolated from the analysis.

## Accessibility

Skip link, semantic headings, real buttons, focus-visible rings, `aria-live` on the tooltip and the
state box, an `aria-label` on each chart bar, and a data table alternative under the chart. Colour is
never the only signal: the flagged year also carries a dot, a `unit` chip and a sentence.

## Run it locally

```
python3 -m http.server 8000     # then open http://localhost:8000
```
Or just open `index.html`. Nothing to install.

## Deploy

Already deployed: GitHub Pages serves this repo from `main` / root at
https://snehauppula.github.io/filesure-company-story/. The steps below are how it was set up, and how
to do it again from a fork.

**GitHub Pages** — one repo gives you both the live link and the public code the brief asks for:

```
git init && git add . && git commit -m "A company's story"
git branch -M main
git remote add origin https://github.com/<username>/filesure-company-story.git
git push -u origin main
```
Then in the repo: **Settings → Pages → Source: Deploy from a branch → Branch: main / (root) → Save**.
The page appears at `https://<username>.github.io/filesure-company-story/` in about a minute.

**Netlify Drop** (no account needed to try): drag the folder onto https://app.netlify.com/drop and
you get a public URL immediately.

Both work with zero configuration because everything is static and the data is embedded.

## What I would do next with more time

- A cash-flow and borrowings view, because the data's biggest gap is that a lender cannot see either.
- A "compare to peers" strip using FileSure's own register data.
- Unit-error detection that explains itself with the arithmetic, not just the conclusion.
