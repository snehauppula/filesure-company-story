# What to send FileSure, and the video shot list

Deadline: **Sunday 27 December 2026, 11:59 pm India time.** The form takes one submission only, and
it tests every link the moment you press Send.

## The four things

1. **Live page** — public, opens for anyone, no sign-in. GitHub Pages from this repo is the shortest
   route (Settings → Pages → Deploy from a branch → main / root). The URL looks like
   `https://<username>.github.io/filesure-company-story/`.
2. **GitHub repository** — public, everything pushed, including the `ai-chats` folder.
3. **AI chats** — share links from the chat tool (up to 10, one per line in the form) **and** the same
   chats exported as `.md` files inside `ai-chats/`. Markdown, not PDF, not screenshots.
4. **Video** — 10 minutes or less, screen + face + voice, on YouTube unlisted, Loom or Google Drive,
   shared so anyone with the link can watch.

The form also has an optional "Anything we should know?" box (600 characters) and a checkbox you must
tick to confirm the video shows your screen, face and voice and that every link opens without signing in.

## Video shot list (target 7–8 minutes, hard ceiling 10)

Record in one take if you can. Talk while you do it; do not read a script.

**0:00–0:40 — What this is.**
"One made-up company's MCA filings, turned into a page a business owner can read in a minute." Show
the hero: the name, the four figures, and the sentence under the name.

**0:40–2:00 — The story, top to bottom.**
Scroll slowly: the four stats, the three-paragraph story, the at-a-glance box. Point at one number and
say where it comes from: "₹11.25 crore is FY2024-25 revenue, converted from 1124.6 lakhs, and the
table under the chart shows the filed number."

**2:00–3:30 — The chart and the year list.**
Hover one bar so the tooltip appears. Then the amber FY2023-24 bar: "this is the year whose unit in the
filing cannot be right; the page re-reads it in crores and says so." Scroll the year rows and show one
event line: the loan repaid before it was registered.

**3:30–5:00 — The design decision you are proud of.** Pick this one:
> "Every number is computed in the browser from the filings, and every judgement the page makes is
> printed next to the number it changes. Nothing is silently corrected, and the as-filed figure is
> always one click away in the table. That is the difference between a pretty chart and something a CA
> would trust."

Show it: open *What the data gets wrong*, read problem 2 aloud, then open the table under the chart and
show the same year as filed (8.91 lakhs) next to the figure the page uses (₹8.91 crore).

**5:00–6:30 — Where the AI got it wrong, and how you caught it.** Three real ones from this build;
pick one and show the fix:

- *The axis lied about a negative.* The chart's axis formatter printed the loss year as `₹36L` with no
  minus sign, so the worst year looked like a small positive. Caught by reading a screenshot of the
  chart, not by any test. Fix: the formatter now prefixes `−` and uses one unit for every tick.
- *A label that contradicted its own number.* The profit stat card said "loss" under a ₹1.02 crore
  profit, because the code read a `margin` property off the wrong object and got `undefined`. Caught in
  the same screenshot pass. Fix: compute margin from profit ÷ revenue at the point of use.
- *`₹NaN cr` in a sentence.* A year that was filed twice printed "replaces an earlier filing with
  revenue ₹NaN cr", because the replaced row never went through the unit conversion. Caught by
  scrolling the year list with real data in it. Fix: convert the replaced row when it is replaced.

Say what you changed and why, then show the line that does it.

**6:30–7:30 — Empty, wrong, very long.**
Press each button at the bottom: no filings (it says so instead of drawing an empty chart), wrong file
(it names the missing array and stops), very long (720 rows, still grouped into 8 years, list capped at
12 with *Show all*).

**7:30–8:00 — Close.**
One line on what you would build next with more time, and the repo link.

## Before you record

- Open `index.html` straight in the browser; there is nothing to install and no server needed.
- Have the chart section and the problems section already scrolled into view in two tabs.
- If you demo a fix, keep the broken version in a second tab (or a copy of the file) so the "before" is
  visible on screen, not just described.
- Say the numbers out loud as you pass them; FileSure's rubric asks whether you understand what you
  built, and this is where that is judged.
