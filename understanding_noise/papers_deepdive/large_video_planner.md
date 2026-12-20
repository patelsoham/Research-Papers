# Large Video Planner — train video generation at scale, then retarget generated human motion to robots

**Source:** [paper](https://arxiv.org/abs/2512.15840) · MIT / UC Berkeley / Harvard · May 8, 2026 · [Project](https://www.boyuan.space/large-video-planner/).
**Code:** [video model](https://github.com/buoyancy99/large-video-planner) · [video-to-robot pipeline](https://github.com/zcyqyq/lvp-video2robot) · license not stated · model, data, and training code released ("open-source our model, data, and training code," §6).

## Motivations

VLA transfer is asymmetric because web image-language pretraining is followed by a "narrow amount of robot data" (§1). LVP instead treats internet video as a source of state-action plans: videos "naturally encode state-action plans" and expose temporal dynamics absent from static image-text pairs (§1).

## Methodology

LVP is a two-stage generate-video-then-act system:

1. **Video planner.** Starting from Wan 2.1 I2V 14B, the authors "train on the full dataset for 60k steps" and then fine-tune 10k steps on low-camera-motion clips (§3.1). Diffusion Forcing assigns separate noise levels to history and future frames; History Guidance strengthens adherence to context images.
2. **Action-focused pretraining data.** LVP-1M contains "1.4M short clips" from four robot and four human-video sources, temporally aligned to human speed and paired with action-centric captions (§3.2).
3. **Action extraction.** HaMeR estimates per-frame MANO hands, MegaSAM supplies 4D-consistent depth and camera poses, and Dex-Retargeting maps hand keypoints to robot joints (§3.3). The wrist trajectory is calibrated into the robot frame, then cuRobo solves arm IK.
4. **Execution.** The resulting arm and hand trajectories are synchronized and executed open-loop; the paper states the "overall robot execution framework is run in an open-loop manner" (§5).

### Action extraction, visually

```text
Example generated video: "pick up the cup"

frame 0          frame 1          frame 2          frame 3
open hand   ->   approaching  ->  fingers close -> cup lifts
    |                 |                |                |
    +-----------------+----------------+----------------+
                              |
                              v
HaMeR runs on each RGB frame:
"What 3D human-hand pose best explains these pixels?"
                              |
        per-frame MANO mesh + finger articulation
                   + wrist orientation
                              |
                              v
MegaSAM runs across the sequence:
"How did the camera and scene move, and how far away is the wrist?"
                              |
       depth + camera poses + aligned 3D wrist path
                              |
                              v
       fill missing frames and smooth the trajectory
                              |
                 +------------+------------+
                 |                         |
                 v                         v
       Dex-Retargeting              camera-to-robot
       human finger geometry        calibration
       -> robot finger joints       video frame -> robot frame
                 |                         |
                 |                         v
                 |                    cuRobo IK
                 |                    wrist poses -> arm joints
                 +------------+------------+
                              v
              synchronized arm + finger commands
                              v
                   open-loop robot execution
```

| Component | Input -> output | What it means | Example alternatives |
|---|---|---|---|
| **HaMeR** | RGB frame -> MANO hand mesh, finger articulation, wrist orientation | A hand-pose estimator. **MANO** is a parameterized 3D human-hand model; HaMeR fits that model independently to each frame. It captures hand shape and articulation, but its translation can drift without temporal consistency (§3.3). | **WiLoR** for newer in-the-wild mesh recovery; **FrankMocap** for an older, lighter 3D pipeline; **MediaPipe Hands** for fast sparse landmarks rather than a full mesh. |
| **MegaSAM** | Video -> per-frame depth, camera intrinsics, and camera poses | A dynamic-scene reconstruction system. It separates camera motion from hand motion and back-projects the detected wrist into a common 3D frame, giving LVP a 4D-consistent trajectory: 3D position through time (§3.3). | **DROID-SLAM** for learned visual SLAM; **COLMAP/ORB-SLAM** for mostly static scenes; **DUSt3R/MonST3R** for learned 3D or dynamic-scene reconstruction. |
| **Temporal cleanup** | Noisy or missing wrist poses -> continuous trajectory | Missing positions are linearly interpolated, rotations use SLERP, and a causal Savitzky-Golay filter smooths the result (§3.3). | Cubic splines, Kalman filtering/smoothing, Gaussian-process trajectories, or learned temporal pose refinement. |
| **Dex-Retargeting** | Human-hand keypoints -> robot finger-joint angles | Solves an optimization that makes the robot hand imitate the human hand despite different joint structures. It handles the fingers, not the robot arm (§3.3). | Direct joint mapping; fingertip-position IK; vector retargeting; contact-aware optimization; a learned human-to-robot mapping. |
| **Calibration** | Wrist poses in the first-camera frame -> wrist poses in the robot frame | Applies a fixed camera-to-robot transform so a motion measured in video coordinates lands in the robot workspace (§3.3). | Fiducial-marker or checkerboard hand-eye calibration; online pose registration; learned camera-to-robot alignment. |
| **cuRobo IK** | Desired wrist position/orientation -> robot arm-joint trajectory | **Inverse kinematics** asks which shoulder, elbow, and wrist joint angles place the robot hand at each desired 3D pose (§3.3). | **MoveIt**, **Drake**, **Pinocchio**, or a custom numerical IK and trajectory optimizer. |
| **Open-loop execution** | Arm joints + finger joints -> motion | Plays the synchronized trajectory without observing errors and replanning; disturbances or extraction mistakes therefore persist (§5). | Closed-loop visual servoing, trajectory tracking with object feedback, or model-predictive control and replanning. |

These are plausible replacements at the same pipeline interfaces. LVP does **not state** a head-to-head ablation showing that HaMeR, MegaSAM, Dex-Retargeting, or cuRobo is optimal relative to these alternatives.

The key separation is: **HaMeR estimates hand pose; MegaSAM places that pose consistently in 3D; Dex-Retargeting converts human fingers to robot fingers; calibration and cuRobo convert the human wrist path to robot-arm motion.** This is decoded-pixel geometry, not direct action decoding from LVP's latent space.

#### What exactly enters and leaves HaMeR?

For each time step $t$, HaMeR receives the RGB pixel array $I_t$ for that frame (with the hand detected/cropped by the implementation). It is a **single-frame** model: the HaMeR paper calls it a "single-frame approach," while LVP says it predicts the hand "in each video frame independently" (§3.3).

Its outputs describe an estimated 3D hand:

| Output | Representation | Interpretation |
|---|---|---|
| **MANO shape** | Low-dimensional shape parameters | Adjusts one human-hand template for properties such as palm proportions and finger lengths. Shape should remain approximately constant across a clip. |
| **Finger articulation / pose** | A rotation for each modeled hand joint | Describes how each finger segment bends and spreads relative to its parent. These are joint **rotations**, not robot motor commands and not necessarily absolute world positions. |
| **Hand mesh $V_t$** | 778 connected vertices, each with estimated $(x,y,z)$ coordinates | A deformable 3D surface for the complete hand. The fixed MANO topology connects the vertices into 1,538 triangular faces, producing a surface rather than only a sparse skeleton. Joint locations/keypoints can be regressed from this mesh. |
| **Global wrist orientation $R_t$** | A 3D rotation, $R_t\in SO(3)$ | Tells which way the whole hand is facing relative to the camera: for example, palm-down versus palm-facing-camera. It does not say where the wrist is located. |
| **Wrist translation** | An estimated 3D position relative to the camera | Tells where the wrist is, but LVP reports that HaMeR's per-frame translations "tend to drift." LVP therefore replaces/refines this part using MegaSAM depth (§3.3). |

So the HaMeR output contains 3D geometry, but it is **camera-relative and monocularly estimated**, not yet a reliable metric trajectory in the robot's world frame. LVP keeps HaMeR's articulation and wrist orientation, then uses MegaSAM to recover a temporally consistent wrist position.

The 778 mesh points are not the main computational concern. HaMeR predicts a compact set of MANO pose, shape, and camera parameters; the fixed MANO model then expands those parameters into all 778 vertices. Storing one float32 mesh requires only about 9 KB (`778 vertices x 3 coordinates x 4 bytes`). Most computation is instead in detecting the hand and running HaMeR's large image transformer once per frame.

#### Which stages run per frame?

| Stage | Per-frame or sequence-level? |
|---|---|
| HaMeR | Applied independently to every frame; frames may be batched computationally |
| MegaSAM | Processes correspondences across the video sequence to estimate depth and camera motion |
| Wrist back-projection | Computed for each frame using that frame's wrist pixel and depth |
| Interpolation and smoothing | Operate across the completed trajectory |
| Dex-Retargeting | Solves a robot finger configuration for each hand pose |
| cuRobo IK | Produces arm configurations for the desired wrist trajectory |

This is computationally heavier than directly predicting actions, but the paper does **not state a module-by-module extraction latency**. Its stated several-minute latency is for generating one video plan on one A100 (§5), so that number should not be attributed to HaMeR alone.

### Alternative ways to extract or produce actions

There are two fundamentally different comparisons: **post-hoc extraction methods still generate a video first**, while **latent/direct methods avoid reconstructing actions from generated pixels**.

| Family and example | How actions are obtained | What it improves over LVP | Main cost or limitation |
|---|---|---|---|
| **Geometric reconstruction and retargeting: LVP** | HaMeR + MegaSAM recover human motion; Dex-Retargeting + IK convert it to robot joints | No task-specific learned inverse-dynamics model; interpretable 3D trajectory; modules and target embodiment can be exchanged | Must generate pixels, see the hand, recover depth, calibrate frames, and solve retargeting/IK; errors compound; open-loop; one plan takes "several minutes" on one A100 (§5) |
| **Learned inverse dynamics: UniPi, VPT** | Train a model on action-labeled transitions to predict the action that connects frame $o_t$ to $o_{t+1}$ | Skips explicit hand meshes, camera reconstruction, and manual kinematic retargeting; neural inference can be fast | Needs action labels and usually learns an embodiment/domain-specific mapping; ambiguous visual transitions may admit multiple actions. UniPi still pays video-generation cost ("a minute to generate," §6 of UniPi) |
| **Dense correspondence / optical flow: AVDC** | Track pixel or feature motion between generated frames, combine it with depth/geometry, and convert the displacement into control | Does not require a full human-hand model or a learned IDM; useful for visible object/end-effector motion | Still generates video; flow breaks under occlusion, textureless regions, large motion, or hallucinated geometry; does not directly recover force or finger articulation |
| **Learned latent actions: LAPA, ViPRA** | Train a bottleneck/quantizer to encode the transition between frames, then learn a small decoder from latent actions to robot actions | Avoids HaMeR, MegaSAM, and pixel-space retargeting at deployment; ViPRA reports control "up to 22 Hz" | The action space is manufactured through training, not discovered in a frozen model; grounding remains embodiment-specific. ViPRA uses 100-200 teleoperated demonstrations |
| **Joint video-action model: DreamZero** | Fine-tune one model to denoise future video and action chunks together | No separate post-hoc extractor; actions stay coupled to predicted dynamics; replaces predicted context with real observations for closed-loop control | Requires action-supervised fine-tuning and added action/state interfaces; still heavy: about 7 Hz on two GB200 GPUs after a reported 38x speedup |
| **Direct video-model policy: Cosmos Policy** | Encode actions as latent frames and fully fine-tune the video model to denoise them directly | Removes decoded-video reconstruction; direct mode takes 0.16-0.95 s per action chunk on one H100 | No longer action-blind or frozen; needs robot demonstrations. Best-of-N planning is slower at about 5 s per chunk |
| **Direct VLA / behavior cloning** | Map images, language, and proprioception directly to robot-action chunks | Usually the shortest inference path; supports reactive closed-loop execution | Requires action-labeled robot data and may inherit static-image rather than motion pretraining priors |
| **Frozen latent-space readout: this project** | Probe a frozen action-blind video model's noise, hidden states, or latent trajectories, then minimally ground the recovered structure to actions | Would avoid generating and reconstructing pixels while preserving the frozen/action-blind premise | Research hypothesis, not an established result; must beat a frozen-feature IDM baseline and show that the representation contains readable action structure |

No method removes every trade-off. LVP's main advantage is **label-free, interpretable geometric grounding from human video without training a task-specific action predictor**. Its main disadvantage is the long and brittle chain from generated pixels to open-loop control. Learned IDM and latent/direct policies shorten that chain and can reduce latency, but they pay with action labels, embodiment-specific training, or loss of LVP's action-blind model premise.

For flow-matching noise level $k$,

$$
z_k=(1-k)z_0+k\epsilon, \qquad \epsilon\sim\mathcal N(0,I),
$$

and the model learns the video-latent flow from noisy context (§3.1). This noise is a candidate analysis surface, but LVP itself reads actions from decoded pixels rather than from noise or denoising states.

## How it differs / Limitations

| vs prior practice | what LVP does | limitation or project consequence |
|---|---|---|
| VLA robot foundation models | Uses video as the "primary modality" and generates human/robot motion plans (§1) | It does not directly emit actions; control depends on post-hoc reconstruction and retargeting |
| Generic I2V models | Continues training Wan on action-focused video and uses Diffusion Forcing plus History Guidance | LVP's 59.3% task-complete rate exceeds Wan's 39.3% on the 100-task test (§4.2, Table 2), but this does not isolate generic pretraining from robot/action-video specialization |
| Learned inverse dynamics | Uses geometric reconstruction and embodiment retargeting rather than an IDM | Requires visible hands, metric reconstruction, camera-to-robot calibration, IK, and morphology-specific retargeting (§3.3) |
| **Stated limitation: latency** | A plan "takes several minutes" on one A100 (§5) | Direct real-time deployment is intractable |
| **Stated limitation: extraction errors** | Open-source 4D and hand estimators "can make mistakes" (§5) | Perception failures propagate directly to control |
| **Stated limitation: embodiment** | Parallel-jaw retargeting is "challenging due to its much lower" degrees of freedom (§5) | Human-hand plans do not define a universal robot action representation |
| **Stated limitation: feedback** | Execution is open-loop and "not sufficient for accomplishing dexterous tasks" (§5) | Reported success does not establish robust closed-loop control |

## Conclusions

On 100 independently proposed tasks, LVP reaches 59.3% average task-complete and 44.0% perfect-task success, versus 39.3% and 20.5% for Wan (§4.2, Table 2). Real-robot trials show nonzero zero-shot execution across parallel-gripper and dexterous-hand tasks, but success is task-dependent and often below 50% (§4.3, Figure 8).

## Ties to the project

`proof-of-premise` · `contrast-baseline` · `valid-probing-target` (qualified).

LVP is a strong proof that an action-blind video generator can synthesize task-relevant motion and that generated motion can be grounded to control. It is also the exact **generate-video-then-act** baseline the project aims to avoid: actions are extracted after pixel decoding through HaMeR, MegaSAM, Dex-Retargeting, calibration, and IK, rather than discovered inside the frozen representation.

The released LVP checkpoint has no action input or output, so it is technically an action-blind probing target. However, it was explicitly trained on robot demonstrations and action-focused human clips. A positive probe could therefore reflect **soft action leakage** from specialized data. The clean experiment is paired: probe base Wan 2.1 and frozen LVP with the same bottleneck. Improvement only in LVP would weaken the claim that action readability is a free property of generic internet-scale video pretraining; similar structure in base Wan would strengthen it.

LVP also provides a direct test surface for the new noise hypothesis: compare raw noise, intermediate denoising states, and local noise-to-motion Jacobians against its decoded-pixel retargeting pipeline. The latent method must improve label efficiency, robustness, or latency; merely matching the final video trajectory would not establish value.

## Citations

- **Video-first premise:** videos "capture spatio-temporal sequences of states and actions" — Abstract; "naturally encode state-action plans" — §1.
- **Generation and extraction:** produces "zero-shot video plans" that are post-processed into "executable robot actions" — Abstract.
- **Backbone and training:** "pre-trained video foundation model, WAN 2.1 14B"; "60k steps" plus "additional 10k steps" — §3.1.
- **Dataset:** "1.4M short clips" and "4.1 million captioned clips" after repeated captions — §3.2.
- **Retargeting stack:** "hand reconstruction model: HaMeR," "dynamic scene reconstruction model, MegaSAM," and "use Dex-Retargeting" — §3.3.
- **Video evaluation:** "100 in-the-wild manipulation prompts"; LVP 59.3% Level 3 and 44.0% Level 4 — §4.2, Table 2.
- **Robot evaluation:** two "distinct robot morphologies" and released-checkpoint π0/OpenVLA baselines without fine-tuning — §4.3.
- **Limitations:** "takes several minutes"; estimators "can make mistakes"; execution is "open-loop" — §5.
- **Release:** "open-source our model, data, and training code" — §6.

## References — pure-video & video-generation

- **Wan: Open and Advanced Large-Scale Video Generative Models** (Wan Team, 2025) — initialization and strongest ablation baseline; the base action-blind checkpoint remains the cleaner project target. **[target]**
- **Diffusion Forcing** (Chen et al., 2024) — independent per-frame noise levels for flexible history conditioning and rollout. **[mechanism]**
- **History-Guided Video Diffusion** (Song et al., 2025) — context-frame guidance used to improve temporal grounding. **[mechanism]**
- **Learning Universal Policies via Text-Guided Video Generation / UniPi** (Du et al., 2023) — earlier generate-video-then-IDM control pipeline. **[background]**
- **Gen2Act** (Bharadhwaj et al., 2024) — human video generation for generalizable robot manipulation. **[background]**
- **Cosmos World Foundation Model Platform** (Agarwal et al., 2025) — action-blind video baseline and alternative probing target. **[target]**

**Reference audit commands:** `grep -ic 'Wan' /tmp/video_planner_enables_control.txt` → 50; `grep -ic 'Diffusion forcing' ...` → 13; `grep -ic 'History-guided video diffusion' ...` → 1; `grep -ic 'Learning universal policies via text-guided video generation' ...` → 1; `grep -ic 'Gen2act' ...` → 1; `grep -ic 'Cosmos' ...` → 5; `grep -ic 'Flow matching' ...` → 3.