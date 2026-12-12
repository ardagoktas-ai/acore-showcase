# Acore: technical report

> **Current direction (2026-12-12).** This page documents the grid-world phase of Acore (a rule-discovery core and a neural predictor for grid worlds) and my language-grammar results. Their numbers describe grid worlds and grammar benchmarks only; they are not evidence about the accuracy or the cost of a general AI. My direction now is to train my own general-purpose model weights from random initialisation, with no fine-tuning of anyone else's model, on existing architectures: a 3:1 hybrid (three linear/state layers, then one grouped-query attention layer) with sparse mixture-of-experts feed-forward layers, RMSNorm and SwiGLU. No such model has been trained yet, and no accuracy, speed or cost result exists for it. Links that exist today: [results](https://github.com/ardagoktas-ai/acore-showcase), [all numbers](https://github.com/ardagoktas-ai/acore-showcase/blob/main/RESULTS.md), [technical report](https://github.com/ardagoktas-ai/acore-showcase/blob/main/TECHNICAL_REPORT.md), [neural predictor weights](https://huggingface.co/ardagoktas-ai/acore-predictor), [language demo](https://huggingface.co/spaces/ardagoktas-ai/acore-language), [unseen-worlds demo](https://huggingface.co/spaces/ardagoktas-ai/acore-worlds).

**Arda Göktaş** · December 2026 · results only; code and method are private

## Abstract

Acore is a general AI that I am building on my own. My goal is general intelligence; this report covers what Acore can be measured on today, under which conditions, and where it fails.

I measure two families of tasks. In **language**, Acore is given no grammar and learns, only from examples, how sentences map to their meaning. It scores 100% on SCAN with 10 training examples, 100% on the COGS generalization set, and on SLOG 69.1% in my best blind run and 94.7% in my final run, which is not blind. In **unseen grid worlds**, Acore starts without knowing its own body, its actions or any object, discovers hidden and delayed rules, and carries them into worlds it has never seen; on a frozen benchmark of 21 tasks × 30 seeds it solves most worlds in its first episode, where a meta-RL agent trained for 56 million steps rarely solves them at all. Next to the core I trained a 27.6M-parameter neural predictor for these worlds.

Every result is labelled blind or not blind, every comparison names its source, and the failure cases are kept.


## 1. What "blind" means in this report

A result is **blind** when development used only training and validation data, the code was frozen and its SHA-256 hash recorded before the test, and the test set was run once. Every other result is labelled **not blind**, with the reason.

## 2. Language: learning grammar from examples

In every language benchmark Acore receives training pairs (sentence → meaning) and nothing else: no grammar, no word classes, no pretrained model. Scoring is exact match of the whole output. Full tables: [RESULTS.md](RESULTS.md), part 1.

### 2.1 SCAN (Lake & Baroni 2018)

Commands such as `jump twice after walk left` → action sequences. Acore reaches 100% on 2,000 held-out commands with 10 training examples (mean of 10 seeds). A standard Transformer (1.4M parameters) that I trained on the same CPU needs 1,600 examples to reach 96.5%. On the "add jump" split, where "jump" is seen only on its own, Acore scores 100% with 25 examples; the Transformer scores 0% with 14,670.

Conditions: not blind (not run as a frozen, single-shot test). The Transformer was run with one seed per size.

### 2.2 COGS (Kim & Linzen 2020)

English sentences → logical forms; the generalization set has 21,000 sentences in 21 structures unseen in training. With the full training data (24,155 sentences) Acore scores 100% on the test set and 100% on the generalization set. The published Transformer scores 35% and the LSTM 16% on generalization. With only 100 training sentences Acore already scores 50.7%.

Conditions: **not blind.** I looked at generalization errors while building Acore. Every fix is a general rule that names no category and no word.

### 2.3 SLOG (Li et al., EMNLP 2023)

SLOG extends COGS with 17 structure types never seen in training: deeper recursion, prepositional phrases in new positions, wh-questions, relative clauses and center embedding (17,000 sentences).

| Run | Blind? | Generalization |
|---|---|---|
| 1. Acore as frozen after COGS | **blind** | 44.4% |
| 2. Developed on SLOG training and validation data only, then frozen | **blind** | 69.1% |
| 3. Intermediate | not blind | 92.5% |
| 4. Final | not blind | **94.7%** |

Runs 3 and 4 are not blind because run 2 showed me which structure types were weak (per-category scores only; I never opened a generalization sentence or an error). The final version scores 100% on SLOG's validation and in-distribution test sets and keeps 100% / 100% on COGS.

