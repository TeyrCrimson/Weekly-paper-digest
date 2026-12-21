# Weekly summary

## The week in one paragraph
This week's papers mostly concern UAVs and robots that perceive and decide with limited compute or bandwidth. Most of the evidence is simulated, synthetic, single-dataset or single-run. The best-supported results are narrow: onboard versus ground detection under simulated packet loss, and a tiny-MCU distillation recipe that matches ground-truth fine-tuning. Headline claims often run ahead of the digests' evidence, for example "consistently dominates," "superior restoration," and "onboard may be preferable even when the link works." Baselines are frequently unmatched or incomplete, and several results rest on authors' own prior components. One paper, the VLM box-hint defence, is off-theme and was kept only as its topic's single best match (relevance 4/10).

## Themes
- **Onboard vs. offboard compute under constraints.** *When Should Drones Detect Objects Onboard?*, *On-the-fly Knowledge Distillation of Vision Foundation Models on Ultra-low-power MCUs*, and *Autonomous Aerial Man-Overboard Search Operations* all ask what a drone can do on its own. Together they show onboard inference is viable and that the link can erase offloading's edge. The link results are simulated: no retransmission, one model pair, and no real radio traces. The MCU result covers one task and one dataset, and the teacher still reaches only 77.9% against the student's 57.85%. The man-overboard system is six mannequin trials in mild daylight, with no comparison against simpler search strategies.
- **Metric, drift-bounded 3D reconstruction and mapping from video.** *VIREO*, *MoM: Metric World Mapping on Maps* and *On-the-Fly S3D* each add an anchor to feed-forward 3D models: VINS landmarks, OSM map tiles, or SfM depth. Collectively they show that anchoring fixes scale and drift. Comparisons are largely not like-for-like, because baselines lack the extra sensor or map. VIREO's trajectory gains over √VINS are small (about 0.1–0.5 cm), its ablations don't isolate the EDF components, and the S3D evaluation is narrow (three STPLS3D scenes). Only the abstract and the first half of S3D's method are in the digest, so I can't say more about its results.
- **Event and image restoration with physical priors.** *Connecting the Points: Trajectory-Constrained Inference (TraCE)* and *A Benchmark and Physics-Aware Framework for Joint UAV Low-Light Enhancement and Deblurring (UAV-DarkBlur / UAV-DBIR)* build structure into the pipeline: trajectories, or flight logs. TraCE uses one dataset and one sensor, and its headline 89.61% IoU is a single seed (five-seed mean 86.91). UAV-DBIR's gains of 0.3–0.7 dB PSNR are on synthetic data only, its real-image metrics are mixed, and its baselines don't get the flight states.
- **Robustness of VLMs to forged hints.** *Inverse Grounding Under Attack* is the only paper in this cluster, so no cluster-level claim is possible. Its defence is training-free and trades benefit against damage: a correct box pays part of the price. It was tested only against the authors' own attackers, with no expectation-over-transformation (EoT) style attack, and it needs access to the model's internal keys.

## Read these
- **When Should Drones Detect Objects Onboard?** It gives quantified break-even file sizes and loss thresholds with bootstrap intervals, and a control-model decomposition. Its digest also separates what the data supports from the conclusion's overreach, which its neighbours' digests don't do as well.
- **On-the-fly Knowledge Distillation of Vision Foundation Models on Ultra-low-power MCUs** is the most concrete deployed result: 15 runs, parity with ground-truth fine-tuning, and a quantization fix (37%→97% cosine similarity) that others can reuse. Read it with its modest absolute accuracy in mind.
- **MoM: Metric World Mapping on Maps** has the clearest ablations (max-mixture and null hypothesis), across three benchmarks. Treat its gains over map-free baselines as showing that map priors help.

## Skip unless
- **Connecting the Points (TraCE):** you work on event-camera tiny-object detection and can accept a single-dataset result.
- **VIREO:** you need a constant-memory feed-forward reconstruction on edge hardware. The speed claim is argued, not measured against ICP.
- **Autonomous Aerial Man-Overboard Search Operations:** you are building maritime SAR. The planner's benefit is unquantified and validation is weak against false positives.
- **On-the-Fly S3D:** you need online open-vocabulary labeling from UAV RGB. The method and its 11–25 pp mIoU gain over Open-Fusion and OVO are plausible, but the evaluation is narrow.
- **UAV-DarkBlur / UAV-DBIR:** you want a paired UAV telemetry and imagery dataset. Real-image benefit and downstream detection are unproven.
- **Inverse Grounding Under Attack:** you deploy hybrid linear-attention VLMs with box hints and have internal-key access. It is outside this week's UAV and robotics theme.

---

_Per-paper digests: [index.md](index.md)_
