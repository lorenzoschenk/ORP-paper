# ORP paper

Paper on the mixed reality robot-proxy app (code: `MixedReality_OnlineRobotPlanning`). LaTeX, IEEE conference
template (`IEEEtran`, built into Overleaf and TeX Live).

## Overleaf

Synced with GitHub (a premium Overleaf feature; Overleaf Commons or a paid plan):

- **Once:** Overleaf → New Project → Import from GitHub → this repository. `main.tex` is the main document (the only
  file with `\documentclass`).
- **Then:** in the project, Menu → GitHub → *Pull GitHub changes into Overleaf* / *Push Overleaf changes to GitHub*.
  Overleaf syncs only with `main` and has no branches; on a conflict it pushes a dated branch to merge into `main`.
- Keep commits small (Overleaf recommends under 100 files per commit) and the repository small: no recordings, no
  large images (limit for sync: 7 MB of editable files). Headset photos are private camera images: only the ones
  chosen for the paper, as compressed figures in `figures/`.

Local build: `latexmk -pdf main.tex`.

## Layout

- `main.tex`: title, authors, packages, `\todo{}` (orange) and `\tbd` (red XX for numbers we don't have yet).
  `\showtodosfalse` hides them.
- `sections/`: one file per section, so several people can edit at once.
- `refs.bib`: only entries checked against their arXiv / venue page (see `notes/literature/`). Several 2025-2026
  entries are cited as arXiv preprints: check for a later venue before submission.
- `notes/literature/`: the literature review (Dec 2026), one file per area: summaries, how each paper relates to ours,
  and the gap analysis.

## Scope (team meeting, 15 Dec 2026)

- **The paper is the headset study:** the app as a robot-proxy testbed, its two modes, the in-app model comparison,
  and fine-tuning Qwen3.5-4B on data collected with the app to show the data is worth the human time.
- **Robot / VLA deployment is out of scope:** only in Discussion as future work (the headset showing a VLA's intent,
  correction by Reject and teleoperation takeover).
- Shared claim: correcting a model while it runs gives better training data per hour of human time than labelling
  from scratch.

## Status

Written: structure, introduction, related work, system, modes and protocol, experiment design, pilot table (from the
poster), discussion. Open: everything marked `\todo` / `\tbd`, chiefly the fine-tuning study (Q2), dataset
statistics, figures and the user-study numbers.
