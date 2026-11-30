# Weekly summary

## The week in one paragraph
Seven digests this week split into three clusters: a large-scale empirical security study, two papers on recovering metric scale from scale-free feed-forward 3D/depth models, and four UAV-perception papers leaning on frozen foundation models for domain generalization, data synthesis, or distillation. The standout is the GitHub prompt-injection census, which found real attacks are rare (2%) but an unauthenticated "first-party orchestration" control channel is growing fast and spoofable. The metric-scale papers (S³-SLAM, ProManO) both show principled fixes beat naive similarity-only baselines, but each has real, non-trivial failure modes the authors document rather than hide. The UAV cluster is uniformly promising-but-capped: every method narrows a gap (domain, sim-to-real, label cost) without closing it, and several rely on mismatched or weak baselines. Nothing this week is simulation-free, baseline-uncontested, and unqualified at once — read the caveats before the headline numbers.

## Themes
- **Agentic AI risk, measured rather than demoed** — *Who Is Prompt-Injecting Coding Agents?* is the only paper doing field measurement (142.7M GitHub items) rather than lab demonstration or simulation. It establishes that indirect prompt injection on GitHub is real but rare (2% of findings), and that the dominant, fast-growing use of hidden AI-directed text is legitimate projects' own unauthenticated agent-coordination channels — a genuinely new risk category, though attack-effectiveness numbers come from an offline mock-tool replay of only 43 items.
- **Recovering real-world scale from scale-free feed-forward geometry** — *S³* and *ProManO* both start from the same problem (foundation/feed-forward 3D models are internally consistent but not metric) and both show that naive corrections (single global scale, or raw similarity transforms) are insufficient, replacing them with principled fusion/estimation schemes. Collectively they establish that "it's better than the naive baseline" holds on average but not uniformly — S³ has large, seed-dependent tracking failures on ScanNet and is beaten by its own simplest baseline on some sequences; ProManO's gains concentrate in only two of three theorized degrees of freedom and are weaker on some KITTI-360 sequences.
- **UAV detection via frozen foundation-model backbones** — *IRadiDINO* and *Adapt, Label, Distill* both freeze a large pretrained model and add lightweight adapters/distillation to cut labeling cost or cross-domain brittleness. Both show real, incremental gains (2-3 AP/F1 points in controlled comparisons) but also lean on weak or mismatched baselines for their headline numbers (IRadiDINO's +25.59pp claim compares against segmentation-not-detection methods; Adapt-Label-Distill's SSOD baseline is an uncontrolled, single-seed adaptation) and show negative/negligible transfer in some subdomains.
- **Synthetic and weakly-supervised data pipelines for UAV perception** — *WorldUAV* and the *ROS2 HITL SAR* framework both use generative/foundation models to manufacture training signal cheaply (video-model compositing; simulated RGB-D fusion) rather than collecting more real data. Both report real gains but neither establishes the method stands alone: WorldUAV-only training stays well below real-data training, and the SAR paper's strongest numbers are simulation-only, with only an 80% zero-shot gesture-accuracy figure as real-world evidence.

## Read these
- *Who Is Prompt-Injecting Coding Agents?* — the week's only large-scale field measurement rather than simulation or lab demo, and it overturns the expected narrative (orchestration, not attack, dominates the surface).
- *ProManO* — a rare provable result in this batch (a 10-DoF manifold theorem explaining why prior metric-upgrade transforms were wrong), with a "never worse than the simpler baseline" guarantee that's actually validated.
- *S³* — unusually transparent about where its own mechanisms fail (seed-dependent divergence, a trivial baseline beating the full system on one sequence); worth reading as much for its honest ablation culture as for the method.

## Skip unless
- *IRadiDINO* — unless you need UAV thermal-IR vehicle detection and can tolerate that its biggest reported margins come from comparisons against mismatched (segmentation-oriented) baselines.
- *WorldUAV* — unless you need cheap synthetic UAV training data specifically as a supplement to real data, not a replacement.
- *Adapt, Label, Distill* — unless you're deploying a small edge detector in a specialized domain with ~5% labels and can accept that gains are inconsistent across domains (negative on two of six).
- *A ROS2 HITL Framework for UAV SAR* — unless you specifically want simulation-stage evidence that RGB-D fusion beats RGB-only gesture control under fog; the real-world evidence is a single 80% zero-shot number.

---

_Per-paper digests: [index.md](index.md)_
