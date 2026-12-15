# Paper

Draft of the paper on the app. LaTeX, IEEE conference template (`IEEEtran`, built into Overleaf and TeX Live).

## Overleaf

- **Upload:** New Project → Upload Project → `orp-paper-overleaf.zip` (the contents of this folder, made with
  `cd paper && zip -r ../orp-paper-overleaf.zip . -x 'notes/*' '*.aux' '*.log' '*.bbl' '*.blg' '*.out' '*.pdf'`).
  Overleaf takes `main.tex` as the main document: it is the only file with `\documentclass`. If not: Menu → Main
  document → `main.tex`.
- **Or GitHub sync** (Overleaf premium): it imports the whole repository; set the main document to `paper/main.tex`.
- Headset photos and recordings are **not** committed here (private camera images): add figures in Overleaf.

Local build: `cd paper && latexmk -pdf main.tex`.

## Layout

- `main.tex`: title, authors, packages, `\todo{}` (orange) and `\tbd` (red XX for numbers we don't have yet).
  `\showtodosfalse` hides them.
- `sections/`: one file per section, so several people can edit at once.
- `refs.bib`: only entries checked against their arXiv / venue page (see `notes/literature/`).
- `notes/literature/`: the literature review (Dec 2026), one file per area, with summaries, how each paper relates to
  ours, and the gap analysis. Not part of the Overleaf upload.

## Scope (team meeting, 15 Dec 2026)

- **The paper is the headset study:** the app as a robot-proxy testbed, its two modes, the in-app model comparison,
  and fine-tuning Qwen3.5-4B on data collected with the app to show the data is worth the human time.
- **Robot / VLA deployment is out of scope:** only in Discussion as future work (the headset showing a VLA's intent,
  correction by Reject and teleoperation takeover).
- Shared claim: correcting a model while it runs gives better training data per hour of human time than labelling
  from scratch.

## Status

Written: structure, introduction, system, modes and protocol, experiment design, pilot table (from the poster),
discussion, related work. Open: everything marked `\todo` / `\tbd`, chiefly the fine-tuning study (Q2), dataset
statistics, figures and the user-study numbers.
