---
name: paper-deepdive
description: "Read and compare robot-learning papers for the active Cross Embodied Latent Actions project: controlled observation/embodiment shifts, action-free source video, and downstream control transfer. Ground claims in primary sources and citation chains; identify overlap, supervision, evaluation gaps, and proposed tests. Value/language guidance and human-prior dexterity remain separate optional directions."
---

# Cross-Embodied Latent Actions

## Project selection

**Default to Project B, Cross Embodied Latent Actions.** Its separate active brief, corpus index, and unresolved decisions live in [latent_actions/project_notes.md](../../../latent_actions/project_notes.md); its paper notes live in [latent_actions/papers_deepdive/](../../../latent_actions/papers_deepdive/). The proposal is the source, not a completed method. Use A or C only when explicitly requested or directly relevant to a comparison. Do not merge their hypotheses into B.

| Project | Central question | Status |
|---|---|---|
| B. Cross Embodied Latent Actions | When do observation/embodiment shifts harm transfer through pretrained latent actions, and can additional action-free supervision help? | Active; draft agenda, no completed method or results supplied |
| A. Value/language-guided latent actions | Can value and language remove irrelevant variation without losing control information? | Earlier direction; optional, not B's committed method |
| C. Human Priors for Dexterous Manipulation | Can noise-dependent human supervision improve exploration and RL adaptation? | Alternative proposal; not the active project |

Frozen, action-blind video-model probing is historical, not a requirement; its notes and paper corpus live in [understanding_noise/](../../../understanding_noise/). Keep active framing consistent with the overview in [README.md](../../../README.md) and current priorities in [phase1_priority.md](../../../phase1_priority.md); do not rewrite historical extractions as current findings.

## Shared terminology

- **Action-free video:** no paired executed-action labels in that video stage. Language, goal annotations, pretrained teachers, or later action-labeled grounding may still be used; account for each.
- **Latent action:** a learned transition code, not automatically a motor command, causal variable, task-progress score, or embodiment-invariant representation.
- **Grounding:** learning how a latent representation supports executable target-robot actions; state the labels and interaction it uses.
- **Delta EEF:** a change in end-effector pose in a specified coordinate frame and time interval, not a joint-angle change or necessarily the same object-level effect across robots.
- **Control-useful:** helps an executable policy, not merely frame reconstruction or an attractive embedding plot.
- **Efficiency:** name the resource: action labels, compute, latency, or representation rate at matched control quality.
- Specify whether the code represents a single transition, action chunk, physical effect, or skill; do not interchange them. Training a latent model, backbone, or action head is allowed if declared.

## Project B: Cross Embodied Latent Actions

**Source and evidence depth.** User-supplied draft, [_none__Latent_Actions.pdf](../../../_none__Latent_Actions.pdf), especially §1 and §4. The Abstract is a placeholder and §3 Methods is empty; §4.1 describes a policy-transfer pipeline, not completed experiments. Preliminary DreamDojo LAM experiments are mentioned in §1 but no measurements are supplied. The review header does not verify submission or acceptance. Keep the unpublished draft local; do not upload it or search its unpublished text.

> **Working question.** When do observation and embodiment differences reduce the control-transfer benefit of pretrained latent actions, and can additional action-free supervision mitigate those failures?
>
> **Proposed operational sharpening.** At a fixed target action-label budget, which controlled changes in camera, appearance, kinematics, or dynamics reduce the benefit of source-video latent-action pretraining, and can an additional action-free objective recover that benefit relative to matched baselines?

**What the draft proposes.**
- Study transfer rather than just latent similarity: "reduce the usefulness of pretrained" latent actions (§1).
- Use "controlled robot-to-robot transfer" as an initial testbed motivated by human demonstrations (§1), not as proof of unrestricted human-to-robot transfer.
- "withhold source action labels" (§1); specify target labels, interaction, and evaluation-only privileged information separately.
- Use latents as "simple action targets for a" BC policy followed by action finetuning (§4.1). The pipeline is present; its concrete implementation and budgets are not.
- Test supervision "beyond forward dynamics prediction" (§1). The actual objective, benchmarks, compute, label budgets, and completed results are `not stated`.
- Treat environmental-effect modeling and value-function applications as exploratory/backburner questions (§4.3), not committed methods. Language guidance belongs to Project A unless explicitly introduced here.

