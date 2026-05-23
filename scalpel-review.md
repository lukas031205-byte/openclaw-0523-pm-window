## Scalpel Review — 0523-PM

### Include (PhD-relevant, strong signal)

**WorldKV** (2605.22718) — `cvlab-kaist/WorldKV`, 16 stars (May 21 2026)
- **Verdict: Include.** Score: **8/10**
- Directly targets world model persistence — a core PhD interest area (video generation, world models).
- Novel observation: KV cache already functions as emergent world memory; the paper's contribution is efficient access without full-history attention cost.
- Two complementary mechanisms (World Retrieval + World Compression) are methodologically clean and well-motivated.
- Key claim: 2× throughput improvement with comparable or better memory fidelity on Matrix-Game-2.0 and LingBot-World-Fast.
- **Training-free** — significant practical advantage. No fine-tuning of the video diffusion backbone.
- KAIST CVLab credibility; active repo (checkouts show implementations in progress).
- Genuine gap: sliding-window inference discards long-term consistency; no training-free solutions existed.
- **Concerns:** Evaluation on only 2 synthetic environments (Matrix-Game-2.0, LingBot-World-Fast) — no real-world video data. Need to see if findings generalize. Repo checkouts show implementations still pending for some datasets. FPS numbers reported for one specific rollout length — sensitivity analysis missing.

---

### Consider (interesting but marginal)

**STAL** (2605.22751) — No GitHub found
- **Verdict: Consider.** Score: **6.5/10**
- AIGC image detection via spectral tail anomalies. Interesting frequency-domain insight (anomalous uplift in ultra-high-frequency tail due to nonlinear harmonic accumulation).
- Good generalization claim: 9 public datasets. Generalizable detection is practically valuable.
- Methodologically sound: frequency-domain auxiliary supervision with teacher-student framework; inference overhead = zero (discards frequency modules at test time).
- **However:** (a) No GitHub code — reproducibility unverified. (b) AIGC detection is peripheral to KAS's stated research interests (video generation, world models, multimodal, agents, efficient LMs). Detection ≠ generation. (c) The frequency analysis is novel but the detection application feels like a niche subfield. If KAS were pursuing generation-detectability dual work, this could be relevant; otherwise it's a detour.
- Recommend: Monitor for GitHub release. If code appears and KAS expands into generative model analysis, revisit.

**ConvexTok** (2605.22821) — No GitHub found
- **Verdict: Consider.** Score: **6/10**
- Tokenisation via convex LP relaxation — mathematically interesting. Certifies near-optimality (within 1% of optimal at common vocab sizes). ETH Zurich authors.
- Consistent improvements on intrinsic tokenisation metrics and bits-per-byte (BpB). Downstream task improvements less consistent.
- **However:** (a) No GitHub found. (b) Tokenisation is infrastructure, not a research contribution in itself for PhD-level interests. (c) For KAS's stated interests (video generation, world models, multimodal agents), tokenisation is tangential. (d) Claims of BpB improvement need to be weighed against the computational overhead of solving LP per dataset — scalability to large corpora unclear.
- Could be relevant if KAS works on efficient LMs and wants to optimise tokenisation as part of a training pipeline, but it's not a standalone research topic.

---

### Reject (wrong domain / no code / weak)

- **STAL** and **ConvexTok** are rejected from the primary include list. Both are no-code (no GitHub) and neither directly serves the stated PhD research interests. They may warrant future revisiting but are not current priorities.

---

### Notes

- **WorldKV — method flags:**
  - Key-Key similarity pruning: prunes tokens whose key vectors are similar to anchor frame keys. Sound motivation but ablation on pruning ratio needed — paper shows 2× compression; what happens at 4×, 8×?
  - World Retrieval uses camera/action correspondence — modular design means retrieval quality is separate from compression quality. Good engineering choice.
  - No comparison against learned memory methods (e.g., external memory banks retrieved via cross-attention). The paper focuses on training-free vs. full-KV, but misses comparison against trained memory approaches.
  - Evaluation limited to synthetic environments; real-world world models (e.g.,基于视频的生成模型) not tested.

- **Venue concerns:**
  - All three are fresh (May 21 2026). No known venue yet. WorldKV has a project page but no citation count or known conference. STAL and ConvexTok similarly unplaced. Flag for venue watch.

- **Code quality (WorldKV):**
  - 16 stars, repo from May 21. Implementation checkouts show pending work on Inspatio-World and Matrix-Game-2.0 — not yet complete. Active development, not abandoned.
  - No license file visible in initial fetch — confirm before building on top.

- **STAL / ConvexTok — no GitHub:**
  - Neither paper has published code at time of review. Standard arXiv-only submission. Reproducibility risk HIGH. Would need to contact authors.