<div align="center">

# Horizon-Free Learning Rate Schedules

[← Back to Awesome Optimizers List](../README.md)

</div>

An annotated reading list for training when the final token or step budget is not known in advance. A **horizon-independent training trajectory** does not use the final step $T$ to set its learning rate or updates. An **anytime readout** can also be evaluated at a chosen stop without running a separate cooldown. WSD and WSqD have an extendable main trajectory but use a terminal branch; online weight averaging can produce an evaluation checkpoint directly. Neither property guarantees that a single configuration matches the best schedule tuned for each horizon.

## Contents

- [Anytime readouts without a terminal cooldown](#anytime-readouts-without-a-terminal-cooldown)
- [Extendable schedules with a terminal branch](#extendable-schedules-with-a-terminal-branch)
- [MuonH scaling ladders and extendable hero runs](#muonh-scaling-ladders-and-extendable-hero-runs)
- [Schedule-Free optimizers](#schedule-free-optimizers)
- [Theory and cooldown analysis](#theory-and-cooldown-analysis)

Dates identify the first arXiv versions. Papers already in the optimizer catalog are cross-listed by topic and do not count as additional optimizer entries.

## Anytime readouts without a terminal cooldown

| Date | Paper | Method and evidence |
| :---: | :--- | :--- |
| 2026-02-03 | [Anytime Pretraining: Horizon-Free Learning-Rate Schedules with Weight Averaging](https://arxiv.org/abs/2602.03702) | Uses a constant or shifted inverse-square-root learning rate with online weight averaging whose window grows with elapsed training. Evaluation uses the average directly, without cooling down. The paper analyzes overparameterized linear regression and compares a shared trajectory with separately tuned cosine runs on 150M and 300M language models. |
| 2025-07-23 | [WSM: Decay-Free Learning Rate Schedule via Checkpoint Merging for LLM Pre-training](https://arxiv.org/abs/2507.17634) | Trains a warmup and constant-rate trajectory, then merges saved checkpoints instead of running an annealing branch. The paper derives a connection between decay shapes and merge weights under simplifying assumptions; that is not exact equivalence of nonlinear training trajectories. Merge-window length matters in the reported experiments. |

Earlier inverse-square-root recipes include the [original Transformer, §5.3](https://arxiv.org/html/1706.03762v7#S5.SS3), which uses linear warmup, and [T5, §3.1.2](https://arxiv.org/html/1910.10683#S3.SS1.SSS2), which uses an initial plateau. Neither needs a total step count to compute the learning rate; these recipes do not by themselves establish the anytime performance of a shared trajectory against per-horizon tuned baselines.

## Extendable schedules with a terminal branch

| Date | Paper | What can be reused |
| :---: | :--- | :--- |
| 2026-07-12 | [WSqD: A Horizon-Free Learning Rate Schedule for Large Model Training](https://arxiv.org/abs/2607.10959) | Replaces the WSD plateau with a shifted inverse-square-root base, $c_0 / \sqrt{t+T_0}$. The base and its amplitude can be reused across horizons, but the reported linear cooldown starts at a fraction of the selected endpoint. The $O(T^{-1/2})$ last-iterate result is for stochastic convex mirror descent; the language-model experiments use AdamW. |
| 2025-03-04 | [Beyond Cosine Decay: On the effectiveness of Infinite Learning Rate Schedule for Continual Pre-training](https://arxiv.org/abs/2503.02844) | Warms up once and decays to a nonzero plateau. A separate terminal annealing branch produces deployment weights, while future training can resume from the pre-annealing checkpoint. Vision and language experiments study this procedure under distribution shift and compare old-domain retention with new-domain adaptation. |
| 2024-08-26 | [A Practitioner's Guide to Continual Multimodal Pretraining](https://arxiv.org/abs/2408.14471) | Compares cosine with a reciprocal-square-root base and a separate linear cooldown on a stream of multimodal updates. Also studies meta-schedules that adjust LR across tasks; the individual task cooldowns use known task endpoints. This is evidence for continual adaptation, not MuonH pretraining. |
| 2024-08-23 | [Power Scheduler: A Batch Size and Token Number Agnostic Learning Rate Scheduler](https://arxiv.org/abs/2408.13359) | Fits a power law using WSD peak-rate sweeps, then sets the base rate from tokens already consumed and the current batch size. The base does not need the final token budget, but the full warmup–power–decay recipe still adds a terminal decay. The scaling coefficients are empirical. |
| 2024-05-28 | [Scaling Laws and Compute-Optimal Training Beyond Fixed Training Durations](https://arxiv.org/abs/2405.18392) | Reuses one constant-rate training trajectory and launches cooldowns retrospectively from checkpoints. Studies linear and $1-\sqrt{\cdot}$ cooldowns and also compares weight averaging. The square-root expression here is a **cooldown shape**, not WSqD's inverse-square-root **base**. |
| 2024-04-09 | [MiniCPM: Unveiling the Potential of Small Language Models with Scalable Training Strategies](https://arxiv.org/abs/2404.06395) | Introduces Warmup–Stable–Decay in the MiniCPM training and scaling recipe. The stable phase can continue before a stop is selected; a final decay is a separate phase. Reusing the stable trajectory does not imply that one peak learning rate is optimal at every budget. |
| 2024-03-13 | [Simple and Scalable Strategies to Continually Pre-train Large Language Models](https://arxiv.org/abs/2403.08763) | In addition to rewarming, redecaying, and replay under distribution shift, [§7 of v4](https://arxiv.org/html/2403.08763v4#S7) studies infinite cosine and inverse-square-root variants. These maintain a nonzero training plateau and can branch for terminal annealing. The two protocols answer different checkpoint and data-shift questions. |
| 2021-06-08 | [Scaling Vision Transformers](https://arxiv.org/abs/2106.04560) | [§3.5](https://arxiv.org/html/2106.04560v1#S3.SS5) compares constant and reciprocal-square-root main trajectories followed by linear cooldowns at several checkpoints. It is an empirical vision precedent for the schedule structure, distinct from the later WSqD language-model experiments and convex analysis. |

## MuonH scaling ladders and extendable hero runs

An open-ended schedule lets one model reuse its training prefix across token budgets. A width or depth ladder still trains each model separately; the transfer question is whether its learning-rate choices stay competitive at larger scales and longer budgets.

| Date | Paper | What it establishes |
| :---: | :--- | :--- |
| 2026-08-27 | [Puro-2B: Poor Lab's Qwen2-1.5B Trained on RTX 5090 within $5090 (v2)](https://arxiv.org/abs/2608.27370v2) | [§3.3.2](https://arxiv.org/html/2608.27370v2#S3.SS3.SSS2) and Appendix C report a MuonH production run: 438.84B tokens with warmup and a shifted inverse-square-root schedule with a nonzero floor, followed by a 959.99B-token continuation with linear decay and a continuous LR at the transition. The separate 0.17B–1.7B width ladder in Appendix D uses fixed-horizon linear decay with 1% warmup, so it does not validate transfer of the production schedule. |
| 2026-07-24 | [Hyperball May Not Be a Free Lunch](https://arxiv.org/abs/2607.22444) | In Figure 4, faster LR decay can improve early MuonH validation loss while hurting later performance. This motivates retaining a longer-budget check before promoting a short-run winner; the tested curves are not horizon-free schedules. |
| 2026-03-30 | [Rethinking Language Model Scaling under Transferable Hypersphere Optimization (HyperP)](https://arxiv.org/abs/2603.28743) | Studies LR transfer across width, depth, and data budgets for hypersphere-constrained Muon. The fit in [§3.4](https://arxiv.org/html/2603.28743v2#S3.SS4), $\eta^\star\propto T^{-0.32}$, describes optimal peak rates across separate runs with different total token budgets, not the decay of LR within one run. |
| 2025-03-17 | [A Multi-Power Law for Loss Curve Prediction Across Learning Rate Schedules](https://arxiv.org/abs/2503.12811) | Fits a few training curves to predict losses under untested schedule shapes and horizons. [Puro-2B Appendix F.2](https://arxiv.org/html/2608.27370v2#A6.SS2) fits two WSD cooldown fractions to screen intermediate fractions at a fixed MuonH budget. This can reduce the search grid, but does not establish ladder-to-hero transfer. |

For a shared-prefix experiment, use the WSD and WSqD baselines in [Extendable schedules](#extendable-schedules-with-a-terminal-branch). Compare cooldown branches at equal total token budgets and keep the pre-cooldown checkpoint for later extension. Treat the smallest-rung result as a screen and verify the ranking at a longer budget.

**Engineering reference.** The [Marin 535B-A23B hero-run tracker](https://github.com/marin-community/marin/issues/8435) describes a ladder costing about 1% of planned hero compute. The original 18T-token run uses fixed-horizon linear decay, so it is a reference for ladder design and monitoring rather than validation of a horizon-free schedule.

## Schedule-Free optimizers

These methods change the optimizer's iterate or gradient-evaluation rule; they are not drop-in learning-rate schedulers. Evaluation generally uses an averaged iterate rather than the fast update state.

| Date | Paper | Method and evidence |
| :---: | :--- | :--- |
| 2026-05-21 | [Anytime Training with Schedule-Free Spectral Optimization](https://arxiv.org/abs/2605.23061) | SF-NorMuon combines spectral updates with Schedule-Free iterate averaging and applies weight decay to the fast iterate. It is competitive with tuned AdamW in the reported 125M and 772M language-model experiments, but remains behind the tested horizon-aware cosine NorMuon baseline. |
| 2026-05-21 | [AMUSE: Anytime Muon with Stable Gradient Evaluation](https://arxiv.org/abs/2605.22432) | Uses Muon-style spectral directions with time-dependent interpolation between fast and averaged weights for gradient evaluation. The interpolation and constant-rate phase do not depend on the final step. The paper tests 124M language-model pretraining; warmup and the base rate remain choices. |
| 2026-05-18 | [ScheduleFree+: Scaling Learning-Rate-Free & Schedule-Free Learning to Large Language Models](https://arxiv.org/abs/2605.19095) | Combines a Polyak-style adaptive step, Schedule-Free averaging, and AdamC-style decay. It removes the need for a fixed peak learning rate in the adaptive version, not the need for all hyperparameters. The optional momentum annealing has its own configured length. |
| 2025-11-11 | [Taking the Road Less Scheduled with Adaptive Polyak Steps](https://arxiv.org/abs/2511.07767) | Derives adaptive stochastic Polyak steps for Schedule-Free updates. An oracle version needs per-sample values at a solution; a safeguarded version substitutes a lower bound and guards the denominator. The step rule does not take $T$, but the quality of the lower bound affects the guarantee. |
| 2025-07-14 | [Through the River: Understanding the Benefit of Schedule-Free Methods for Language Model Training](https://arxiv.org/abs/2507.09846) | Studies why constant-rate SF-AdamW can match decayed or averaged AdamW in language-model pretraining. Its refined variant changes the coupling of the iterates and improves momentum robustness and large-batch results in the tested settings; it changes the optimizer, not just the LR curve. |
| 2024-05-24 | [The Road Less Scheduled](https://arxiv.org/abs/2405.15682) | Introduces Schedule-Free learning through a fast sequence, an averaged sequence, and interpolation for gradient evaluation. A stopping step is not an input to the averaging rule. Removing horizon-dependent decay does not remove the need to choose a step size or forbid warmup. |

## Theory and cooldown analysis

| Date | Paper | What the result establishes |
| :---: | :--- | :--- |
| 2026-10-24 | [The Cost of an Unknown Horizon for the Last Iterate of Clipped SGD under Heavy-Tailed Noise](https://arxiv.org/abs/2610.33381) | Gives a time-uniform clipping and step-size rule for smooth convex stochastic optimization with a bounded central moment. It separates the rate for a current-iterate readout without a known horizon from the rate with a known horizon; averaging recovers the latter up to logarithmic factors under the stated conditions. |
| 2026-07-14 | [Same Loss, Same Noise, Opposite Schedules: Noise Structure and Optimizer Normalization Jointly Determine Whether Learning-Rate Cooldown Helps](https://arxiv.org/abs/2607.12360) | Under multiplicative noise in the studied strongly convex setting, constant-step SGD can contract to the optimum while normalized methods retain an error floor. Adding noise that does not vanish with the gradient changes the comparison. This is a mechanism study, not a rule for selecting a large-model cooldown length. |
| 2026-04-15 | [Gradient Descent's Last Iterate is Often (slightly) Suboptimal](https://arxiv.org/abs/2604.13870) | Characterizes the worst-case last-iterate cost of using one fixed horizon-independent step-size schedule in nonsmooth convex optimization. Its logarithmic gap does not contradict the WSqD bound, which allows a horizon-dependent cooldown, or results based on evaluating averaged weights. |
| 2026-02-06 | [Optimal Learning-Rate Schedules under Functional Scaling Laws: Power Decay and Warmup-Stable-Decay](https://arxiv.org/abs/2602.06797) | Under a power-law kernel-regression model, derives power-decay and WSD-like optima in different task regimes. The optimization problem specifies the endpoint. It explains why these shapes can emerge without establishing that the derived schedule is an anytime neural training rule. |
| 2025-01-31 | [The Surprising Agreement Between Convex Optimization Theory and Learning-Rate Scheduling for Large Model Training](https://arxiv.org/abs/2501.18965) | Compares convex last-iterate bounds with neural training curves. [§5.1 of v2](https://arxiv.org/html/2501.18965v2#S5.SS1) reuses a constant WSD prefix and adjusts the continuation rate for a chosen longer horizon and cooldown. Its multipliers are specific to that construction, not generic peak-LR ratios for CPT. |
| 2024-10-07 | [Understanding Warmup-Stable-Decay Learning Rates: A River Valley Loss Landscape Perspective](https://arxiv.org/abs/2410.05192) | Explains the distinction between a stable training trajectory and the loss reduction from terminal annealing. The WSD-S variant also studies how to continue from previously annealed checkpoints; that is different from resuming the unchanged pre-cooldown trajectory. |

**Checkpoint choice.** To extend the same WSD or WSqD run without replaying cooldown, retain the pre-cooldown training checkpoint and optimizer state. To start a new CPT phase from a fully decayed checkpoint, treat learning-rate reset or rewarming as a separate decision; [Reuse, Don't Retrain](https://arxiv.org/abs/2407.07263) is a comparison for that setting, not a horizon-free schedule.
