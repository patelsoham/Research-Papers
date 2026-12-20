# Learning to Act without Actions (LAPO)

**Source:** [paper](https://arxiv.org/abs/2312.10812v2) · Weco AI / FAIR at Meta AI (front matter) · 27 Mar 2024 · arXiv:2312.10812v2.

**Venue:** [ICLR 2024](https://iclr.cc/virtual/2024/poster/17672), verified official listing: “2024 Spotlight Poster”.

**Code:** [LAPO](https://github.com/schmidtdominik/LAPO) · license/weights: not stated in paper; release not audited.

**Evidence depth:** main text + selected Appendices A.1–A.4; not an exhaustive code/literature audit.

## Motivations

Learn policy targets from video despite missing executed-action supervision: videos “lack the action labels required” (Abstract).

## Methodology

| Stage | Mechanism / supervision |
|---|---|
| Transition representation | Continuous inverse-dynamics (IDM) codes feed a vector-quantized bottleneck into a jointly trained next-frame forward-dynamics model (FDM): “predicts continuous latent actions” (§3.3); “trained jointly via gradient descent”, “apply vector quantization” (§4.1). |
| Latent behavior cloning | Predict IDM-generated codes from observations on the “same observation-only dataset” (§4.2); source action labels are withheld: “zero ground-truth action labels” (§1). |
| Offline grounding | Learn latent→executed-action decoder from labeled transitions; compose it “with the frozen latent policy” (§4.3). |
| Online grounding | Conceptually, §4.3 allows “fine-tune the entire composed policy”. Implemented §5 instead freezes “all convolutional layers”; two heads average logits, one supervised, one PPO: “trained in a supervised manner”, “trained via Proximal Policy Optimization”. Target interaction supplies actions and rewards, not action-free deployment. |

## How it differs / Limitations / Opportunities

| Status | Finding / implication |
|---|---|
| Author-stated limitations | Delays produce codes for “visible effects of an action”; “significant stochasticity can make” compression difficult (§6.4). Codes are “not necessarily state-invariant”, limiting state-blind decoding (§6.2). |
| Observed ablation | Without VQ, “loss was significantly lower”, yet “No-VQ ablation performs worse” online (§A.2). |
| Our interpretation | Prediction loss is not sufficient evidence of control utility. Fragmented clusters do not establish information loss: “latent-space policy still performs well” (§6.3). |

## Conclusions

| Protocol | Qualified result |
|---|---|
| Offline | “less than 256 labeled transitions” matches PPO-from-scratch trained for 4M steps, **not expert-level performance** (§6.2); larger datasets plateau below online decoding. |
| Online | Within 4M frames, LAPO can “fully recover expert performance”; PPO-from-scratch reaches “only 44% of expert performance” (§6.1). Figure 3 aggregates 16 games and is “averaged across 3 seeds”. |

## Ties to the project

**`direct-baseline` for Project B**, not demonstrated cross-embodiment transfer. Main evaluation is Procgen, with datasets “for each of the 16 games” (§1) and “approximately 8M frames” (§5). Codes connect “two consecutive observations” (§4.1); additional past context is “k = 1” (§5). Controlled robot camera/kinematics/dynamics shifts: not stated.

**Proposed experiment:** isolate each shift; compare target closed-loop success and grounding cost at fixed source-video, target-label, interaction, and compute budgets against target-only and matched unshifted-source LAPO. Then test extra action-free supervision. Count offline labels separately from online actions/rewards; do not infer negative transfer from cluster separation.

## Citations

Quotes anchor claims above. Source inconsistency: §5 describes an expert “trained with PPO for” 50M frames; §6.1 says “trained for 25M frames”. Do not derive an expert-training-budget ratio.

## References — closest work & alternative bridges

Provenance: LAPO §2 and References; descriptions below are LAPO's account, not independent deep-dives.

| Reference / role | Comparison |
|---|---|
| [target] [ILPO — Edwards et al., 2019](https://proceedings.mlr.press/v97/edwards19a.html) | Latent-policy comparator, not shift evidence: “latent policy rather than an IDM” (§2). |
| [mechanism] [FICC — Ye et al., 2023](https://openreview.net/forum?id=Sy-o2N0hF4f) | World-model bridge; opposite grounding direction: “mapping true actions to latent actions” (§2). |
| [background] [VPT — Baker et al., 2022](https://proceedings.neurips.cc/paper_files/paper/2022/hash/9c7008aff45b5d8f0973b23e1a22ada0-Abstract-Conference.html) | Actual-action pseudo-label bridge: IDM trained “on action-labeled data” (§2). |
