# LAXE — shared clip latents with an action-grounded decoder

**Source:** [paper](https://arxiv.org/abs/2612.17745v1) · UC Irvine / Meta (title block).
**Date/status:** arXiv v1, “10 Dec 2026”; PDF “Date: December 14, 2026” (title block). Accepted venue: not stated.
**Release:** [project](https://facebookresearch.github.io/laxe/) · code / weights / software license: **not stated**; “We will release the code” (Code availability).
**Evidence depth:** main text + targeted Appendices A–B, D–E; not a code or independent literature audit.

## Motivations
Unify heterogeneous action interfaces without separate policy heads; authors contrast a
“separately fine-tuned action decoder” (§1).

## Methodology
| Component | Mechanism and supervision |
|---|---|
| Encoder | Pretrained Qwen3-VL-8B maps a 17-frame, 0.5–3 s clip to “one latent token per clip” (§3.2; Fig. 2), not one motor transition. |
| Decoder | Pretrained 16B Cosmos3-Nano WAM reconstructs “video and native actions” (§3.2; Table 1), conditioned on latent, first frame, state and embodiment. |
| Labels | Recorded robot actions supervise training; raw human video trains “through the video loss”; EgoDex additionally supplies “tracked wrist-pose and pinch channels” (§3.2). |
| Action layout | 48 shared EEF-pose/gripper/relative-motion channels plus native channels, padded to 80; decoder “masks missing action channels” (§3.2). |
| Fitting | Jointly LoRA-adapt pretrained encoder/decoder on 19 datasets: “200,000 steps on 128 GPUs” (§4.1; §B.1). |
| Policy | “With both frozen” (§3), learn instruction-conditioned latent prediction, then decode executable chunks (§3.3). Multi-embodiment policy pretraining uses 17 robot datasets (§4.3). |

## How it differs / Limitations / Opportunities
| Evidence type | Finding or boundary |
|---|---|
| Executed view transfer | At 30°/60° yaw, direction scores are 0.90/0.73 versus UniSkill’s 0.47/0.42: “cosine similarity of the executed” motion (§4.5; §D.3), not task success. |
| Human-policy experiment | 96 videos, 4,000 fine-tuning steps: official RBGY stacking 7/40→38/40; held-out GYBR 0/40→29/40. Human demonstrations train “alongside DROID data” (§A.7/Table S8). |
| Our interpretation | UniSkill comparisons vary supervision, priors and backbones. Stronger control: 29.3% versus 16.1% with “same backbone and data” (§4.3/Table 2), but the latent pipeline retains its WAM decoder. |
| Transfer boundaries | New-robot decoder adaptation uses “just 100 RT-1 episodes” (§A.6), not universal zero-shot decoding. Human-motion following can still “miss the cup” (§4.5). |
| Author future work | Independently vary duration and token count: “vary clip duration and latent” (§E). |

## Conclusions
The policy “reaches 49.7% SR” on existing RoboLab-120 (§4.2), not a newly proposed benchmark.
It uses a 5B policy plus 16B pretrained decoder (Table 1). Replacing WAM with MLPs reduces
49.2→31.7% (“WAM decoder is essential”, §A.1/Table S1): decoder prior/capacity is not controlled away.

## Ties to the project
**Direct-baseline / cross-embodiment-transfer: closest new overlap.**
Executed camera transfer and human-video policy learning overlap directly with B.
**Contract mismatch:** joint action supervision is not a matched withheld-source-actions test,
despite video-only encoding (“from pixels only”, §3.1).

**Proposed tests, not established gaps:**
- Fix target-label budget, shared feasible task, coordinate frame and horizon; compare target-only, no-shift-source and shifted-source policies using held-out success, uncertainty and grounding cost.
- Isolate camera, appearance, kinematics or dynamics. Distinguish latent clustering from control harm.
- Match data, compute and pretrained priors; ablate source-action supervision and additional action-free objectives.

Project robots, exact budgets and remedy: **not stated**.

## Citations
- Actual execution: “robot executes the decoded actions” (§D.3).
- Aggregation: “report medians across runs” (§D.3); human task success: §A.7/Table S8.
- Pretrained initialization: “from pretrained weights” (§3.2).

## References — closest work & alternative bridges
Citation path: LAXE bibliography and cited sections below. Secondary papers **not fully read**.

| Reference / role | Connection, as described by LAXE |
|---|---|
| [LAPA](https://arxiv.org/abs/2410.11758) [target] | Policy-pretraining comparator: “latent is only a pretraining” target (§2). |
| [UniSkill](https://arxiv.org/abs/2505.08787) [target; alternative bridge] | Video skills with a “separate policy for each robot” (§2); executed-transfer comparator (§4.5). |
| [LARY](https://arxiv.org/abs/2604.11689) [mechanism] | Action-regression probe: “small MLP regresses a clip’s” action (§4.4); not task success. |