Published comparisons: AM-Parser 70.8% ± 4.3 and the best Transformer including pretrained models 40.6% ± 1.0 (Li et al. 2023, Table 5). A 2026 preprint (arXiv 2607.02307) reported 75.9% ± 6.4 for CCG + BERT-base and 90.7% ± 4.9 for CCG + DeBERTa-v3-large; its author withdrew it on 16 August 2026 because of an evaluation-metric mismatch, so I do not compare against those numbers.

My metric is plain exact match of the logical form, which is at least as strict as the reformatted exact match of the SLOG paper (sorted conjuncts, renamed variables).

Between the runs, Acore learned to handle a word that plays two roles at once, question words that stand for a missing role, and clauses nested inside clauses, all from the training data. One small rule about English question word order is set by hand.

Training takes about 38 seconds on one CPU core, with no GPU and no pretrained model.

### 2.4 CFQ (Keysers et al. 2020)

Task: English questions about films and people → SPARQL queries for a knowledge base. The MCD splits are built so that test questions combine known words and structures in ways the training set never shows.

Blind test, exact match, each split run once on frozen code: MCD1 94.8%, MCD2 93.8%, MCD3 93.1%, mean **93.9%** (official dev: 94.4%, not blind). For comparison, the strongest published systems I found reach 95.0% with LLM prompting and 90.9% (LeAR); a fine-tuned T5-11B reaches 40.9%. Acore was given no grammar of English and no CFQ-specific rules; it learned from CFQ's training pairs alone, on one CPU core, without a pre-trained model.

The CFQ comparison with LLM prompting (95.0%) is not an equal-footing architecture comparison: it is a prompting method with a large pre-trained model, about 1% of the training data, preprocessed inputs and normalised outputs. Grounded Graph Decoding, tuned on the dev set (Gai et al. 2021, arXiv 2111.03642, Table 2), reaches 98.6% on MCD1, above my 94.8%, but 67.9% on MCD2 and 77.4% on MCD3.

**Speed and robustness (dev set, not blind).** On the official CFQ dev set (MCD1 model, one Python process, one CPU core; the dev set is not blind) the parser answered 100 of 100 sampled sentences exactly, with a median of 7.0 ms, p90 59.7 ms and maximum 105.0 ms per sentence; loading the saved model took 0.03 s and the saved table is 5.37 MB. Process memory was 261.0 MB after loading and 340.8 MB after the 100 sentences; about 222 MB of that was already in the process before the engine was loaded, so these figures are not the model's own size. FLOP was not measured. On 30 noisy sentences outside the CFQ style (typos, extra words, other question types), 26 gave no output; the table did not grow (0.0 MB). These are single-core CPU timings from one run, not an equal-accuracy comparison with any other system, and not evidence about the cost of a general AI.

## 3. Unseen grid worlds

### 3.1 Setting and stated assumptions

Every world emits only an integer grid. The mapping from symbols to integers and from actions to directions is shuffled per seed, so nothing can be read from the numbers themselves. Rewards and episode ends are observed; rules are never given.

The claims in this section hold under these assumptions, which are built into Acore:

- observations are 2-D integer grids and exactly one cell is its body;
- there are 4 discrete actions, each a fixed move in some direction;
- objects are cell values, and an interaction is bumping into the cell ahead;
- hidden state depends only on earlier events in the same episode;
- delayed effects are handled up to 5 steps;
- rewards and episode ends are observed, never given as rules.

### 3.2 What Acore does

- It finds which cell is its body and what each of its actions does.
- It learns the local rules of a world from its own experience.
- It explains hidden causes (a door that opens only if one button was pressed and another was not) and delayed causes (a timer that opens a gate 3 steps later).
- It tests rival explanations on purpose, for example by pressing one button alone, and sometimes spends an episode on such a test after a success.
- It plans with what it has learned.
- In a new world with new integers it recognises which new objects play the roles of known ones, and it can combine rules learned in two different worlds into one.

The engine's 25-test suite passes 25/25; one run on 2026-12-12 took 594.7 ms. An earlier figure of 564 ms (768 ms before a round of speed work) is not backed by a saved result file, so I do not rely on it.

### 3.3 Feedback from external testers and what changed

I shared the live demo in developer communities and received detailed feedback from five people. Each point became a change that is visible in the numbers:

