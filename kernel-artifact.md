# Kernel Artifact — 0523-PM Window (2026-05-23)

## Window Summary

- **Date:** 2026-05-23 19:00–23:30 UTC
- **Scout:** 3 new papers verified, 1 confirmed GitHub + 2 no-code
- **Scalpel:** 1 Include, 2 Consider, 0 Reject
- **Model:** MiniMax-M2.7
- **Workflow run:** rwr_mpibb1wb_7716c4e7

## New Standouts This Window

| Paper | arXiv | GitHub | Stars | Score | Scalpel Verdict |
|-------|-------|--------|-------|-------|-----------------|
| WorldKV | 2605.22718 | cvlab-kaist/WorldKV | 16 | 8/10 | Include |
| STAL | 2605.22751 | — | — | 6.5/10 | Consider |
| ConvexTok | 2605.22821 | — | — | 6/10 | Consider |

### WorldKV (Include — 8/10)

- **Contribution:** KV-cache as emergent world memory — training-free access without full-history attention cost
- **Mechanisms:** World Retrieval (camera/action correspondence) + World Compression (key-key similarity pruning)
- **Key claim:** 2× throughput, comparable memory fidelity on Matrix-Game-2.0 and LingBot-World-Fast
- **Why PhD-relevant:** World model persistence in video generation — directly serves stated research interest
- **Flags:** Evaluation on 2 synthetic envs only, no real-world video data; repo still in development

### STAL (Consider — 6.5/10)

- AIGC image detection via spectral tail anomalies
- No GitHub — reproducibility unverified
- Peripheral to PhD interests (detection ≠ generation)

### ConvexTok (Consider — 6/10)

- Tokenisation via convex LP relaxation
- No GitHub — reproducibility unverified
- Tangential to PhD interests (infrastructure, not standalone contribution)

## 60-Day Standout List Update

- **Previous count:** ~34 confirmed GitHub papers
- **New additions this window:** 1 paper (WorldKV)
- **Updated count:** ~35 confirmed GitHub papers

### Full 60-Day Standout List

| Paper | arXiv ID | GitHub | Stars | Venue | Notes |
|-------|----------|--------|-------|-------|-------|
| Stream-R1 | — | — | — | — | Prior confirmed |
| RLA-WM | — | — | — | — | Prior confirmed |
| Matrix-Game 3.0 | — | — | — | — | Prior confirmed |
| A2RD | — | — | — | — | Prior confirmed |
| PixelREPA | — | — | — | — | Prior confirmed |
| MegaStyle | — | — | — | — | Prior confirmed |
| UniDoc-RL | — | — | — | — | Prior confirmed |
| NearID | — | — | — | — | Prior confirmed |
| STAS | 2603.17825 | — | — | — | Training-free activation steering |
| GWAgent | 2605.11280 | — | — | — | Interpretable gravitational waves |
| Agentick | 2605.06869 | — | — | — | Agent benchmark |
| Claw AI Lab | 2605.22662 | — | 1391 | — | Multi-agent autonomous research |
| Gated DeltaNet-2 | 2605.22791 | — | 92 | — | Long-context linear attention |
| SegCompass | 2605.22658 | ZhenyuLU-Heliodore/SegCompass | 6 | CVPR 2026 | SAE reasoning segmentation |
| MuKV | 2605.22269 | — | 0 | CVPR 2026 | Multi-grained KV cache |
| DeltaDirect | 2605.22823 | — | 7 | — | Directional motion blindness |
| **WorldKV** | 2605.22718 | cvlab-kaist/WorldKV | 16 | cs.CV | **NEW** — world memory KV compression |

## Notable Flags

| Flag | Paper | Issue |
|------|-------|-------|
| ⚠️ No GitHub | STAL, ConvexTok | Reproducibility HIGH RISK |
| ⚠️ Synthetic eval only | WorldKV | Matrix-Game-2.0, LingBot only; no real-world video |
| ⚠️ Repo in development | WorldKV | Implementation pending on some datasets |
| ⚠️ CVPR 2026 unverified | SegCompass, MuKV | Conference not happened; could be accepted or under review |