**Required distinctions and proposed tests.**
1. Separate camera/viewpoint and appearance shifts from morphology, kinematics, and dynamics. Match task effects in a defined coordinate frame and restrict comparisons to effects feasible for both embodiments.
2. Measure target closed-loop success and adaptation versus target-label budget. Include no source pretraining, target-only training, frozen-feature IDM, and a standard latent-action pipeline with matched data/compute.
3. Different latent coordinates do not themselves prove lost information or negative transfer: an invertible reparameterization can preserve useful content. Test grounding cost and control outcomes, not only clusters or embedding distances.
4. Distinguish failed positive transfer from negative transfer: compare against the target-only baseline. Account for source task coverage and demonstration quality.
5. Separate scale effects from diversity effects. Hold resources fixed where possible; distinguish varying a pretrained model from training a scaling study. Do not promise to establish that scale cannot solve the problem.
6. Trace all supervision, including inferred human poses, optical flow, pretrained teachers, and action-labeled target grounding. Do not label a motion-supervised comparator fully action-free.
7. Tie each proposed remedy to a measured failure. Universal embodiment invariance is not automatically desirable when dynamics or reachability differ.

**Minimum experiment contract (proposed, not selected).** Before recommending an implementation, state the source/target robots and shared feasible task; coordinate frame and transition horizon; one isolated shift; source-video and target-label budgets; training/frozen components; target-only and matched no-shift/shifted-source controls; held-out closed-loop success and uncertainty; compute and infrastructure readiness. Mark unresolved choices `not stated` rather than choosing robots, budgets, or a remedy without agreement.

**Decision sequence.** Establish the baseline pipeline, test whether a controlled shift changes target success or grounding cost, then select an objective that addresses the observed failure. A well-controlled null result is valid within its tested scope. Latent plots are diagnostics; neither divergence nor a failure to improve proves negative transfer. Scaling questions (§4.2) require separating data, diversity, model size, and compute.