| Feedback | Change | Effect |
|---|---|---|
| Transfer sometimes makes things worse than starting fresh | Four fixes to how Acore carries knowledge into a new world | Cases where experience hurt in the demo's transfer matrix: 45 → 29 of 256 |
| The engine is slower than it needs to be | Speed work with identical decisions | Faster test suite (the earlier 768 → 564 ms figures are not backed by a saved result file) |
| The neural predictor does not separate lava from the exit; only ~23% of changed cells are right | Retrained with emphasis on rare events; new metrics (section 4) | Changed cells 34.9% → 95.5%, exit 0% → 76.8%, episode end 0% → 78.8% |
| Compare against classical RL | Tabular Q-learning baselines on the same worlds and seeds | Section 3.5 |
| Use a real methodology: meta-RL as the main rival, oracle and random bounds, many seeds, wrong-rule transfer, id shuffling, belief probes, ablations, frozen worlds, and worlds built to break it | Frozen evaluation suite, RL² baseline, stress worlds, a belief probe and `broken_worlds.json` | Sections 3.4 to 3.6 |

### 3.4 The benchmark

21 frozen tasks × 30 seeds (worlds fingerprint `70829b795e87c2d4`, fixed before results were seen; Acore was not tuned on them). Some of these worlds were also used while I built Acore, so I label the benchmark **not blind**.

- **Inside one world:** key, chest, switch, timer, a full world with lava, noise and a delayed timer, and a lever/alarm world whose door opens if and only if P was pressed and Q was not.
- **Transfer to an unseen world** (disjoint integers): the same rule in a new layout, the opposite rule, an alien rule, an unrelated source world, an id shuffle only, and a world whose lava-looking tiles are actually safe.
- **Rule synthesis:** world A teaches "door iff lever", world B "door iff no alarm" (the alarm is a +5 lure); world C needs both together and was never seen.
- **Stress:** 5- and 10-step delays, a door that works 80% of the time, a switch that closes instead of opening, tiles that are lava only while a button is held, a rule that changes between episodes, a lure that locks the door, and useless but tempting decoys.

**Agents.**
- Acore (10 episodes per world, no pretraining).
- A fresh Acore and an Acore that knows only its own body, to separate rule transfer from body knowledge.
- Ablations that switch off one capability at a time.
- Tabular Q-learning, 400 episodes: once on raw observations, and once privileged, given the true hidden state that Acore must infer.
- A random agent.
- An oracle (the optimal step count).
- **RL²**: a GRU policy (927k parameters) meta-trained with PPO for 56.3 million steps on randomly generated worlds, keeping its memory across episodes and worlds, with no gradient steps at test time. My first RL² run collapsed (its policy entropy fell to 0.04 and it stopped exploring); I restarted it with a higher entropy bonus (0.05), and every number here comes from the healthy run.

### 3.5 Results

Share of 30 seeds solved in the **first** episode in the world, and the number of episodes until the first success:

| Task | Acore | RL² (56M steps) | Q-learning, true state (first 10 ep) | Random |
|---|---|---|---|---|
| Full world (lava, noise, delayed timer) | **100%** | 3% | 0% (first success ep 7.0) | 0% |
| Lever and alarm (P and not Q) | 20%, solved by ep 3.2, 100% of seeds | 0% (3% ever) | 7%, ep 4.7, 71.6 lava hits | 17% |
| Decoys | **100%** | 7% | 37% | 10% |
| Door works 80% of the time | **97%** | 37% | 50% | 50% |
| Rule changes after episode 5 (first episode under the new rule) | **97%** | 60% | 44% of its first 5 episodes after the change | - |

Transfer (first episode in the unseen world):

| Task | Experienced Acore | Transfer off | Body only | Fresh Acore | RL² |
|---|---|---|---|---|---|
| Same rule, new layout | **100%** | 0% | 0% | 0% | 0% |
| Only the integers change | **100%** | 100% | 60% | 50% | 40% |
| Opposite rule | 0%, then near-optimal in 93% of seeds | 0% | 0% | 0% | 23% |
| Unrelated source (timer) | 50% | 0% | 0% | 0% | 0% |
| A + B → C (rule synthesis) | **100%** | 0% (combining off) | 0% | 0% | 0% |

Q-learning given the true state needs 226.5 episodes on average to first solve world C.

**Does Acore use the rule it states?** A belief probe asks Acore, for every combination of buttons, whether the door will open, and scores the answers against the true rule. Acore is right on:
- **100%** of combinations for the decoys and for the combined rule;
- **98.3%** after correct, inverted and id-shuffled transfer;
- **95%** in the lever/alarm world.

