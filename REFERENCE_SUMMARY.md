# HRM — Shortlist of key referenced papers (top picks)

Below are ten of the most relevant prior works cited by the HRM paper, with a short summary of each and why it matters for your research on hierarchical reasoning models.

1) Goodfellow, Bengio & Courville (2016) — Deep Learning
- Summary: The standard textbook covering deep learning fundamentals (optimization, architectures, regularization).
- Why relevant: Provides foundational concepts and references used throughout HRM (training, initialization, optimization).

2) Vaswani et al. (2017) — Attention is All You Need
- Summary: Introduced the Transformer architecture and self-attention mechanism.
- Why relevant: HRM contrasts its recurrent, hierarchical design against Transformers and Chain-of-Thought techniques built on Transformer backbones.

3) Bai, Kolter & Koltun (2019) — Deep Equilibrium Models (DEQ)
- Summary: Presents implicit-depth networks where a fixed point is solved, allowing constant-memory backprop via implicit differentiation.
- Why relevant: HRM's one-step gradient and fixed-point / equilibrium reasoning draw directly on DEQ theory and IFT approximations.

4) Graves (2016) — Adaptive Computation Time (ACT)
- Summary: Proposes a mechanism for variable computation per token/input in RNNs (learned halting).
- Why relevant: HRM's Adaptive Computational Time (ACT) and halting/Q-head ideas are conceptually and historically related to Graves' ACT.

5) Wei et al. (2022) — Chain-of-Thought prompting
- Summary: Demonstrates that LLMs prompted to produce intermediate reasoning steps can solve multi-step problems better.
- Why relevant: HRM positions itself as an alternative to CoT (latent hierarchical computation vs. token-level CoT).

6) Dehghani et al. (2018) — Universal Transformers
- Summary: Adds recurrence over Transformer layers and adaptive halting to improve generalization and iterative computation.
- Why relevant: Prior recurrent / looped Transformer work motivates HRM's idea of iterative, deeper computation while contrasting training stability issues.

7) Scellier & Bengio (2016) — Equilibrium Propagation
- Summary: A biologically-motivated learning rule connecting energy-based models and gradient-based learning at equilibria.
- Why relevant: HRM references biologically plausible learning and local credit assignment; this work offers theoretical context.

8) Palm et al. (2017) — Recurrent Relational Networks
- Summary: RRN applies iterative message passing for reasoning on structured inputs (graphs).
- Why relevant: HRM aims to perform iterative algorithmic-style computation; RRNs are an example of iterative relational reasoning.

9) Deeper/Scaling papers (Bai 2019, Wang et al. 2024 DeepNet)
- Summary: Works that analyze depth, implicit models, and large-depth scaling tradeoffs.
- Why relevant: HRM claims effective increased computational depth while retaining training stability; these works provide the theoretical and empirical backdrop.

10) Shen et al. (2024) — Latent-space reasoning
- Summary: Training LLMs to reason in continuous latent space rather than via token-level CoT.
- Why relevant: HRM implements latent reasoning with hierarchical modules; see Shen et al. for complementary approaches.

Next steps / how I built these artifacts
- I extracted the full reference list from the HRM arXiv HTML and saved it to `CITED_REFERENCES.txt` in the repo.
- I added a starter `references.bib` with the HRM BibTeX and several canonical entries (you can expand this as needed).
- I wrote this short `REFERENCE_SUMMARY.md` to highlight the most directly relevant prior work and why they matter.

If you'd like, I can:
- Expand `references.bib` to include BibTeX entries for all 100+ cited works (I can generate automated entries where possible).
- Create a CSV/TSV of the references with fields: authors | year | title | venue | URL.
- Open a PR with these changes or push them to a branch and create a GitHub issue with reading priorities.
