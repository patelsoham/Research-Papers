# LAC-WM — motion-supervised world conditioning, not latent-policy transfer

**Source:** [paper](https://arxiv.org/abs/2610.10846v1) · Huang et al.; Stanford / partly Meta FAIR Robotics (affiliations: “Work partially done while at”).
**Version/date:** arXiv:2610.10846v1 · “7 Oct 2026” (header) · [official ICML 2026 poster](https://icml.cc/virtual/2026/poster/63978).
**Code:** [official repository](https://github.com/qingh097/Latent_action_world_model) via [project](https://lacwm.github.io/); license/weights: **not stated in paper**.
**Evidence depth:** main text + selected appendices A.1–A.6; reference abstracts below; not a code audit.

## Motivations

Unify heterogeneous action spaces for transferable world models, rather than latent-output policies:
“Instead of focusing on policy” (§2).

## Methodology

- **Representation:** IDM (inverse dynamics) encodes image pairs into continuous transition codes; FDM (forward dynamics) predicts next embeddings
  (“two consecutive embeddings”, §3.1). IDM/FDM/motion decoder “are trained end-to-end” (§3.1);
  V-JEPA2 stays frozen (“which is frozen during”, §4.2).
- **Supervision:** reconstruction plus cross-augmentation and “supervised motion decoding loss” (§3.1).
  Robot end-effectors, human hands, and camera extrinsics supply labels (§4.2: “human hand poses annotations”).
  This main model is **not action-free**.
- **Scale/horizon:** EgoDex/Agibot/Droid, 50,000 trajectories each; five-step chunks
  (“actions into 5-step sequences”, §4.2).
- **Grounding:** 7,265 labeled bimanual Franka/Allegro (BFA) trajectories (“7,265 trajectories collected”, §4.3).
  Train raw-action projector and LoRA-adapt IDM/FDM (“maps explicit raw actions”, §3.2);
  inference uses projector + FDM, not a latent-output BC policy.
- **Planning:** rank vision-language-action (VLA) candidates against demonstration subgoals (“one demonstration trajectory”, §6.2).
  BFA's VLA additionally uses “2000 successful demonstrations” (§A.6).

## How it differs / Limitations / Opportunities

| Status | Evidence and boundary |
|---|---|
| Observation-only diagnostic | Fig. 2 panel 3's IDM **without motion decoder** separates Droid from EgoDex/Agibot: “distinct from that of Droid” (§5). Panel 4 adds motion supervision and shows “strong cross-dataset alignment” (Fig. 2, §5). |
| Qualitative failure | No-motion-decoder videos show “duplicated hands and floating objects” (§5, Fig. 3). This diagnoses world-conditioning, not demonstrated policy-transfer failure. |
| Skeptical reading | Table 3 jointly removes motion decoding **and** cross-augmentation (“without the motion decoding loss”, §6.2); their individual causal contributions remain unisolated. |
| Scaling distinction | Fig. 4 changes data amount and embodiment diversity together. Fig. 5 also tests fixed-total-data diversity (“same amount of trajectories”, §6.2, Fig. 5). |
| Author-stated limits | Labels are intentional (“pretraining datasets include motion labels”, §7); label-free pretraining and hardware validation remain future work (“real-world data collection”, §7). |

## Conclusions

- Dexterous average task S.R.: **0.22 ± 0.02 versus 0.15 ± 0.04** for EAC-WM;
  46.7% relative improvement, but “overall S.R. remains low” (§6.2, Table 2).
- Modified LIBERO: **82.4% → 92.0%**, **9.6 percentage points**, approximately 11.7% relative;
  five tasks / 125 episodes (“five unseen LIBERO tasks”, §6.2, Table 4).

## Ties to the project

**Roles: failure-analysis; adjacent cross-embodiment-transfer.** Mixed camera/body datasets motivate B,
but do not isolate observation from embodiment shifts. Its codes are a “condition for the forward dynamics”
(Fig. 1, §3), not policy-output targets. **Interpretation:** clustering alone does not establish negative control transfer.

**Proposed controlled test:** withhold source actions; match source videos, compute, and target labels.
Isolate camera shift before morphology on shared feasible effects; specify frame/horizon and trained/frozen components.
Compare latent-BC + target grounding against target-only, no-shift-source, and frozen-feature-IDM controls.
Measure held-out closed-loop success and grounding-versus-label curves with uncertainty, not just clusters.
Only pursue an action-free remedy if control degrades. Robots, budgets, and infrastructure: **not stated**.

## Citations

Abstract's “disjoint action representations across embodiments” concerns explicit conditioning.
The observation-only evidence is instead §5/Figs. 2–3: a limited diagnostic, not universal latent-policy failure.

## References — closest work & alternative bridges

Verified LAC-WM bibliography chains; abstract-level screening.

| Reference / chain | Role and evidence |
|---|---|
| [LAPA](https://arxiv.org/abs/2410.11758) ← Ye et al. (§2) | **[target] direct-baseline:** policy learns to “predict these latent actions” (LAPA Abstract). |
| [DynaMo](https://proceedings.neurips.cc/paper_files/paper/2024/hash/3b8db54b629e00537b59cbc6612026d7-Abstract.html) ← Cui et al. (§2) | **[mechanism] representation comparator:** “learning visual representations” (DynaMo Abstract), not automatically an aligned action interface. |
| [V-JEPA 2](https://arxiv.org/abs/2506.09985) ← Assran et al. (§3.1) | **[background] alternative-bridge:** “planning with image goals” (V-JEPA 2 Abstract); also LAC-WM's frozen backbone (§4.2). |
