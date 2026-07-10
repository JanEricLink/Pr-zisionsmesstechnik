# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A German-language academic paper (Ausarbeitung) in LaTeX on *Lineare Weg- und
Winkelmesstechnik – Messung von Lage, Geschwindigkeit und Beschleunigung*
(Präzisionsmesstechnik, HFU, Studiengang APE). Assignment allows 25–40 pages;
**target 30–35**. Per-chapter page budgets live in each chapter's `\planung`
box and sum to ~31 body pages (+ title/TOC/bibliography).

The document is currently a **scaffold**, not finished prose: each (sub)section
holds a green *Kurzfassung* box describing what the final running text will say,
and figures are grey placeholder boxes. It compiles fully without any real image
files. Every *Kurzfassung* box now ends with a `\emph{Quellen:} \cite{...}` line
naming the sources that apply to that (sub)section specifically (chapter-level
box = union of its subsections); `\nocite{*}` has been removed since every
`literatur.bib` entry is reached through a real citation.

## Build

Toolchain: MiKTeX + **pdfLaTeX** + **biber**, driven by **latexmk** (VS Code +
LaTeX Workshop, default `latexmk` recipe). Do **not** switch to xelatex/lualatex
without reason — the font setup is chosen to stay on pdfLaTeX.

```bash
latexmk -pdf -interaction=nonstopmode main.tex   # full build: pdflatex → biber → pdflatex ×2
latexmk -c                                        # clean aux files (keep main.pdf)
latexmk -C                                        # clean everything incl. main.pdf
```

Verify a clean build (should return nothing):

```bash
grep -iE "undefined (reference|citation)|Reference .* undefined|Citation .* undefined" main.log
```

There is no separate lint/test step. "Green" = compiles with 0 undefined
references/citations. Expect ~114 harmless `PTSansNarrow-TLF/m/it undefined`
warnings (see Fonts).

There is no per-chapter build target; chapters are pulled in with `\input`. To
work on one chapter in isolation, temporarily comment the other `\input` lines
in `main.tex` (do not commit that).

## Structure & architecture

- **`main.tex`** — `scrreprt` (KOMA-Script), `fontsize=12pt`. Title page, then
  `\input{config.tex}`, then `\input{kapitel/NN_*.tex}` in sequence, then
  `\printbibliography`. **Chapter order and numbering come from the `\input`
  order here, not from filenames.** Two files share the `09` prefix
  (`09_grenzen_stand.tex` before `09_zusammenfassung.tex`) — this is
  intentional; ordering is controlled in `main.tex`.
- **`config.tex`** — the entire preamble and all custom commands. Change fonts,
  colors, layout, and macros here.
- **`kapitel/*.tex`** — one file per chapter, all in German.
- **`literatur.bib`** — biblatex/biber database (numeric-comp style). 14 entries,
  deliberately **only publicly verifiable sources** (two open-access MDPI *Sensors*
  reviews with DOI; the rest manufacturer/technical grounds and the free JCGM VIM,
  each with a `url` + `urldate`). Paywalled textbooks/DIN norms were dropped because
  the authors cannot access them to verify claims. Every entry is now cited
  through a real `\cite{}` in some chapter's Kurzfassung box (see below) —
  `\nocite{*}` has been removed. **Before trusting a source-to-claim match,
  actually fetch/read the source** — two entries were initially mis-scoped by
  title alone and had to be swapped/re-scoped after fetching the actual text
  (see Open issues).
- **`bilder/`** — image folder. `bilder/_bildliste.md` is the human checklist of
  every planned figure/filename; keep it in sync when adding/removing a
  `\bildplatz`.

### Custom commands (defined in `config.tex`)

These carry the scaffold. Use them; don't hand-roll equivalents.

- `\planung{Seitenbudget}{Inhaltlicher Fokus}{\item …}` — blue redaction box
  with page budget + figure/table ideas. One per chapter.
- `\kurzfassung{Prosa}` — green box, prose preview of a (sub)section's content.
  These now carry all the substance (the old `\todo` markers were removed and
  their content folded in here). One per chapter **and** per section.
- `\bildplatz[Breite]{Höhe}{Bildunterschrift}{label}{ausführliche Beschreibung}`
  — grey figure placeholder that compiles with no image file. Arg 3 is the final
  caption; arg 5 is a detailed description of what the drawing must show.
- `\todo{...}` — still defined but **no longer used**; the document was
  deliberately cleared of todos.

## Conventions that matter

- **Language is German**; source is UTF-8 with umlauts. When writing chapter
  files programmatically, save **UTF-8 without BOM** (a BOM in an `\input` file
  breaks the build).
- **Fonts:** real *Arial Narrow* is not installed on this machine, so the
  Arial-Narrow-12pt requirement is met with **PT Sans Narrow** (`PTSansNarrow`,
  set as `\familydefault`). Math stays Computer Modern. PT Sans Narrow has no
  true italic → `\emph`/`\itshape` render slanted (the flood of font warnings is
  expected and cosmetic).
- **Boxes are draft aids and colored on purpose**; the body text and title page
  stay black-and-white. The plan is to delete the boxes at the end.

## Scope discipline (topic-overlap rules)

This is *Thema 5* of a set of parallel student topics; content must **not**
overlap other groups' papers. When adding material, respect the existing
`\emph{Scope-Hinweis}` / *Abgrenzung* notes:

