# Understanding Noise — Research Paper Index

**Historical index:** the entries and count-audited table below belong to the earlier **frozen, action-blind video-model dynamics** project. See the [project notes](project_notes.md) for context and [deep-dives](papers_deepdive/) for detailed evidence. The active Cross Embodied Latent Actions brief, four-paper comparison, and new deep-dives are separate in [latent_actions/project_notes.md](../latent_actions/project_notes.md). Historical roles and counts are preserved, not reinterpreted as a new corpus audit.

**Rubric roles:** `proof-of-premise` · `contrast-baseline` · `valid-probing-target` · `scope-boundary` · `method-tool`.

---

### Large Video Planner — train video generation at scale, then retarget human motion to robots
[deep-dive](papers_deepdive/large_video_planner.md) · arXiv 2512.15840 · [Project](https://www.boyuan.space/large-video-planner/) · **roles:** proof-of-premise · contrast-baseline · valid-probing-target (qualified)

- **Motivations:** Replace scarce action-supervised VLA transfer with video pretraining whose sequences naturally expose physical interactions.
- **Methodology:** Continue-train Wan 2.1 14B on 1.4M action-focused human/robot clips using Diffusion Forcing and History Guidance; decode video, reconstruct hands and scene in 3D, retarget to robot joints, and execute open-loop.
- **How it differs:** Builds a 14B video planner at action-focused foundation scale and uses geometric retargeting rather than a learned IDM.
- **Limitations:** Minutes per plan; reconstruction errors; calibrated, morphology-specific retargeting; open-loop execution.
- **Conclusions:** 59.3% task-complete video plans on 100 third-party tasks versus Wan's 39.3%; nonzero but task-dependent zero-shot real-robot success.
- **Ties to the project:** Exact generate-video-then-act foil. Frozen LVP is action-blind but has soft action leakage from specialized video; compare it with base Wan under the same latent bottleneck.

### V-JEPA 2 — non-generative video world model that understands, predicts, and plans
[deep-dive](papers_deepdive/vjepa2.md) · arXiv 2506.09985 · [Code](https://github.com/facebookresearch/vjepa2) · **roles:** proof-of-premise · valid-probing-target (Stage-1 encoder) · scope-boundary (-AC)

- **Motivations:** Learn a world model by observation from action-free internet video; avoid the cost of planning by generating pixels.
- **Methodology:** Stage-1 action-free mask-denoising feature prediction (JEPA) → Stage-2 freeze encoder, train 300M action-conditioned predictor on <62 h Droid → Stage-3 energy-minimization planning (CEM/MPC), image goals.
- **How it differs:** Predicts in representation space, not pixels; frozen encoder + tiny action head plans real robots zero-shot.
- **Limitations:** ~16 s horizon; image goals only; scaled only to 1B params.
- **Conclusions:** Non-generative pretraining suffices for planning; 16 s/action vs Cosmos 4 min/action, higher success.
- **Ties to the project:** JEPA-world instantiation — probe the action-blind Stage-1 latent (or sample trajectories in it); the -AC head is out-of-target.

### Cosmos Policy — fine-tune a pretrained video model into a robot policy, no architectural changes
[deep-dive](papers_deepdive/cosmos_policy.md) · arXiv 2601.16163 · [Project](https://research.nvidia.com/labs/dir/cosmos-policy/) · **roles:** contrast-baseline · scope-boundary

- **Motivations:** Leverage video-model spatiotemporal priors for control without multi-stage post-training or new action modules.
- **Methodology:** Latent-frame injection — encode action chunk / proprio / value as extra latent frames in Cosmos-Predict2-2B's latent-diffusion sequence; fully fine-tune; denoise conditioned on clean image frames. Best-of-N value-ranked planning.
- **How it differs:** Single stage, no new architecture; the diffusion objective itself models actions.
- **Limitations:** Planning inference slow (~5 s/chunk); needs substantial rollout data; best-of-N single-layer search.
- **Conclusions:** SOTA LIBERO 98.5%, RoboCasa 67.1%; predicting future state (not just actions) is crucial.
- **Ties to the project:** The "fine-tune + manufacture action interface" foil on both axes; weights out-of-target, the **base Cosmos-Predict2** checkpoint is a valid probing target.

### ViPRA — turn a video-prediction model into a continuous robot policy from actionless videos
[deep-dive](papers_deepdive/vipra.md) · arXiv 2511.07732 · ICLR 2026 · [Project](https://vipra-project.github.io) · **roles:** contrast-baseline · proof-of-premise

- **Motivations:** Learn continuous control from abundant actionless human/robot video without action annotation.
- **Methodology:** NSVQ quantizer learns motion-centric latent actions (perceptual + optical-flow supervision) → co-train LWM to predict future frames + latent actions → chunked flow-matching decoder to continuous actions from 100–200 demos.
- **How it differs:** Models "what changes *and* how"; continuous control via flow matching at up to 22 Hz, not AR-in-latent.
- **Limitations:** Weak on dexterity / precise contact; limited pretraining-data diversity; scaling behavior unknown.
- **Conclusions:** +16% SIMPLER, +13% real-world over strongest continuous-control baselines.
- **Ties to the project:** Closest empirical neighbor; manufactures flow-supervised latents + fine-tunes the backbone — the discover-vs-manufacture contrast; data-efficiency target to beat.

### DreamZero — World Action Models are zero-shot policies *(prior deep-dive)*
[deep-dive](papers_deepdive/dreamzero.md) · arXiv 2602.15922 · [Code](https://github.com/dreamzero0/dreamzero) · **roles:** contrast-baseline · valid-probing-target (base Wan)

- **One-line:** Fine-tune Wan 2.2 I2V diffusion to jointly generate future frames + actions (joint FDM × IDM); 38× speedup → 7 Hz control.
- **Ties to the project:** Closest architectural neighbor and the "train an action head + fine-tune Φ" baseline; the base **Wan2.1-I2V-14B-480P** backbone is the sharpest action-blind probing target.

---

## Reference table

`#` = number of the four count-audited papers (V-JEPA 2, Cosmos Policy, ViPRA, Large Video Planner) that cite the reference. Advisory; counts are presence-based (grep-verified), not raw occurrence. Re-sort as the corpus grows.

| Reference | Cited by | # | Role | Read? |
|---|---|---|---|---|
| Cosmos (base video model) | VJEPA2, ViPRA, LVP | 3 | target | partial (Cosmos Policy deep-dive) |
| Genie | VJEPA2, Cosmos, ViPRA | 3 | background | no |
| Dreamer | VJEPA2, Cosmos, ViPRA | 3 | background | no |
| OpenVLA | VJEPA2, Cosmos, ViPRA | 3 | background | no |
| Flow Matching (Lipman 2022) | ViPRA, LVP | 2 | mechanism | no |
| LAPA | ViPRA | 1 | background | no |
| UniPi | ViPRA, LVP | 2 | background | yes |
| LWM-Chat-1M | ViPRA | 1 | target | no |
| DINO-WM | VJEPA2 | 1 | target | no |
| Wan | Cosmos, ViPRA, LVP | 3 | target | no |
| Diffusion Forcing | LVP | 1 | mechanism | no |
| History-Guided Video Diffusion | LVP | 1 | mechanism | no |
| Gen2Act | LVP | 1 | background | no |

- Read-next priority (role=`target`, unread, high #): **Wan** and **base Cosmos-Predict2** (both action-blind probing candidates), then **DINO-WM** (frozen features to planning, the strongest "frozen premise works" anchor).
