# LAPA — latent-policy pretraining transfers across embodiments

**Source:** [paper](https://arxiv.org/abs/2410.11758v2) · KAIST/UW/Microsoft Research/NVIDIA/AI2 · 2024-10-15; v2 2025-05-15 · arXiv:2410.11758v2 · [ICLR 2025 main conference](https://iclr.cc/virtual/2025/poster/29409).
**Release:** [project](https://latentactionpretraining.github.io/) · [code](https://github.com/LatentActionPretraining/LAPA) ([MIT](https://github.com/LatentActionPretraining/LAPA/blob/main/LICENSE)) · [weights](https://huggingface.co/latent-action-pretraining/LAPA-7B-openx) (model card: MIT).
**Evidence depth:** main text + targeted Appendices A–B, D–G; primary release metadata checked, not an exhaustive code/literature audit.

## Motivations

Much web video “lacks explicit action labels” (§1). LAPA uses learned transition codes for policy pretraining before labeled robot grounding, rather than requiring source motor commands.

## Methodology

| Sequential stage | Mechanism and evidence |
|---|---|
| Quantize transitions | Two-frame VQ-VAE-style quantizer reconstructs the future frame; NSVQ addresses collapse (§3.1: “based on the VQ-VAE objective”; “we utilize NSVQ”). |
| Pretrain latent VLA | Current image + task text → latent tokens using pretrained LWM-7B (§3.2: “language instruction of a video”; §4.2: “7B Large World Model”). |
| Ground actions | Discard latent head; replace it and action-finetune with delta-EEF labels (§3.3: “discard the latent action head”). Vision stays frozen; the entire language model trains, not just a tiny decoder (“unfreeze all of the parameters”). |

**Supervision:** source action-free is not annotation-free: task text and pretrained VLM remain (§3.2: “raw video paired with language”). Vision is frozen during latent pretraining too (“freeze only the vision encoder”).

**Temporal unit:** frame-pair transitions, robot 0.6 s versus human 2.4 s, not automatically motor skills (App. F: “0.6 seconds ahead”; “2.4 seconds ahead”).

## How it differs / Limitations / Opportunities

| Status | Finding or interpretation |
|---|---|
| Author limitation | Grasping/fine motion and inference latency (§6: “fine-grained motion generation tasks”; “latency challenges during real-time inference”). |
| Observation → skeptical interpretation | Camera motion gets codes (§5.2: “camera viewpoints also correspond”); that alone does not establish downstream causal damage. |
| Author scaling result | Tested scaling helps (§5.1: “scaling benefits LAPA across”); this does not establish robustness to every shift. |
| Skeptical interpretation | Task coverage is a confound when comparing sources (App. D: “task distribution in pretraining data”); these comparisons do not isolate camera, kinematics, or dynamics. |

## Conclusions

Positive cross-body transfer already exists: WidowX→Franka (§4.4: “WidowX embodiment for pretraining”) and human→robot (§4.5: “results in positive transfer”).

| Source → Franka | LAPA | Target-only SCRATCH |
|---|---:|---:|
| Bridgev2/WidowX | 36.8 | 21.2 |
| Something-Something V2/human | 34.0 | 21.2 |

Values: §4.4 Table 2 (“average the success rate”). Reported percentages are **mean task-specific partial-credit scores, not binary completion rates**: knocking can earn half-credit for reaching (App. B: “0.5 partial score if”). App. G.3, Table 16 separately reports “Total Success Rate (Strict)”.

## Ties to the project

**Roles:** `direct-baseline`, `cross-embodiment-transfer`. Our proposed latent-BC→action-finetuning pipeline overlaps directly. Candidate distinction: controlled transfer diagnosis/remedy, not cross-body transfer alone.

**Grounding budget:** 150 labeled trajectories/task across three tasks (§4.1: “Each task involves 150 trajectories”); evaluation uses 54 rollouts/model (§4.4 Fig. 3: “total of 54 rollouts”).

**Proposed test:** isolate camera/appearance/kinematics/dynamics changes at matched feasible task effects, source data, target-label budgets and compute. Compare shifted/no-shift LAPA and target-only; measure closed-loop success and grounding-cost curves with uncertainty. Different embeddings alone are not negative transfer. Our exact robots, coordinate frame, horizon and budgets: not stated.

## Citations

Section anchors refer to v2; quotations are short verbatim search phrases. Numerical anchors: §4.4 Table 2; scoring: App. B and G.3. No controlled compute-efficiency claim is inferred from §4.6.

## References — closest work & alternative bridges

Citation chain: LAPA §2/References; VPT also §4.2. Linked primary abstracts checked, not full reference-paper deep-dives.

| Reference / tag | Closest connection, as described by LAPA |
|---|---|
| [LAPO](https://iclr.cc/virtual/2024/poster/17672) [target] | Closest latent-policy predecessor (§2: “pretrain and fine-tune policies”). |
| [Genie](https://arxiv.org/abs/2402.15391) [mechanism] | Quantization ancestor (§2: “adopt a similar latent action model”). |
| [VPT](https://arxiv.org/abs/2206.11795) [background] | Alternative bridge: action-supervised inverse dynamics → pseudo-actions (§4.2: “IDM on action labeled data”). |
