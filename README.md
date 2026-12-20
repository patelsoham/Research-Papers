# Research — Cross-Embodied Latent Actions

Notes and reading map for the active MIDI Lab project: when do observation and embodiment
differences reduce the control-transfer benefit of latent actions learned from action-free
source video, and can additional action-free supervision help? The initial setting is controlled
robot-to-robot transfer with target-action grounding. The method and benefits are not established.
Value/language guidance, human-prior dexterity, and frozen-video-model probing are separate
optional or historical directions, not current requirements.

## Contents

- [phase1_priority.md](phase1_priority.md) — study plan and prioritization.
- [latent_actions/project_notes.md](latent_actions/project_notes.md) — separate active proposal brief, four-paper comparison, reading map, and PDF filename/version mapping.
- [latent_actions/papers_deepdive/](latent_actions/papers_deepdive/) — LAPO, LAPA, LAC-WM, and LAXE deep-dives.
- [understanding_noise/project_notes.md](understanding_noise/project_notes.md) — preserved earlier proposal brief and historical video-model notes.
- [understanding_noise/research_paper_index.md](understanding_noise/research_paper_index.md) and [understanding_noise/papers_deepdive/](understanding_noise/papers_deepdive/) — Understanding Noise's index and six paper notes.
- [.github/skills/paper-deepdive/](.github/skills/paper-deepdive/) — skill defaulting to **Project B: Cross Embodied Latent Actions**, extraction conventions, and per-paper templates.

## Organization

Keep one folder per project: [latent_actions/](latent_actions/) is active;
[understanding_noise/](understanding_noise/) is historical. Shared study priorities and
repository navigation stay at the root; local paper PDFs stay under `Papers/`.

- **Project notes:** research question, assumptions, decisions, and experiment plan.
- **Paper index:** concise comparisons, reading order, and links to detailed evidence.
- **Deep-dives:** paper-specific methods, results, limitations, and source quotations.

The historical notes retain duplicated paper extractions; preserve them as an archive,
but put future detailed extractions only in deep-dives. Latent Actions currently combines
its brief and small index; split the index only when that combined file becomes unwieldy.

## Notes

- Paper PDFs live under `Papers/` and are **gitignored** (large, third-party). They are
  not synced through this repo — keep them locally per device.
- This working copy lives inside iCloud Drive via a symlink. Avoid editing the same
  file on two devices simultaneously; pull/commit through git rather than relying on
  iCloud to merge.

- Paper PDFs live under `Papers/` and are **gitignored** (large, third-party). They are
  not synced through this repo — keep them locally per device.
- This working copy lives inside iCloud Drive via a symlink. Avoid editing the same
  file on two devices simultaneously; pull/commit through git rather than relying on
  iCloud to merge.