- LVDT, capacitive, and interferometry are treated **only** in their role as
  displacement pickups — their general sensor theory belongs to other topics
  (induktive/kapazitive Sensortechnik; Laserscan/Triangulation/Interferometrie).
- 3D coordinate-measuring machines appear only as carriers of linear scales
  (not the machine/probing itself). AI/KI is a margin note only (Themen 2/14).
- **Application examples prefer machine tools (Werkzeugmaschinen) first, then
  six-axis articulated robots** — the corrector is deep in those fields.

## Open issues / editorial punch list

Things postponed or awaiting a decision. Check this before assuming a topic is
settled; update it as items get resolved.

### Chapters not yet written as running prose
- **Kap. 1** (Einleitung) — only partially drafted; needs the same
  Kurzfassung→Fließtext pass Kap. 2 already got.
- **Kap. 3 and 4** — now written as running prose (Fließtext below each
  Kurzfassung, citations verified by fetching). Kap. 3's scaffold boxes are
  commented out via the `\let`/`\renewcommand` toggle; **Kap. 4's boxes are
  still live** (prose added below them; comment-out deferred to a later pass
  like Kap. 2/3 got). **Kap. 2 is the de-facto style reference.**
- **Kap. 5–7, 9** — still scaffold only (Kurzfassung boxes + figure
  placeholders), no running text yet.
- **Kap. 8** (Anwendungen/Exkursionen) — explicitly deferred by the user;
  needs additional input from them (details on the Messtronic/Mitutoyo/Werth
  visits) before it can be written.
- **Kap. 10** (Zusammenfassung/Ausblick) — explicitly deferred; write last,
  after all other chapters have real prose, by condensing what actually ended
  up in them.

### Pending content decisions (need the user's call)
- **Kap. 2.4, closing paragraph** ("Die Matrix macht das Merkmal `Messwert`
  anschaulich…") — user is undecided: keep as-is, rewrite, or cut. Revisit
  before finalizing Kap. 2.
- **Kap. 1.5 Themenabgrenzung** still has a `\planung` box at *subsection*
  level, which conflicts with the agreed rule "only one `\planung` per
  chapter." Never resolved — either delete it or fold its overlap-list
  content into the Kap. 1 chapter-level `\planung`.
- **Sensorprofil in Kap. 5/6** (Geschwindigkeit/Beschleunigung) — the *Bezug*
  (and for acceleration also *Kontakt*) dimension doesn't really apply and is
  currently shown greyed out (`x`/`--`). Flagged to the user as possibly
  wanting a different 4th dimension for these chapters; no reply yet.
- **Font substitution** — real Arial Narrow isn't installed; PT Sans Narrow is
  used as a stand-in (see Conventions). User was asked to confirm this is
  acceptable, or whether to install real Arial Narrow + switch to xelatex, or
  fall back to plain Arial/Helvetica instead. Not yet confirmed.

### Ongoing (not one-time) tasks
- **Citations are now in the Kurzfassung boxes, not yet in running prose.**
  Every (sub)section's Kurzfassung ends with `\emph{Quellen:} \cite{...}`
  mapping it to the sources that actually apply (verified by fetching the
  source, not just going by title — see below). When a section gets real
  Fließtext, carry the citation into the actual sentence it supports rather
  than leaving it as a trailing tag.
- **Known source gaps** — searched for but no fitting open-access/manufacturer
  source found yet; these subsections' Kurzfassungen say so explicitly inline
  (search for "noch keine passende ... Quelle" / "(offen)" in the `kapitel/`
  files):
  - Kap. 4.2/4.3 — photoelectric rotary encoders (incremental/absolute):
    **resolved.** `heidenhain_rotary` (Heidenhain *Rotary Encoders*, Prospekt
    ID 349529 — the rotary sibling of `heidenhain_linear`) was found and
    verified by fetching the PDF; it covers incremental A/B + interpolation,
    absolute singleturn/multiturn, optical scanning, and even the rotary↔linear
    lead-screw link. Now cited in 4.2/4.3/4.6 and the chapter intro.
  - Kap. 5.2 — Tachogenerator.
  - Kap. 6.3 — Piezoresistive accelerometers get only a weak, tangential
    citation from `pcb_piezo` (which is primarily about the piezoelectric
    type); no dedicated piezoresistive source yet.
  - Kap. 7.2 — basic single-IMU architecture (axis layout, strapdown,
    Coriolis MEMS gyro). `xuan_imu_array` is deliberately **not** cited here —
    verified by fetching it: it's specifically about *arrays* of multiple
    IMUs, not single-IMU basics (it *is* correctly used in 7.1/7.3/7.4 for
    drift, Kalman fusion, and error analysis, which generalize fine).
  - Kap. 9.3 — the specific research claims "encoder self-calibration" and
    "optical frequency combs in length metrology" still need a source.
- **Verify-by-fetching discipline**: two sources were caught mid-project as
  mis-scoped purely from their titles/WebSearch snippets and had to be fixed:
  `paredes_encoders` (title said "electromagnetic encoders" but the actual
  paper is about microwave/transmission-line encoders — not optical or
  magnetic Hall/AMR/GMR as assumed) was **replaced** with
  `jogschies_magnetoresistive` (verified via fetch to actually cover AMR/GMR
  angle sensing) for Kap. 4.5. Lesson: don't trust a WebSearch summary alone
  for source-to-claim fit — fetch the actual page/PDF before citing.
- **All boxes** (`\planung`, `\kurzfassung`) get deleted only once the *entire*
  document has real prose — not per chapter.