**Closest public work and a citation caution.**
- [DynaMo](https://proceedings.neurips.cc/paper_files/paper/2024/hash/3b8db54b629e00537b59cbc6612026d7-Abstract.html): learns visual representations by "predicting the next frame" in latent space (Abstract). Distinguish representation pretraining from learning an aligned latent-action interface.
- [LAPA](https://arxiv.org/abs/2410.11758): "learn discrete latent actions" before policy pretraining and robot-action adaptation (Abstract). A direct policy-transfer comparator.
- [DreamDojo](https://arxiv.org/abs/2602.06949): uses "continuous latent actions as unified" proxies for world-model learning (Abstract). Successful world-model conditioning does not establish interchangeable codes for BC across embodiments; that is a proposed test.
- [LAC-WM: Cross-Embodiment Robot Foundation World Models with Latent Actions](https://arxiv.org/html/2610.10846): the Abstract attributes "disjoint action representations across embodiments" to explicit conditioning, but §5/Fig. 2 also reports visual-only IDM separation when "trained without the motion decoder." That narrower ablation is relevant to the draft's concern; do not dismiss it or generalize it into universal failure. The main method uses a "supervised motion decoding loss" (§3.1), and its planning results are not the draft's action-free latent-policy test.
- [LAXE](https://arxiv.org/abs/2612.17745v1): a close additional overlap from the local corpus, not a citation in the supplied draft. Its WAM "decodes the latents into videos" and actions (Abstract), with executed-motion tests across views and bodies (§4.5). Its objective includes robot actions and "tracked wrist-pose and pinch channels" (§3.2); compare supervision and downstream protocols before treating it as an action-free baseline. See the [version-specific deep-dive](../../../latent_actions/papers_deepdive/laxe.md).
- [LAPO: Learning to Act without Actions](https://iclr.cc/virtual/2024/poster/17672), draft reference [4], is a foundational reading target for the latent inverse/forward-dynamics setup. Extract its actual pretraining and grounding protocol before recommending it as a matched baseline.

**Potential impact, not an established outcome.** A controlled account of which heterogeneity harms transfer, plus a remedy that improves target control at matched supervision, could guide how heterogeneous video is used. A visualization of embodiment-separated latents alone is not that result. Keep conference/industry activity distinct from acceptance likelihood or hiring demand.

## Separate directions (not defaults)

**Project A: value/language-guided latent actions.** Earlier question: can value and language remove irrelevant visual variation while retaining distinctions needed for control? These are candidate signals, not verified improvements or automatic novelty. Check language-only, value-only, and combined guidance against existing latent-action and feature/motion targets with matched supervision. Value means expected return for a specified reward and policy; mechanically different actions can have similar value. Do not promote the claim that latent actions "just capture pixel changes" to a universal finding.

**Project C: Human Priors for Dexterous Manipulation.** [Draft](../../../Human_Priors_for_Dex__Manip_.pdf), §1, §3.1, §5.2: use human data at "selected diffusion noise levels" to improve exploration/adaptation. It assumes "shared action and observation representations"; mapping and RL integration remain unspecified, with no supplied results. This is mapped-action supervision, not B's action-free source setup. Keep the draft local.
- [X-Diffusion](https://arxiv.org/html/2511.04671), Abstract: "selectively trains diffusion policies on" noised human actions. High-noise human supervision alone is not new; test dexterous RL benefit beyond that mechanism.
- [Ambient Diffusion Policy](https://arxiv.org/html/2606.12365), §1: "noise-dependent data usage" can use suitable high or low noise intervals, not a universal high-noise-only rule.
- [EigenDEXplore](https://arxiv.org/abs/2610.07681), Abstract: structures exploration while "leaving the action space unchanged"; it is not merely a PCA action bottleneck.
- [SPIDER](https://arxiv.org/abs/2511.09484), Abstract: a "physics-based retargeting framework", not only kinematic retargeting followed by mandatory RL.
- Compare target-only, pretrain-then-RL, noise-independent co-training, X-Diffusion, and structured exploration at matched data/interactions/compute. Expressivity alone does not establish better exploration.

## Paper-tie rubric

Use one or more roles and explain the concrete comparison:
- `direct-baseline`: learns latent actions or a closely competing policy pipeline.
- `failure-analysis`: characterizes distractors, shortcuts, identifiability, or lost control information.
- `cross-embodiment-transfer`: tests a specified observation/body shift and its downstream transfer consequences.
- `value-language-foundation`: supplies value/reward objectives or semantic guidance.
- `alternative-bridge`: transfers video through actual-action pseudo-labels, tracks, geometry, rewards, or predicted futures.
- `method-tool`: reusable analysis or evaluation technique.

For B, start with the local corpus (LAPO, LAPA, LAC-WM, LAXE), then the remaining draft references and closest relevant citations. Record the path (draft reference, citation within that paper, or additional work), evidence depth, actual overlap, and what remains untested. Abstracts support screening; follow into methods/results before asserting a detailed limitation or gap. Do not stretch world-model conditioning, feature pretraining, or joint video-action policies into identical latent-policy transfer methods. DreamZero and V-JEPA 2 are adjacent/alternative routes unless a specific comparison makes them direct baselines.

## Anti-hallucination rules (non-negotiable)

These are prescriptive because the failure mode is fabrication. Follow exactly.

- **"Not stated" over inference.** If the paper does not state something a section asks for, write `not stated`. Never infer a number, date, baseline, or result the text does not contain.
- **Quote-or-omit for claims.** Every non-obvious claim carries a verbatim quoted phrase (3–6 words) from the paper that a reader can grep back. If you cannot quote it, do not write it.
- **Grep-or-omit for counts.** No number enters the reference table unless a grep produced it. Record the command, e.g. `grep -ic "Genie" /tmp/DreamZero.pdf.txt`.
- **Section anchors, not page numbers.** Cite `§3.1`, not "page 7" — extracted page numbers are approximate; section names are reliable.
- **Separate fact from proposal.** Label author-stated limitations, our skeptical interpretation, and proposed experiments separately. An opportunity question is not a verified literature gap.
- **State evidence depth.** Abstract-only screening supports contribution summaries, not detailed limitation, implementation, or citation-graph claims. Do not call screening a full deep-dive.
- **Verify venue claims.** Use conference proceedings or the official program; do not infer acceptance from a preprint template.

## Gotchas (environment-specific, will bite otherwise)

- `/tmp` is outside the workspace, so workspace search tools (grep_search/file_search) return nothing there. Use terminal `grep -n` or read the absolute `/tmp` path.
- PyMuPDF imports as `fitz`, not `pymupdf`. Availability depends on the selected interpreter; do not assume it is installed. If absent, use accessible primary HTML sources or an existing PDF extractor.
- In the optional frozen-model branch, action-blindness is a checkpoint property. Distinguish base video pretraining from action-conditioned robot post-training. Action-conditioned systems are valid comparators, not evidence that action structure was recovered without action supervision.

## File architecture

Split, not monolithic:

- For active Project B, one deep-dive per paper under [latent_actions/papers_deepdive/](../../../latent_actions/papers_deepdive/), with online version-specific sources.
- [latent_actions/project_notes.md](../../../latent_actions/project_notes.md) is the separate project brief and index: concise contribution/gap comparison, six-section paper entries, citation paths, and PDF filename/version mapping.
- [understanding_noise/project_notes.md](../../../understanding_noise/project_notes.md), [understanding_noise/research_paper_index.md](../../../understanding_noise/research_paper_index.md), and [understanding_noise/papers_deepdive/](../../../understanding_noise/papers_deepdive/) retain the historical project's work. Do not silently rewrite old extractions or citation counts as current findings.
- Keep each project's documents together. Project notes own questions and decisions; the index owns concise comparisons; deep-dives own detailed paper evidence. Do not add duplicate full extractions to the notes or index.
- The plan stays in [phase1_priority.md](../../../phase1_priority.md).

Reader assumes only rudimentary RL — teach the background a paper needs, but only what it needs.

## Concise comparison mode

When asked what several papers provide, default to a table, not a batch of full deep-dives:

| Paper / role | What it provides + quoted evidence | Supervision / grounding | Proposed opportunity |
|---|---|---|---|

Use online links, citation provenance, a section anchor (Abstract is acceptable), and a short verbatim phrase per contribution. Mark evidence depth and overlap as direct, adjacent, or not established. Put opportunities in question form; they are not verified novelty gaps. Save in the existing index only when that update is in scope; do not create one file per screened abstract or change citation counts from screening.

## Per-paper deep-dive template

Keep each file to ~one screen. Prefer tables over prose; tables cap verbosity. Use `not stated` for any empty field.

```markdown
# <Paper> — <one-line claim>

**Source:** [paper](arxiv-or-project-url) · lab · date · [Code](repo-url).
**Code:** [repo](url) · license · weights (extra detail: backbone, checkpoints, HF links)

The **[paper]** link must point to an online source (arXiv `arxiv.org/abs/<id>`, or the project page if the paper has no arXiv id) so it opens on any device once pushed. Do **not** add a local `[pdf]` link — the PDFs are gitignored and will not sync.

## Motivations
What gap or failure of prior work it targets.

## Methodology
How it works. KaTeX for key equations only.

## How it differs / Limitations / Opportunities
| comparison | what they did | evidence or proposed test |
|---|---|---|
(separate author-stated limitations, skeptical interpretation, and proposed opportunities)

## Conclusions
What the results establish (one or two lines).

## Ties to the project
Default to B and open with a paper-tie role. State the tested shift, representation's role, supervision/grounding budget, temporal scale, trained/frozen components, downstream metric, and the precise comparison it motivates. Use `not stated` for missing evidence and say when overlap is only adjacent. Discuss A or C only when selected.

## Citations
Each non-obvious claim → §section + verbatim phrase.

## References — closest work & alternative bridges
Relevant latent-action, value/language, distractor, motion, and video-control references.
Tag each [target] (directly tests the current question), [mechanism], or [background].
```

## Index entry (in the selected project's index)

Each paper gets a concise entry: a one-line claim plus the same 6 sections as the deep-dive, one or two lines each. This is the skimmable view; the deep-dive is the full read.

```markdown
### <Paper> — <one-line claim>
[deep-dive](papers_deepdive/<name>.md) · arXiv id · [Code](repo-url)

- **Motivations:** … (1 line)
- **Methodology:** … (1–2 lines)
- **How it differs:** … (1 line, vs prior practice)
- **Limitations:** … (1 line)
- **Conclusions:** … (1 line)
- **Ties to the project:** … (1 line)
```

## Reference table (only for a count-audited corpus)

| Reference | Cited by | # | Role | Read? |
|---|---|---|---|---|

- **Cited by** = which read papers reference it; **#** = that count (grep-verified).
- **Role** is a 3-value enum: `target` / `mechanism` / `background`. In new audited corpora, `target` means directly relevant to the current question, not necessarily a frozen checkpoint. Preserve the old meaning in historical tables.
- Read-next priority = high **#** ∧ role=`target`, filtered to unread. Re-sort as the corpus grows.
- Advisory until the corpus has ≥ 3 papers — with 2 papers it is barely a graph.

## Procedure

1. Default to B unless another project is selected. Choose comparison mode or full deep-dive; identify primary sources, citation provenance, and evidence depth.
2. Read accessible HTML or extract a local PDF if tooling is available. If extracting to a temporary file, use a unique session-scoped path and remove only that file after use.
3. Fill the relevant template. Keep contributions, supervision, stated limits, and proposed opportunities separate.
4. Persist only the requested documents. When an index update is in scope, add the comparison or concise entry; update citation counts only after auditing references with recorded grep commands. Preserve historical corpus boundaries.
5. **Validate before finishing:** claims have source phrases/anchors or `not stated`; suggestions are labeled; citation counts are traceable; full deep-dives stay ~one screen. Check local links and preserve unrelated edits.

## Writing style

Concise and direct. No AI-isms: no "Concretely,", "twofold", "it is worth noting", "the field needs", padding adjectives, or em-dash pileups for emphasis. State the claim, then the evidence.
