# Cross-Embodied Latent Actions - Project Notes

**Active project:** learning control-useful latent actions from action-free source video under observation and embodiment shifts. This is separate from the [Understanding Noise archive](../understanding_noise/project_notes.md), value/language-guided representations, and human-prior dexterity.

**Source:** the supplied unpublished proposal, `_none__Latent_Actions.pdf`, especially Sections 1 and 4. Its abstract is a placeholder, Methods is empty, and preliminary DreamDojo LAM experiments are mentioned without measurements. No new experiments are reported here. Keep the proposal local; its review header does not establish publication.

**Reading scope:** the four PDFs in `Papers/Latent Actions/`, with version-specific deep-dives below. Primary methods, results, limitations, and selected appendices inform these notes; this is not an exhaustive literature or code audit. Public paper links are portable; local PDFs are gitignored.

## Research question

> **Draft, Section 1:** "when do observation and embodiment differences reduce the usefulness of pretrained latent actions for transferring control, and can additional action-free supervision mitigate those failures?"

**Operational sharpening (proposed):** At a fixed target action-label budget, which controlled changes in camera, appearance, kinematics, or dynamics reduce the control-transfer benefit of source-video latent-action pretraining, and can additional action-free supervision recover that benefit?

The first contribution can be a controlled account of when transfer helps, does not help, or hurts. A remedy should address a measured failure, not precede the diagnosis. A null result bounds the tested problem; it does not prove universal invariance.

## What is committed versus undecided

| Draft evidence | Commitment | Still undecided |
|---|---|---|
| "controlled robot-to-robot transfer" (Section 1) | Start with robots, motivated by human demonstrations | Robot pair, shared feasible task, dataset, and isolated shift |
| "withhold source action labels" (Section 1) | Source training uses observations rather than executed-action labels | Target grounding budget, interaction, teachers, and privileged evaluation information |
| "simple action targets for a" BC policy (Section 4.1) | Latent transition targets -> latent behavior cloning -> target-action grounding/finetuning | Checkpoint, transition horizon, policy/decoder, trained/frozen components |
| "beyond forward dynamics prediction" (Section 1) | Additional action-free supervision is a hypothesis | Objective, mechanism, and failure it should correct |
| "Is cross embodiment solved by scale?" (Section 4.2) | Ask whether effects persist with scale | Independent controls for data amount, diversity, model size, and compute |

Environmental-effect-only modeling and value-function applications are backburner questions in Section 4.3; language guidance is not specified. Neither a frozen backbone nor a prohibition on action heads is required.

## Minimal conceptual toolkit

- **Latent action:** a learned code explaining a transition or clip. It is not automatically a motor command, causal action, task-progress value, or invariant physical effect.
- **IDM/FDM:** an inverse dynamics model infers a code from a transition; a forward dynamics model predicts the next observation/features given the current observation and code. Future frames are available when producing training targets, not when a deployed latent policy predicts its next action.
- **Grounding:** adapt a latent policy or decode its outputs into executable target actions. Count action labels and online interaction separately from source pretraining.
- **EEF versus joints:** the end effector is the gripper, hand, or tool. Delta EEF describes a pose change in a named frame/interval; joint deltas describe actuator configuration changes. Neither guarantees the same object motion or contact across robots.
- **Matched effects:** define a feasible shared outcome, such as object-pose change over a common interval, rather than equating identical joint commands or screen-space directions.
- **Negative transfer:** worse target performance than matched target-only training. Different clusters, nuisance information, or no improvement alone do not establish it.

## Corpus comparison

Opportunities are proposed questions, not established unsolved problems. Follow each deep-dive for evidence and metric qualifications.

| Paper / provenance | What it provides and how it overlaps | Supervision / grounding | Proposed distinguishing question |
|---|---|---|---|
| [LAPO](papers_deepdive/lapo.md), draft ref. 4 | Foundational latent-policy pipeline; not a controlled robot-morphology study | Observation-only latent learning; labeled decoding or rewarded online adaptation (Section 4.3) | Does a controlled shift change grounding cost even when a decoder can compensate for different latent coordinates? |
| [LAPA](papers_deepdive/lapa.md), draft ref. 5 | Direct policy-transfer precedent with robot-to-robot and human-to-robot results (Sections 4.4-4.5) | Video plus task text and pretrained VLM; labeled target-action finetuning | Does isolating a camera/body shift reduce target control at matched data and label budgets? |
| [LAC-WM](papers_deepdive/lac_wm.md), draft ref. 3 | Close alignment/transfer diagnosis, but downstream use is world-model action selection | Auxiliary motion labels; labeled target adaptation; VLA action candidates and subgoal images (Sections 3 and 6) | Can action-free supervision recover the relevant benefit, and does it carry over to latent-policy transfer? |
| [LAXE](papers_deepdive/laxe.md), additional corpus paper | Closest new overlap: shared action decoder, latent policies, and executed cross-view/body motion (Sections 3-4) | Mixed video/action training and pretrained WAM; some human data has tracked supervision | What remains difficult under the proposal's source-action-free contract and effect-matched evaluation? |

