# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A German-language academic paper (Ausarbeitung) in LaTeX on *Lineare Weg- und
Winkelmesstechnik – Messung von Lage, Geschwindigkeit und Beschleunigung*
(Präzisionsmesstechnik, HFU, Studiengang APE). Assignment allows 25–40 pages;
**target 30–35**. Per-chapter page budgets live in each chapter's `\planung`
box and sum to ~31 body pages (+ title/TOC/bibliography).

The document is **mid-transition from scaffold to finished prose**: Kapitel 1–7
plus the Grenzen/Stand-der-Forschung chapter (`09_grenzen_stand.tex`, compiles
as chapter 8) now have real running text and real inline-TikZ figures, with
their scaffold boxes hidden via the toggle; only `09_zusammenfassung.tex`
(Zusammenfassung, compiles as chapter 9) still holds a green *Kurzfassung*
box per (sub)section describing what the final running text will say
(`08_anwendungen.tex` is descoped and commented out of `main.tex`). It compiles
fully
without any real image files — all figures are drawn directly in TikZ, none
are external image includes. Every *Kurzfassung* box (finished or not) still
ends with a `\emph{Quellen:} \cite{...}` line naming the sources that apply to
that (sub)section specifically (chapter-level box = union of its subsections);
`\nocite{*}` has been removed since every `literatur.bib` entry is reached
through a real citation. See "Open issues" below for the exact per-chapter
status.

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

- **⚠️ HARD RULE — NO em-dashes, NO colons, NO semicolons in prose. EVER. ⚠️**
  The user has explicitly and repeatedly demanded this; do not reintroduce any
  of the three, in *any* newly written or edited sentence, anywhere in the
  document (running Fließtext, `\kurzfassung`/`\planung` box text, captions,
  table-cell prose — everywhere natural-language sentences occur).
  - **No Gedankenstriche** (the parenthetical dash, written `--` *with a space
    on each side*, e.g. `Text -- Einschub -- Text`). Rewrite with a comma, a
    new sentence, or a conjunction instead.
  - **No colons in running prose**, *except* directly introducing a
    formula/figure/table (i.e. a colon immediately followed by
    `\begin{equation}`, `\cref{abb:...}`/`\cref{tab:...}`, or an inline
    reference to one). A colon that merely introduces an explanation, a list,
    or an aside in prose is **not** allowed — rewrite as two sentences or
    restructure the clause.
  - **Colons ARE fine in chapter/section/subsection titles** (`\chapter{...}`,
    `\section{...}`, `\subsection{...}`), e.g. `\section{Grundmodell:
    Feder-Masse-Dämpfer-System}` is acceptable as a "Topic: Subtopic"-style
    title — this is the one place the user explicitly wants the colon kept.
    Do **not** reword section/subsection headings just to remove a colon.
  - **No semicolons** in prose sentences. Split into two sentences or rejoin
    with "und"/"während"/etc.
  - **No comma before "und"** in prose (the user dislikes the "Komma und").
    Drop it when "und" merely joins two main clauses or list items
    (`... die kleinste Bewegung und die Quantisierung ...`). The **one
    exception** is a comma that is grammatically required to *close* a
    preceding relative or subordinate clause that ends right before "und"
    (e.g. `..., das allen Sensoren zugrunde liegt, und leitet daraus ab`) —
    that comma stays. Same for "sowie". Do a targeted `, und ` pass on any
    touched prose.
  - **NOT in scope**: this rule is about natural-language punctuation only.
    It does **not** apply to LaTeX/TikZ syntax — `\draw ... -- (x,y);`,
    `\cite[S.~40, Begriff~4.12]{...}`, `\label{sec:...}`, `\cref{kap:...}`,
    etc. are code, not prose, and must stay untouched. It also does **not**
    apply to unspaced en-dashes used for numeric ranges (`12–14\,bit`,
    `10\,nm\,--\,1\,\mathrm{\mu m}`), to the bare `--` placeholder used as a
    table-cell value meaning "entfällt"/n.a., or to the fixed structural
    field-labels `\emph{Quellen:}`, `\emph{Scope-Hinweis:}`,
    `\emph{Abgrenzung:}` that trail every Kurzfassung box (these are metadata
    tags, not prose sentences, same exemption class as `Bezug:`/`Kontakt:` in
    the `\sensorprofil` box). Same exemption for the `\emph{Quelle: Eigene
    Darstellung}` line now appended to every figure caption (see below).
  - Before finishing any writing/editing task on this document, do a final
    pass specifically hunting for these three characters in whatever prose
    was touched.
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
- **Spring constant symbol is `c`, not `k`** — in equations, figures, and prose
  (`m\ddot{x}+d\dot{x}+c\,x=\dots`, `\omega_0=\sqrt{c/m}`). Matters most in
  Kapitel 6 (Feder-Masse-Dämpfer-Modell, Piezo, MEMS, Frequenzgang), but check
  anywhere a spring constant appears.
