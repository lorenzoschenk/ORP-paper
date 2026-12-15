# ORP paper

Course report on the mixed reality robot-proxy app (code: `MixedReality_OnlineRobotPlanning`). LaTeX, official CVPR
template (`cvpr.sty`, `ieeenat_fullname.bst` from [cvpr-org/author-kit](https://github.com/cvpr-org/author-kit),
release CVPR2027-v1).

## Course requirements (due 22 January 2027)

- CVPR template; at most **6 pages + 1 extra page with figures only** (no text). References are not counted (CVPR
  rule; confirm with the TAs).
- Reviewed as a CVPR paper: clarity, discussion of results, reasoning behind decisions, qualitative and quantitative
  figures, user study, conclusions.
- Related work and method **brief**: the works we build on, and only what we changed or built, not other people's
  models in detail.
- The **user study goes in the ablation section** (`sections/ablation.tex`): qualitative (questionnaire on look and
  use) and quantitative (time of test users against ours as the experienced users).
- The app may be improved until the deadline.
- Also due: a **teaser video** of the app (examples: https://github.com/MixedRealityETHZ). Not part of this repo.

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

- `main.tex`: title, authors, section order. `preamble.tex`: packages, `\todo{}` (orange), `\tbd` (red XX for numbers
  we don't have yet; `\showtodosfalse` hides both) and `\figbox` (placeholder for a missing figure).
- `sections/`: one file per section, so several people can edit at once. `teaser` (figure on page 1), `abstract`,
  `introduction`, `related`, `method` (pipeline and the two modes), `experiments` (planner comparison,
  fine-tuning), `ablation` (system components and the user study), `conclusion` (limitations, future work),
  `figures_page` (the extra figures-only page, before the references).
- `refs.bib`: the whole literature library (272 entries, checked against their arXiv / venue page); only the cited
  ones (about 30) appear in the PDF. Several 2025-2026 entries are arXiv preprints: check for a later venue.
- `notes/literature/`: the literature review (Dec 2026), one file per area.

## Scope (team meeting, 15 Dec 2026)

- **The report is the headset study:** the app as a robot-proxy testbed, its two modes, the in-app model comparison,
  fine-tuning Qwen3.5-4B on data collected with the app, and the user study.
- **Robot / VLA deployment is out of scope:** a short future-work paragraph only.

## Status

Draft: 4 pages of text, figure page, references. Open: everything marked `\todo` / `\tbd`: the figures (headset
photos), the user study (run it, fill Table 3 from the session logs), the component ablations, the fine-tuning
results.