The delayed-cause belief (cause and lag both right) is correct in 100% of seeds at 3- and 5-step delays.

**Ablations.**
- Switching transfer off removes first-episode transfer entirely (100% → 0% on the same rule in a new layout).
- In the lever/alarm world, switching off parts of Acore's exploration makes no measurable difference.
- Limiting memory to one event drops near-optimal behaviour from 100% to 60% of seeds.

### 3.6 Where Acore breaks

82 (task, seed) pairs end their last episode unsolved. All of them are kept, with world definitions, in `broken_worlds.json`.

- **A lure that locks the door** (23 of 30 seeds unsolved). Acore eats the +5 lure in 7.9 of 10 episodes. Locally it is a reward; that it locks the door is a hidden effect Acore rarely isolates. RL² and Q-learning eventually solve this world in 80% of seeds. This is the clearest case where reward-driven baselines beat Acore.
- **Lava-looking tiles that are safe** (30 of 30 unsolved after transfer). Acore carries the meaning "lava" over to the new tiles and never steps on one, so the wrong belief is never refuted. A fresh Acore solves it. Negative transfer through an untested belief is the failure mode to fix next.
- **An alien rule** (P and R both needed; 21 of 30 unsolved at the end). Acore solves it in the first episode, then loses it: the belief probe is only 60% right.
- **A 10-step delay.** Acore still solves the world (the gate opens on its own), but its causal belief is wrong in every seed, because it handles delays only up to 5 steps.
- **A door that works 80% of the time.** Acore solves it, but its stated rule is confused (belief probe 62.5%): Acore assumes that rules are deterministic.
- **Lava only while a button is held.** Acore solves every first episode but hits the conditional lava 24 times over 10 episodes, against 7.8 for Q-learning given the true state.

## 4. The neural predictor

Next to the core, I trained a neural predictor with 27,581,846 parameters. From a trajectory of grid observations and actions it predicts the next frame, the reward class (−1, −30, +100, +5) and whether the episode ends. It was trained on millions of randomly generated worlds with shuffled palettes and action meanings, with keys, chests, switches, timers, lever and alarm rules, lures, lava and noisy cells.

The **first model** was trained from scratch on one H100 for 57,668 steps. External testers found that it predicted frames well on average but missed exactly the rare events that matter (only 2.0% of cells change between frames; exits and episode ends are each 0.8% of steps). The **current model** continues from the first one for 190,000 steps (2.48 h on one H100, $11.50), with training that puts emphasis on these rare events.

The unweighted evaluation loss is measured on the same 32 held-out worlds for both models, so they are directly comparable. All other numbers come from 256 held-out trajectories (11,903 steps).

| Held-out metric | First model | Current model |
|---|---|---|
| Unweighted eval loss (lower is better) | 0.472 | **0.371** |
| Cell accuracy, all cells | 98.0% | **99.1%** |
| Cell accuracy, cells that change | 34.9% | **95.5%** |
| Next frame exactly right | 31.2% | **70.0%** |
| Reward recall: ordinary step (−1) | **99.1%** | 89.4% |
| Reward recall: lava (−30) | 9.5% | **55.3%** |
| Reward recall: exit (+100) | 0.0% | **76.8%** |
| Reward recall: lure (+5, 9 cases) | 0.0% | **33.3%** |
| Episode end recall | 0.0% | **78.8%** |
| Episode end F1 | 0.00 | **0.34** |

The price is visible in two places: ordinary steps are recognised less often (99.1% → 89.4%), and episode-end precision is low (F1 0.34 at 78.8% recall), because the current model raises alarms that the first model never raised.

**Imagination test.** From step 8 of a held-out trajectory, the predictor imagines the future from its own predictions (with the true actions), compared against a baseline that copies the last frame:

| Horizon | Changed cells right (first → current) | Exact frame (first → current) | Copy baseline, exact frame |
|---|---|---|---|
| 1 step | 34.8% → **97.1%** | 33.9% → **71.1%** | 43.6% |
| 5 steps | 27.8% → **75.5%** | 23.3% → **42.4%** | 28.6% |
| 10 steps | 25.1% → **53.3%** | 16.6% → **26.6%** | 24.6% |

The current model beats copying at every horizon on changed cells and exact frames. At 10 steps its accuracy on all cells (96.0%) falls below copying (97.0%): imagined errors accumulate, so long rollouts are not yet reliable.