- **Captions stay short — max ~1.5 lines.** No multi-sentence figure/table
  captions; put any explanation into the running prose, not the caption. A
  caption names what the figure shows, nothing more.
- **Every figure caption ends with `\quelleeigen`** (own-work attribution,
  modeled after a predecessor's Ausarbeitung the user reviewed). `\quelleeigen`
  is defined in `config.tex` and expands to `\\ \emph{Quelle: Eigene
  Darstellung}` **only outside the List of Figures** — a `\ifinlistoffigures`
  flag (set by a wrapped `\listoffigures`) suppresses it so the LoF shows just
  the caption title, not the source line. So write `\caption{Titel.\quelleeigen}`
  for new figures; do **not** hand-write the literal `\\ \emph{Quelle …}` string
  anymore. Done for all real `\begin{figure}` captions in Kap. 1–8 (incl. the
  new inline-TikZ figures in Kap. 7 and the Abbe figure in Kap. 8). Only
  `09_zusammenfassung.tex` still has no real figures. Table captions do **not**
  get this line (their
  data cells already carry their own `\cite{}` sources). Since all figures in
  this document are hand-drawn TikZ, "Eigene Darstellung" is always accurate;
  don't add it to anything that isn't actually self-made.
- **List of Figures / List of Tables are enabled** (`\listoffigures`,
  `\listoftables` in `main.tex`, no longer commented out).
  **Abkürzungsverzeichnis (list of abbreviations) is still undecided** — the
  user isn't sure it's worth adding given how few abbreviations the document
  actually uses (AMR/GMR come up unexplained; LVDT and MEMS are spelled out
  inline already). Don't add one without asking first.
- **HFU logo is in place**: user supplied `bilder/hfu_logo.svg`. pdfLaTeX can't
  include SVG directly, so it is converted to `bilder/hfu_logo.pdf` via
  `svglib`/`reportlab` (no Inkscape/cairo native lib on this machine — `cairosvg`
  is installed but errors out on the missing cairo DLL; only `svglib` works).
  `main.tex`'s titlepage does `\includegraphics[width=8cm]{hfu_logo.pdf}`.
  **Conversion recipe (reproduce this if the SVG is edited):** svglib renders the
  full 652² viewBox to a 489×489 pt PDF with the complete logo and generous
  margins (nothing clipped), then `pdfcrop` trims tight and adds a top margin so
  the logo does not sit flush against the top edge:
  `python -c "from svglib.svglib import svg2rlg; from reportlab.graphics import renderPDF; renderPDF.drawToFile(svg2rlg('bilder/hfu_logo.svg'),'full.pdf')"`
  then `pdfcrop --margins "0 37 0 0" full.pdf bilder/hfu_logo.pdf` (margins are
  left/top/right/bottom; ~37 pt top ≈ 0.65 cm on the page at width=8cm). The
  earlier one-off crop was too tight at the top and clipped the green arc — do
  **not** re-crop without the top margin.
- **Header/footer**: every page (including chapter-opening ones) now shows the
  same header — chapter/section name (`\ihead{\headmark}`, inner) and page
  number (`\ohead{\pagemark}`, outer) — with a rule underneath
  (`\KOMAoptions{headsepline=true}`). This required
  `\renewcommand*{\chapterpagestyle}{scrheadings}` in `config.tex`, because
  KOMA's `\chapter` otherwise forces the page-local `plain` style (no header)
  on its first page — that was the cause of the "inconsistent header" the user
  spotted. Also `\chapterheadstartvskip` is redefined to `\vspace*{0pt}` so a
  new chapter's heading starts at the same vertical position as normal body
  text, instead of KOMA's much larger default gap. No footer content was
  added (page number lives in the header per the user's explicit request);
  don't invent footer content without asking.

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

## Assignment logistics (confirmed against the official Hausarbeit-PDF)

The official topic-assignment PDF (`Themen fur Prazisionsmesstechnik - SS2026.pdf`,
downloaded by the user, dated 20.3.2026) lists a submission deadline of 10.7.2026
and a required CD/USB + PowerPoint-Vortrag. **These have been superseded /
clarified by the user directly and do not apply as literally printed:**

- **Deadline is Freitag 17.7.2026**, not 10.7. — confirmed by the user. The
  PDF gives no time-of-day for the 17th, so technically the whole day counts,
  but the user personally wants to be done by **12:00 noon**.
- **No PowerPoint presentation is required** — the user explicitly said this
  requirement falls away. Do not plan or build slides for this deliverable.
- **No physical CD/USB or Spiralheftung submission** — only the **e-mail**
  submission (to `gunter.ketterer@hs-furtwangen.de`, per the PDF) is relevant.
  Don't treat "burn a CD" or "prepare a USB stick" as an outstanding task.
- **Patents / manufacturer-solution comparison is not needed for this topic**
  — the PDF's "abhängig vom Thema... Patente und Unterschiede von Anbietern"
  clause was confirmed by the user as **not applicable to Thema 5**; other
  parallel topics need it more. Don't add a patents section.
- **Still open**: whether the official Deckblatt template (page 1 of the PDF —
  fields `Prf.Nr.: 3177`, `Prüfungsfach: 10008 – Präzisionsmesstechnik`,
  `Maximale Punktezahl: 100 Punkte`/`Mindestpunkteanzahl 60`) needs to be used
  literally, or whether the current custom title page is fine. The user is
  checking other students' finished Ausarbeitungen to see how they handled
  this page before deciding — revisit once they report back.
- Everything else from that PDF (25–40 pages excl. Vorwort/TOC/Literatur,
  Arial Narrow 12pt, Master-Niveau content depth, Herstellervergleich/Stand
  der Technik, Vor-/Nachteile, Grenzen & Einsatzmöglichkeiten) already matches
  what this document is doing.

## Timeline to submission (set Montag 2026-07-13, deadline Freitag 12:00)

User-defined day-by-day plan for the final push. Update this as days are
completed or the plan shifts.

- **Montag:** Read/revise the wording of the already-finished Kap. 2–6 prose
  together with the user (content is done; this is a phrasing pass, not a
  rewrite). Kap. 5 and 6 each got a full targeted revision pass (style,
  factual fixes, new/repositioned figures). Kap. 1 got a merge of the old
  §1.2+§1.3 into one section, several factual/wording fixes, and full removal
  of §1.5 (Themenabgrenzung). Kap. 8 was descoped (see Open issues). Title
  page went through many rounds of layout polish (logo crop fix, Hausarbeit
  label, ordering). **On Dienstag morning, Kap. 4/5/6 boxes were hidden via
  the toggle** (Kap. 2/3 already had this from before Montag) — so as of now
  **Kap. 2–6 all have boxes hidden**, matching the original Montag-night goal
  for the box-hiding part, just completed a day late.
  **Kap. 7 (Lage & Sensorfusion) was NOT written** — Monday's goal of writing
  it from scratch did not happen; it is still scaffold-only. **Carry this
  over explicitly to the next open work session.**
- **Dienstag (full day free):** Finish Kap. 1 completely — write §1.1
  (Motivation) and §1.4 (now §1.3, Zielsetzung und Aufbau); §1.5 is already
  resolved (deleted, not just merged). Write Kap. 7 from scratch (carried
  over from Monday, see above) — prose + source research + its 3 figures
  (Drift-Diagramm, IMU-Aufbau, Sensorfusion-Blockschaltbild). Finish Kap. 9
  (`09_grenzen_stand.tex`, Grenzen & Stand der Technik) completely, including
  source research for its 2 open gaps (Kap. 9.3: encoder self-calibration,
  optical frequency combs). **Kap. 8 (Anwendungen) is descoped for now** (see
  Open issues below) and no longer part of the active to-write list.
- **Mittwoch + Donnerstag-Vormittag:** User has an unrelated exam
  (Qualitätssicherung) — **no work on this document.**
- **Donnerstag-Nachmittag:** Write Kap. 10 (`09_zusammenfassung.tex`,
  Zusammenfassung/Ausblick) last, as planned, by condensing what actually
  ended up in the other chapters. Then a full proofread pass of the whole
  document. User also shares the draft with friends/family for outside
  review. **Goal: everything done by Thursday evening**, so Friday morning
  starts stress-free.
- **Freitag (deadline 12:00):** No substantive work planned — buffer for
  last-minute polish only; submit relaxed.

## Open issues / editorial punch list

Things postponed or awaiting a decision. Check this before assuming a topic is
settled; update it as items get resolved.

### Chapters not yet written as running prose
- **Kap. 1** (Einleitung) — **fully written as running prose and box-hidden
  via the toggle** (done 2026-07-14, after a line-by-line wording review with
  the user). The old §1.2 (Abgrenzung der Messgrößen) and §1.3
  (Direkte/abgeleitete Messgrößen) were merged into one section, §1.2
  "Zusammenhang der Messgrößen: direkt oder abgeleitet" (real Fließtext,
  incl. the real Abb. 1.1 s/v/a-Diagramm). §1.1 (Motivation) and §1.3
  (renumbered from old §1.4, Zielsetzung und Aufbau) now have real prose.
  §1.5 (Themenabgrenzung) was **deleted entirely**, resolving the old
  leftover-`\planung`-box issue by removal rather than merge. **So Kap. 1–6
  are now all content-complete with boxes hidden.**
- **Kap. 2 and 3** — fully written as running prose, citations inline in the
  actual sentences, scaffold boxes hidden via the `\let`/`\renewcommand`
  toggle. **Kap. 2 is the de-facto style reference.**
- **Kap. 4, 5, and 6** — fully written as running prose (Fließtext below
  each Kurzfassung, citations inline and verified by fetching sources). Kap.
  5 and 6 each went through a full targeted revision pass (style/factual
  fixes, new figures, repositioned figures). All figures in these three
  chapters are done as real inline TikZ and have been through many rounds of
  user-driven visual refinement. **Boxes now hidden via the toggle in all
  three**, same mechanism as Kap. 2/3.
- **Kap. 7** (Lage & Sensorfusion) — **fully written as running prose and
  box-hidden via the toggle** (done 2026-07-14). Four sections (Von der
  Beschleunigung zur Lage, IMU, Sensorfusion, Fehlerquellen) with real inline
  TikZ figures replacing all 3 `\bildplatz` placeholders (Drift-Diagramm as a
  pgfplots $t^2$/$t$ curve, IMU-Aufbau as coordinate-triad + block diagram,
  Sensorfusion-Blockschaltbild) plus the Fehlerquellen table (Bias,
  Skalenfaktor, Achsfehlausrichtung, Random Walk, Temperaturgang). Renders on
  ~3 pages, matching the budget. Citations verified inline. **So Kap. 1–7 are
  now all content-complete with boxes hidden.**
- **Kap. 8** (Anwendungen) — **descoped, not part of the active to-write
  list.** Its Exkursionen section (Messtronic/Mitutoyo/Werth) has been
  deleted outright (not just deferred), and its `\input` line in `main.tex`
  is commented out, so the chapter no longer compiles into the document at
  all. The chapter file `kapitel/08_anwendungen.tex` itself still exists
  on disk with §8.1–8.3 (Werkzeugmaschine/Robotik/Fahrzeugtechnik, still
  scaffold-only `\bildplatz` placeholders) in case the chapter gets
  re-enabled later — don't delete that file without asking first. The one
  cross-reference to it from elsewhere (`\cref{kap:anwendungen}` in Kap. 2's
  hidden chapter-level Kurzfassung) was removed to keep the build clean.
- **Kap. 9** (`09_grenzen_stand.tex`, now titled "Grenzen der Verfahren und
  Stand der Forschung") — **fully written as running prose and box-hidden via
  the toggle** (done 2026-07-14). Four sections (Grenzen der linearen Weg-/
  Winkelmessung with a real inline-TikZ Abbe-Fehler figure `abb:abbe`; Grenzen
  der Geschwindigkeits-/Beschleunigungsmessung; Stand der Forschung with the
  `tab:standtechnik` table; Offene Herausforderungen). Both prior open source
  gaps are now filled with verified fetchable open-access sources (see below).
  Renders on ~3 pages. Compiles as chapter 8 in the numbered output (chapter
  numbers come from `\input` order in `main.tex`, not filenames).
- **Kap. 10** (`09_zusammenfassung.tex`, Zusammenfassung/Ausblick) —
  explicitly deferred; write last, after all other chapters have real
  prose, by condensing what actually ended up in them. Now compiles as
  chapter 9 with Kap. 8 disabled.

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
- **Citations are inline in running prose for Kap. 1–7 and the Grenzen/Stand
  chapter (`09_grenzen_stand.tex`).** Every (sub)section's Kurzfassung still
  ends with `\emph{Quellen:} \cite{...}` as a trailer, but the real Fließtext
  in these chapters already carries the citation into the actual sentence it
  supports. Only `09_zusammenfassung.tex` (Zusammenfassung) is still
  scaffold-only, so its citations still live only in the Kurzfassung
  trailer for now — carry them into the sentences when those sections get
  real Fließtext.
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
  - Kap. 5.2 — Tachogenerator: **resolved.** `allaboutcircuits_tacho` is
    cited throughout the section's running prose (both the DC/brushed and
    AC/brushless variants).
  - Kap. 6.3 — Piezoresistive accelerometers get only a weak, tangential
    citation from `pcb_piezo` (which is primarily about the piezoelectric
    type); no dedicated piezoresistive source yet.
  - Kap. 7.2 — basic single-IMU architecture (axis layout, strapdown,
    Coriolis MEMS gyro): **resolved.** The Coriolis MEMS-gyro principle is now
    cited to the new `ad_mems_gyro` (Analog Devices technical article "MEMS
    Gyroscope Provides Precision Inertial Sensing"; AD is already a cited
    publisher here). NB the AD/ST JS pages timed out on WebFetch, so this one
    was confirmed via the WebSearch content synthesis + unambiguous title
    match rather than a full fetch — flag to swap if a cleaner fetchable
    source turns up. The accelerometer building block of the IMU is
    cross-referenced to `\cref{kap:beschleunigung}` instead of re-citing.
    `xuan_imu_array` stays **out** of 7.2 (verified earlier by fetch: it's
    about *arrays* of IMUs, not single-IMU basics) but is correctly used in
    7.1/7.3/7.4 (drift, Kalman fusion, error analysis incl. Allan variance).
  - Kap. 9.3 (Stand der Forschung) — the two research claims "encoder
    self-calibration" and "optical frequency combs in length metrology":
    **resolved.** Self-calibration is now cited to the new `wang_encoder_selfcal`
    (MDPI *Sensors* 2024, 24, 3069, doi 10.3390/s24103069 — fetch-verified via
    the PMC mirror: circular-encoder self-calibration, eccentricity/graduation
    error, single vs. multiple read-heads). Optical frequency combs are cited
    to the new `vandenberg_comb` (Nature *Sci. Rep.* 2015, 5, 14661, doi
    10.1038/srep14661 — fetch-verified: femtosecond comb stabilized to an atomic
    clock, absolute distance over 50 m with 10^-8 agreement vs. a reference
    interferometer). Both are open-access, DOI'd, same publisher class as the
    other reviews in the bib.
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