## Paper reading map

Suggested conceptual order: LAPO -> LAPA -> LAC-WM -> LAXE. Read LAXE early if checking novelty, because generic shared-latent and cross-embodiment claims already overlap with it.

### LAPO - learn latent policies before grounding

[Deep-dive](papers_deepdive/lapo.md) | [paper, 2312.10812v2](https://arxiv.org/abs/2312.10812v2)

- **Motivations:** recover useful policy training targets without source action labels.
- **Methodology:** quantized IDM/FDM learning, latent BC, then labeled decoding or online adaptation (Sections 4.1-4.3).
- **How it differs:** offline grounding fits a decoder that is "composed with the frozen latent" policy; grounding and pretraining are distinct stages (Section 4.3).
- **Limitations:** delayed effects and stochasticity complicate inference; state-dependent codes can limit state-blind decoding (Sections 6.2 and 6.4).
- **Conclusions:** good reconstruction is not the same objective as control: without VQ, "FDM loss was significantly lower" despite poorer downstream performance (Appendix A.2).
- **Ties to the project:** `direct-baseline` / `failure-analysis`; test control and grounding, not a requirement that every action form one cluster.

### LAPA - latent video pretraining followed by action finetuning

[Deep-dive](papers_deepdive/lapa.md) | [paper, 2410.11758v2](https://arxiv.org/abs/2410.11758v2)

- **Motivations:** broaden VLA pretraining beyond action-labeled robot demonstrations.
- **Methodology:** quantize transitions, predict latents from observation/text, then "discard the latent action head" and finetune an action head and language model (Section 3.3).
- **How it differs:** the target stage is not merely fitting a decoder on a frozen latent policy.
- **Limitations:** "camera viewpoints also correspond to" latents; fine-grained grasping remains difficult (Sections 5.2 and 6). Camera encoding alone does not establish harmful transfer.
- **Conclusions:** existing robot/human pretraining results already show positive transfer in the tested settings; real-world evaluation includes partial-credit criteria (Sections 4.1, 4.4-4.5).
- **Ties to the project:** `direct-baseline` / `cross-embodiment-transfer`; isolate the shift and target-label requirements beyond these aggregate transfer results.

### LAC-WM - motion-grounded latent actions for world-model planning

[Deep-dive](papers_deepdive/lac_wm.md) | [paper, 2610.10846v1](https://arxiv.org/abs/2610.10846v1)

- **Motivations:** share world-model conditioning across heterogeneous action spaces.
- **Methodology:** latent prediction plus a "supervised motion decoding loss"; target adaptation learns a raw-action projector (Section 3).
- **How it differs:** latent actions condition a world model used to rank candidate controls, rather than being the outputs of the proposal's BC policy (Section 6.2).
- **Limitations:** the reported main method is motion-supervised; hardware validation is future work (Section 7).
- **Conclusions:** Figure 2 also analyzes an IDM "trained without the motion decoder" and finds dataset separation; Figure 5 includes a fixed-total-data embodiment comparison (Sections 5-6).
- **Ties to the project:** `cross-embodiment-transfer` / `failure-analysis`; separate the visual-only ablation from the supervised main result and test downstream policy consequences.

**Refinement of the earlier citation warning:** the abstract contrasts explicit conditioning with unified latents, but Section 5/Figure 2 does contain relevant evidence of visual-only latent separation. The draft's reference is not wholly unsupported. Its scope needs narrowing: that diagnostic and qualitative video-transfer evidence do not establish that all action-free latent policies fail. Table 3 removes motion decoding and cross-augmentation together, so it does not isolate the effect of either component alone.

### LAXE - a shared video/action decoder and executable latent policies

[Deep-dive](papers_deepdive/laxe.md) | [paper, 2612.17745v1](https://arxiv.org/abs/2612.17745v1)

- **Motivations:** avoid learning an unrelated policy output interface for every robot.
- **Methodology:** jointly adapt a VLM clip encoder and WAM decoder; train a policy to predict latents with the decoder frozen (Section 3).
- **How it differs:** recorded robot actions ground the latent space during joint training; EgoDex contributes "tracked wrist-pose and pinch channels" (Section 3.2).
- **Limitations:** motion transfer is not identical to task transfer: some robots follow a hand trajectory but miss the object because "their scenes are laid out differently" (Section 4.5).
- **Conclusions:** camera/embodiment transfer is tested with executed motion, not only generated videos; human-video policy learning is also evaluated (Section 4.5 and Appendix A.7).
- **Ties to the project:** `direct-baseline` / `cross-embodiment-transfer`; control supervision and decoder priors before claiming a benefit from an action-free remedy.

## Proposed research openings, not verified novelty gaps

1. **Strict source-supervision comparison:** can an action-free objective close a measured gap to motion/action-grounded methods at a fixed target-label budget? Treat supervised methods as references, not supervision-matched baselines.
2. **Effect-matched failure analysis:** which camera/body/dynamics changes cause actual target-control penalties when task feasibility, coverage, and effects are controlled?
3. **Representation versus grounding:** does a shift destroy useful information or only require a better conditional decoder? Compare label-budget curves and closed-loop success, not just probes.
4. **Motion versus task:** do matched EEF movements preserve object effects and contact success? LAXE's scene-layout examples motivate this distinction; they do not prove an unstudied universal failure.

Do not pitch the first shared latent space, first human-to-robot transfer, or first noise/distractor sensitivity observation. The corpus already provides relevant precedents. The contribution needs a narrower measured finding or intervention.

## Before the first experiment

| Decision | Required specification |
|---|---|
| Task and embodiment pair | Feasible common task; source/target bodies, cameras, coordinates, and transition horizon |
| Initial shift | One controlled variable and a definition of matched environmental effects |
| Pipeline | Accessible checkpoint, latent policy, grounding procedure, and which modules train/freeze |
| Data contract | Source video/quality/coverage; target labels and interaction; teachers and privileged evaluation state |
| Controls | Target-only; matched no-shift versus shifted source; standard objective versus remedy; simpler feature/IDM bridge where compatible |
| Outcomes | Held-out closed-loop success versus label budget, uncertainty across independent runs, compute/time; probes as diagnostics |
| Readiness | Data access, implementation, simulator/hardware availability, and compute; not established by the proposal |

**Sequence:** establish the pipeline -> measure any shift-induced control/grounding penalty -> diagnose it -> test a targeted remedy. Keep scaling claims scoped to independently varied factors.

## Citation-chain next reads

- **Draft references not in this folder:** [DreamDojo](https://arxiv.org/abs/2602.06949), ref. 2, and [DynaMo](https://proceedings.neurips.cc/paper_files/paper/2024/hash/3b8db54b629e00537b59cbc6612026d7-Abstract.html), ref. 1. They are priorities, not additional completed deep-dives in this corpus.
- **From LAXE:** LARY and UniSkill are the cited representation-probe and transfer comparisons in Sections 4.4-4.5. Follow the references in its deep-dive before relying on their original claims.
- **Earlier adjacent routes:** [DreamZero](https://dreamzero0.github.io/) and [V-JEPA 2](https://arxiv.org/abs/2506.09985) are not automatic direct baselines for this latent-policy question.

For each claim, retain its primary-source phrase/section, supervision, metric, and citation path. This corpus has no new citation-frequency ranking; the earlier index's historical counts are unchanged.

## PDF filenames and versions

The PDFs were renamed in place, not modified. SHA-256 contents matched before and after each rename. This mapping preserves provenance without putting version numbers into the short filenames.

| Current filename | Original filename / reviewed version | Deep-dive |
|---|---|---|
| `LAPO.pdf` | `2312.10812v2.pdf` | [lapo.md](papers_deepdive/lapo.md) |
| `LAPA.pdf` | `2410.11758v2.pdf` | [lapa.md](papers_deepdive/lapa.md) |
| `LAC-WM.pdf` | `2610.10846v1.pdf` | [lac_wm.md](papers_deepdive/lac_wm.md) |
| `LAXE.pdf` | `2612.17745v1.pdf` | [laxe.md](papers_deepdive/laxe.md) |

These are local files in `Papers/Latent Actions/`; use the public version-specific paper links above when sharing notes. Review the mapping if replacing a PDF with a newer version.