**Hidden-rule probe.** In the frozen benchmark worlds, a press sequence is scripted, the agent walks to the door, and the predictor is asked whether the next bump opens it. It sees only this one episode. The current model scores 25–65% (the first model scores 50–75% only because it always answers "closed"). Inferring a hidden rule from a single trajectory is beyond this predictor, while Acore, after 10 episodes, answers 95% (lever and alarm), 100% (decoys) and 100% (combined rule) of the same questions correctly.

## 5. Acore with the neural predictor as an advisor

Acore can consult an advisor for actions whose outcome it cannot yet predict itself. It checks the advice against what it then experiences and relies on an advisor only as far as the advisor proves right. With no advisor attached, every decision is identical to Acore alone.

I checked this with two synthetic advisors that read the true rules of the world (10 seeds):
- **Oracle:** lava hits in the first episode of the full world fall from 1.0 to 0.1, and first-episode success in the lever/alarm world doubles (20% → 40%).
- **Liar:** first-episode success drops, but Acore stops trusting the liar and is back to full success within one or two episodes (for example key and door: 0, 0, 1, 1, 1). Before the safeguards, a liar locked Acore out of the goal permanently.

With the current neural predictor as the advisor, the benchmark shows **no measurable gain**. Trust settles at 0.2–0.5, and in one task first-episode success drops (50% → 17% after an unrelated source world). The reason is the same as in section 4: the cases where Acore lacks knowledge are new objects in new worlds, and the predictor cannot infer their meaning from one episode either. The integration and its safety are in place; the predictor's rule inference is what must improve before it helps.

## 6. Limitations and next steps

- Language: my best SLOG result is not blind; my best blind SLOG result (69.1%) is below AM-Parser (70.8%). COGS and SCAN are not blind. SCAN, COGS and SLOG are synthetic English with small vocabularies; they test structural generalization, not general language ability. One rule about English question word order is set by hand.
- Grid worlds: the worlds are small and the assumptions in section 3.1 are strong; nothing here is claimed beyond them. The next engine work follows from section 3.6: test beliefs that predict danger instead of avoiding them forever, handle stochastic rules, handle longer delays, and isolate hidden effects of rewarding objects.
- Neural predictor: it needs to infer rules from context (longer contexts, training across episodes) before it can help Acore in new worlds; long rollouts drift after about 10 steps.

## 7. Reproducibility and access

The code is private. For every blind result, the code was frozen and its SHA-256 hash recorded before the test; the hashes, the frozen code and the full result files are available for due diligence on request. Results for other models are taken from their papers, except the SCAN Transformer and the RL² and Q-learning baselines, which I ran myself. GPU work for the grid-world part of this report: one rented H100 for about 3.4 hours (about $16), with the current neural predictor and RL² trained at the same time. These costs belong to the grid-world experiments only and say nothing about the cost of training a general language model.

## References

- Lake, B. & Baroni, M. (2018). Generalization without systematicity (SCAN). ICML.
- Kim, N. & Linzen, T. (2020). COGS: A compositional generalization challenge based on semantic interpretation. EMNLP.
- Li, B., Donatelli, L., Koller, A., Linzen, T., Yao, Y. & Kim, N. (2023). SLOG: A structural generalization benchmark for semantic parsing. EMNLP. arXiv 2310.15040.
- Wei, Z. (2026). On the role of directionality in structural generalization. arXiv 2607.02307 (v1, 2 July 2026; withdrawn by the author, v2, 16 August 2026).
- Keysers, D. et al. (2020). Measuring compositional generalization: a comprehensive method on realistic data (CFQ). ICLR. arXiv 1912.09713.

Copyright © 2026 Arda Göktaş. All rights reserved.

- Boru hatti ve butce durumu: belge bazli kopya eleyen veri hazirlama (prep_corpus.py) ve varsayim tabanli GPU butce tablosu (gpu_budget.py) eklendi. CPU deneyleri tamamlandi; genel sohbet kalitesi ve GPU token maliyeti henuz olculmedi.


- Temizlenmis CPU iskelet kosusu (retrain_clean.py, 3:1 hibrit + seyrek MoE, rastgele agirlik, fine-tuning yok): 7026304 param, 1200 adim (464.4 sn, CPU), 1137392 karakter (5589 eski satir atildi), 24576 deterministik val token, val_loss=4.4845 (val_ppl=88.64). Sinir: repo ici metin, CPU iskeleti; genel sohbet veya GPU maliyet kaniti degildir.

