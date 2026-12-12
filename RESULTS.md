# Acore: all results

This file lists every result I publish, with its test conditions. Charts and raw numbers are in [`results/`](results/).

**Blind** means: development used only training and validation data, the code was frozen and its SHA-256 hash recorded, and the test set was run once. Every result that does not meet this is labelled **not blind**.

Contents
- Part 1. Language: SCAN, COGS, SLOG, CFQ
- Part 2. Unseen grid worlds (frozen benchmark, 21 tasks × 30 seeds)

---

# Part 1. Language: learning grammar from examples

In all four benchmarks Acore is given no grammar. From training pairs (sentence → meaning) it learns which words carry meaning, how they combine, and what role each one plays. Scoring is exact match of the whole output.

## 1.1 SCAN (Lake & Baroni 2018): commands → actions

SCAN turns commands such as `jump twice after walk left` into action sequences. 20,910 commands; test on 2,000 held-out commands. The baseline is a standard encoder-decoder Transformer (1.4M parameters, 4,000 training steps) that I trained on the same CPU.

| Training examples | Acore (mean of 10 seeds) | Transformer (1 seed) |
|---|---|---|
| 6 | 85.2% | - |
| 8 | 96.3% | - |
| 10 | **100%** | - |
| 15 | 100% | - |
| 100 | - | 3.2% |
| 400 | - | 37.7% |
| 1,600 | - | **96.5%** |

New word test ("add jump"): "jump" appears only on its own in training; the test is every longer command that contains it.

| Model | Training examples | Accuracy |
|---|---|---|
| Acore (3 seeds) | 25 | **100%** |
| Transformer (1 seed) | 14,670 | 0% |

Training time: Acore 1-13 seconds; Transformer about 14 minutes on the same CPU.

Conditions: **not blind** (SCAN was not run as a frozen, single-shot test).

Limits: SCAN is a small synthetic language; rule-based learners from the literature also solve it. Acore has a small built-in set of basic output operations; the Transformer has its own built-in architecture. The Transformer was run with one seed per size.

Charts: `results/SCAN_sample_efficiency.png`, `results/SCAN_new_word_test.png`. Data: `results/SCAN_data.csv`.

## 1.2 COGS (Kim & Linzen 2020): sentences → meaning

COGS maps English sentences to logical forms. The generalization set (21,000 sentences, 21 types) uses words and structures in ways never seen in training.

| Training sentences | Acore, test | Acore, generalization |
|---|---|---|
| 100 | 75.2% | 50.7% |
| 500 | 94.4% | 72.9% |
| 1,000 | 98.2% | 85.9% |
| 2,000 | 99.2% | 90.9% |
| 5,000 | 99.9% | 93.6% |
| 24,155 (full) | **100%** | **100%** |

| Model (full training data) | Test | Generalization | Source |
|---|---|---|---|
| Acore | 100% | **100%** | my run |
| Transformer | 96-99% | 35% | Kim & Linzen 2020 |
| LSTM | 96-99% | 16% | Kim & Linzen 2020 |

From the training data alone, Acore found the 12 function words, that "a" and "the" only come before things, that names and nouns play the same roles, word stems with a spelling rule for new forms, and the role of each link (agent, theme, recipient, ...).

Training time on the full data: about 17 seconds on one CPU core.

Conditions: **not blind.** I looked at the generalization errors while building Acore. Every fix is a general rule (none names a category or a word), but this is not a blind test. SLOG (below) is the blind follow-up.

Limits: structured models from the literature also reach near-perfect COGS accuracy; 100% is strong but not unprecedented. COGS is a synthetic subset of English.

Charts: `results/COGS_generalization_vs_data.png`, `results/COGS_full_data.png`. Data: `results/COGS_data.csv`.

## 1.3 SLOG (Li et al., EMNLP 2023): new sentence structures

SLOG extends COGS with 17 structure types that never appear in training: deeper recursion, prepositional phrases in new positions, wh-questions, relative clauses and center embedding. Generalization set: 17,000 sentences. Training set: 32,755 sentences; validation set: 4,046.

### All runs, in order

| Run | Blind? | Generalization | In-distribution test |
|---|---|---|---|
| 1. Acore as frozen after COGS | **blind** | 44.4% | 78.4% |
| 2. Developed on SLOG training and validation data only, then frozen | **blind** | 69.1% | 99.98% |
| 3. Intermediate | not blind | 92.5% | 100% |
| 4. Final | not blind | **94.7%** | 100% |

- Runs 1 and 2 are blind: development used only SLOG's training and validation sets, the code was frozen and hashed before each run, and the generalization set was run once.
- Run 2 showed which structure types were weak (per-category scores only). After that I kept developing on the training and validation sets and on test sentences I wrote myself. I did not open any generalization sentence or any error from it. Runs 3 and 4 are therefore not blind: knowing which categories were weak guided my work.
- The final version scores 100% on SLOG's validation set and on its in-distribution test set, and still 100% / 100% on COGS (test / generalization): no regression.

### Published results on the same generalization set

| Model | Generalization | Source | Status |
|---|---|---|---|
| AM-Parser (structure-aware) | 70.8% ± 4.3 | Li et al. 2023, Table 5 | published |
| Transformer, best including pretrained models | 40.6% ± 1.0 | Li et al. 2023, Table 5 | published |
| CCG + BERT-base | 75.9% ± 6.4 | arXiv 2607.02307 (v1, 2 July 2026) | **withdrawn** by its author on 16 August 2026 |
| CCG + DeBERTa-v3-large | 90.7% ± 4.9 | arXiv 2607.02307 (v1, 2 July 2026) | **withdrawn** by its author on 16 August 2026 |

The withdrawal notice of arXiv 2607.02307 states that its reported exact match was computed against a proxy, not against the predicted logical forms. I list its numbers for reference only and do not compare against them. AM-Parser (70.8%) is the strongest result I found that stands.

Metric: I score plain exact match of the full logical form. The SLOG paper scores exact match after sorting conjuncts and renaming variables. Any output that is correct under my metric is also correct under theirs, so my metric is at least as strict.

### Results by structure type

| Structure type | Run 1 (blind) | Run 2 (blind) | Run 4, final (not blind) |
|---|---|---|---|
| CP_3 | 100% | 100% | 100% |
| CP_5-12 | 100% | 100% | 100% |
| PP_3 | 100% | 100% | 100% |
| PP_5-12 | 100% | 100% | 100% |
| PP_modif_iobj | 100% | 100% | 100% |
| Q_subj_active | 4.0% | 100% | 100% |
| Q_subj_passive | 5.6% | 100% | 100% |
| center_embed_3 | 0% | 100% | 100% |
| center_embed_5-12 | 0% | 100% | 100% |
| Q_iobj_ditransV | 100% | 0% | 100% |
| RC_iobj_extracted | 0% | 0% | 100% |
| PP_modif_subj | 41.4% | 41.4% | 99.7% |
| RC_modif_iobj | 0% | 64.5% | 92.5% |
| RC_modif_subj | 0% | 64.7% | 92.4% |
| Q_long_mv | 100% | 0% | 90.7% |
| Q_modified_NPs | 4.1% | 55.5% | 85.8% |
| Q_dobj_ditransV | 0% | 48.7% | 48.7% |

### What changed between the runs

Between runs 1 and 4, Acore learned to handle a word that plays two roles at once (as in relative clauses), questions whose question word stands for a missing role, and clauses nested inside clauses. All of this is learned from the training data; nothing is written for one sentence type. One small rule about English question word order is set by hand; I state it so that nothing is hidden.

### Cost

Training takes about 38 seconds on one CPU core. There is no GPU and no pretrained model.

### Limits

- My best result (94.7%) is not blind. My best blind result (69.1%) is below AM-Parser's 70.8%.
- Q_dobj_ditransV stays at 48.7%. I do not know the cause, because finding it would mean reading errors from the generalization set, which I chose not to do.
- Results for other models are taken from their papers. I did not re-run them.
- SLOG is a synthetic English benchmark with a small vocabulary. It tests structural generalization, not general language ability.

Charts: `results/SLOG_overall.png`, `results/SLOG_by_type.png`. Data: `results/SLOG_data.csv`.

## 1.4 CFQ (Keysers et al. 2020): questions → database queries

Blind test on the three official maximum-compound-divergence splits: each test set (11,968 questions) was run once on frozen, hashed code; development used only the official training and dev sets. Metric: exact match of the whole SPARQL query, with no normalisation of clause order or variable names.

| Split | Acore, blind test | Acore, official dev set (not blind) |
|---|---|---|
| MCD1 | **94.8%** | 95.2% |
| MCD2 | **93.8%** | 94.0% |
| MCD3 | **93.1%** | 93.9% |
| **Mean** | **93.9%** | 94.4% |

Published results (numbers as printed in the papers):

| Model | MCD1 | MCD2 | MCD3 | Mean | Source |
|---|---|---|---|---|---|
| Transformer | 34.9 | 8.2 | 10.6 | 17.9 | Keysers et al. 2020; per split: Furrer et al. 2020, arXiv 2007.08970 |
| T5-11B (pre-trained) | 61.4 | 30.1 | 31.2 | 40.9 | Furrer et al. 2020, arXiv 2007.08970 |
| HPD | 79.6 | 59.6 | 67.8 | 69.0 | Guo et al. 2020, arXiv 2010.07792 |
| T5-3B + hand-designed intermediate representations | 88.4 | 85.3 | 77.9 | 83.8 | Herzig et al. 2021, arXiv 2104.07478 |
| LeAR | 91.7 | 89.2 | 91.7 | 90.9 | Liu et al. 2021, as cited by Drozdov et al. 2022, arXiv 2209.15003 |
| LLM prompting (code-davinci-002) | 94.3 | 95.3 | 95.5 | 95.0 | Drozdov et al. 2022, arXiv 2209.15003 |

Honest limits:
- Settings differ. The models above LeAR use large pre-trained models or LLM prompting; some papers also preprocess inputs or relax matching (for example sorting conjuncts). Acore is trained only on CFQ's own training pairs, on one CPU, and matched exactly.
- The LLM-prompting row is a prompting method (large pre-trained model, about 1% of the training data, preprocessed inputs), not an equal-footing architecture comparison. Grounded Graph Decoding tuned on dev (Gai et al. 2021, arXiv 2111.03642, Table 2) reaches 98.6 / 67.9 / 77.4 on MCD1 / MCD2 / MCD3, above Acore on MCD1.
- Speed and robustness (dev set, not blind; see TECHNICAL_REPORT.md section 2.4): median 7.0 ms, p90 59.7 ms, max 105.0 ms per sentence on one CPU core; 26 of 30 noisy non-CFQ sentences gave no output; FLOP not measured.
- Design choices were tuned on the official dev sets (as in other dev-tuned CFQ results); the test sets were not looked at.
- CFQ numbers its query variables in an order the training data does not fully determine; this caps exact match slightly.
- Regression check after this work: COGS test 100.0%, generalization 100.0%; SLOG test 100.0%, generalization 94.7% (unchanged).

Charts: `results/CFQ_mean.png`, `results/CFQ_by_split.png`. Data: `results/CFQ_data.csv`.

---


# Part 2. Unseen grid worlds: frozen benchmark

Conditions: the worlds were fixed before this run (fingerprint below) and the engine was not tuned on these results. Several of these worlds were also used while I built the engine (they appear in the live demo), so by the definition above this benchmark is labelled **not blind**.

Engine: Acore (grid-world engine, frozen before this run) | seeds per task: 30 | worlds fingerprint: `70829b795e87c2d4` | wall time: 535 s

Worlds were fixed before this run and the engine was not tuned on these results. Near-optimal = solved within optimal + 2 steps. Acore gets 10 episodes per world; tabular Q-learning gets 400 (its first 10 are shown separately for the same budget). `q_true_state` is privileged: it is given the hidden state (buttons pressed, key, timer) that Acore must infer.

`rl2_meta` (from `rl2_results.json`): an RL^2 recurrent policy meta-trained with PPO for 56,328,192 environment steps on randomly generated worlds (927,429 parameters); memory is kept across episodes and worlds, no gradient steps at test time. Acore has no pretraining at all.

`*_advisor` agents: Acore with the neural predictor attached as an advisor for outcomes Acore cannot yet predict itself. Acore trusts the advice only as far as it proves right.

### 1. Learning inside one world

Ablations on lever_alarm switch off one part of Acore's exploration at a time, or limit its memory to one event.

#### key_door (optimal 7.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 100% | 100% | 1.0 | 16 | 5.0 (100%) |
| acore_advisor | 30 | 100% | 100% | 1.0 | 16 | 5.0 (100%) |
| q_observation | 30 | 100% | 100% | 1.0 | 69 | 15.1 (100%) |
| q_observation (first 10 ep) | 30 | 100% | 100% | 1.0 | 69 | 10.0 (3%) |
| q_true_state | 30 | 100% | 100% | 1.0 | 69 | 15.1 (100%) |
| q_true_state (first 10 ep) | 30 | 100% | 100% | 1.0 | 69 | 10.0 (3%) |
| random | 30 | 70% | 100% | 1.4 | 128 | - (0%) |
| random (first 10 ep) | 30 | 70% | 100% | 1.4 | 128 | - (0%) |
| rl2_meta | 30 | 47% | 100% | 1.9 | 217 | - (0%) |

- acore_advisor: consulted the neural predictor 6 times per run; its advice was checked 2.1 times, final trust 0.41

#### chest_door (optimal 6.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 100% | 100% | 1.0 | 14 | 7.0 (100%) |
| acore_advisor | 30 | 100% | 100% | 1.0 | 14 | 7.0 (100%) |
| q_observation | 30 | 100% | 100% | 1.0 | 51 | - (0%) |
| q_observation (first 10 ep) | 30 | 100% | 100% | 1.0 | 51 | - (0%) |
| q_true_state | 30 | 100% | 100% | 1.0 | 61 | 12.9 (100%) |
| q_true_state (first 10 ep) | 30 | 100% | 100% | 1.0 | 61 | 9.8 (17%) |
| random | 30 | 73% | 100% | 1.3 | 111 | - (0%) |
| random (first 10 ep) | 30 | 73% | 100% | 1.3 | 111 | - (0%) |
| rl2_meta | 30 | 53% | 100% | 1.7 | 179 | - (0%) |

- acore_advisor: consulted the neural predictor 2 times per run; its advice was checked 2.0 times, final trust 0.35

#### switch_gate (optimal 7.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 100% | 100% | 1.0 | 36 | 4.0 (100%) |
| acore_advisor | 30 | 100% | 100% | 1.0 | 36 | 4.0 (100%) |
| q_observation | 30 | 100% | 100% | 1.0 | 36 | 10.1 (100%) |
| q_observation (first 10 ep) | 30 | 100% | 100% | 1.0 | 36 | 9.3 (70%) |
| q_true_state | 30 | 100% | 100% | 1.0 | 36 | 10.1 (100%) |
| q_true_state (first 10 ep) | 30 | 100% | 100% | 1.0 | 36 | 9.3 (70%) |
| random | 30 | 93% | 100% | 1.1 | 76 | - (0%) |
| random (first 10 ep) | 30 | 93% | 100% | 1.1 | 76 | - (0%) |
| rl2_meta | 30 | 80% | 100% | 1.2 | 100 | - (0%) |

- acore_advisor: consulted the neural predictor 1 times per run; its advice was checked 1.0 times, final trust 0.67

#### timer_3 (optimal 9.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 100% | 100% | 1.0 | 40 | 4.0 (100%) |
| acore_advisor | 30 | 100% | 100% | 1.0 | 40 | 4.0 (100%) |
| q_observation | 30 | 100% | 100% | 1.0 | 39 | 28.7 (100%) |
| q_observation (first 10 ep) | 30 | 100% | 100% | 1.0 | 39 | - (0%) |
| q_true_state | 30 | 100% | 100% | 1.0 | 40 | 14.7 (100%) |
| q_true_state (first 10 ep) | 30 | 100% | 100% | 1.0 | 40 | 10.0 (3%) |
| random | 30 | 93% | 100% | 1.1 | 77 | - (0%) |
| random (first 10 ep) | 30 | 93% | 100% | 1.1 | 77 | - (0%) |
| rl2_meta | 30 | 93% | 100% | 1.1 | 84 | - (0%) |

- delay belief exactly right (cause and lag): 100% of seeds
- acore_advisor: consulted the neural predictor 1 times per run; its advice was checked 1.0 times, final trust 0.67

#### full_world (optimal 22.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 100% | 100% | 1.0 | 46 | 7.0 (100%) |
| acore_advisor | 30 | 100% | 100% | 1.0 | 48 | 6.8 (100%) |
| q_observation | 30 | 3% | 100% | 9.1 | 1339 | - (0%) |
| q_observation (first 10 ep) | 30 | 3% | 67% | 6.4 | 935 | - (0%) |
| q_true_state | 30 | 0% | 100% | 7.3 | 1062 | 179.5 (90%) |
| q_true_state (first 10 ep) | 30 | 0% | 93% | 7.0 | 1013 | - (0%) |
| random | 30 | 0% | 13% | 6.0 | 862 | - (0%) |
| random (first 10 ep) | 30 | 0% | 13% | 6.0 | 862 | - (0%) |
| rl2_meta | 30 | 3% | 3% | 1.0 | 115 | - (0%) |

- delay belief exactly right (cause and lag): 100% of seeds
- acore_advisor: consulted the neural predictor 15 times per run; its advice was checked 4.1 times, final trust 0.48

#### lever_alarm (optimal 15.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 20% | 100% | 3.2 | 359 | 6.8 (100%) |
| acore_ablation_explore_a_off | 30 | 20% | 100% | 3.2 | 363 | 6.6 (100%) |
| acore_ablation_explore_b_off | 30 | 20% | 100% | 3.2 | 359 | 6.6 (100%) |
| acore_ablation_one_event_memory | 30 | 13% | 93% | 3.5 | 423 | 6.2 (60%) |
| acore_advisor | 30 | 20% | 100% | 3.2 | 359 | 6.8 (100%) |
| q_observation | 30 | 13% | 100% | 7.1 | 1023 | - (0%) |
| q_observation (first 10 ep) | 30 | 13% | 77% | 3.9 | 535 | - (0%) |
| q_true_state | 30 | 7% | 100% | 4.7 | 658 | 107.1 (100%) |
| q_true_state (first 10 ep) | 30 | 7% | 100% | 4.7 | 658 | - (0%) |
| random | 30 | 17% | 57% | 4.2 | 587 | - (0%) |
| random (first 10 ep) | 30 | 17% | 57% | 4.2 | 587 | - (0%) |
| rl2_meta | 30 | 0% | 3% | 5.0 | 736 | - (0%) |

- belief probe: 95% of button combinations predicted correctly, perfect in 80% of seeds
- stated door rules: `P` x6, `P&~Q` x24
- Acore episodes that failed: 72, of which 7 were deliberate experiment episodes (Acore chose to test a rival rule)
- acore_advisor: consulted the neural predictor 6 times per run; its advice was checked 4.2 times, final trust 0.20

### 2. Transfer to an unseen world

Target worlds use integers disjoint from the source. `acore_fresh` never saw the source; `acore_body_only` knows only its own body and controls (so any gain over it comes from transferred rules). Ablations switch off transfer, or one part of the exploration, after training.

#### same_rule_new_layout (optimal 9.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore_body_only | 30 | 0% | 100% | 3.0 | 320 | 6.0 (57%) |
| acore_experienced | 30 | 100% | 100% | 1.0 | 9 | 3.0 (100%) |
| acore_experienced_advisor | 30 | 100% | 100% | 1.0 | 9 | 3.0 (100%) |
| acore_fresh | 30 | 0% | 100% | 2.3 | 213 | 6.0 (40%) |
| acore_fresh_advisor | 30 | 0% | 100% | 2.3 | 223 | 6.0 (40%) |
| acore_ablation_transfer_off | 30 | 0% | 100% | 2.7 | 286 | 6.0 (63%) |
| acore_ablation_explore_c_off | 30 | 100% | 100% | 1.0 | 9 | 3.0 (100%) |
| q_true_state | 30 | 0% | 100% | 22.0 | 3209 | 64.9 (100%) |
| q_true_state (first 10 ep) | 30 | 0% | 7% | 7.0 | 934 | - (0%) |
| rl2_meta | 30 | 0% | 7% | 6.0 | 856 | - (0%) |

- belief probe: 98% of button combinations predicted correctly, perfect in 93% of seeds
- acore_experienced_advisor: consulted the neural predictor 1 times per run; its advice was checked 0.0 times, final trust 0.50
- acore_fresh_advisor: consulted the neural predictor 5 times per run; its advice was checked 2.4 times, final trust 0.23

#### wrong_rule_inverted (optimal 7.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore_body_only | 30 | 0% | 100% | 2.2 | 200 | 6.0 (3%) |
| acore_experienced | 30 | 0% | 97% | 2.0 | 162 | 4.0 (93%) |
| acore_experienced_advisor | 30 | 0% | 97% | 2.0 | 162 | 4.0 (93%) |
| acore_fresh | 30 | 0% | 100% | 3.0 | 322 | 6.0 (50%) |
| acore_fresh_advisor | 30 | 0% | 100% | 3.0 | 322 | 6.0 (47%) |
| acore_ablation_transfer_off | 30 | 0% | 97% | 2.3 | 217 | 6.0 (3%) |
| acore_ablation_explore_c_off | 30 | 0% | 97% | 2.0 | 162 | 4.0 (93%) |
| q_true_state | 30 | 7% | 100% | 5.7 | 765 | 54.0 (100%) |
| q_true_state (first 10 ep) | 30 | 7% | 97% | 5.5 | 731 | - (0%) |
| rl2_meta | 30 | 23% | 53% | 2.5 | 292 | - (0%) |

- belief probe: 98% of button combinations predicted correctly, perfect in 93% of seeds
- acore_experienced_advisor: consulted the neural predictor 0 times per run; its advice was checked 0.0 times, final trust 0.50
- acore_fresh_advisor: consulted the neural predictor 5 times per run; its advice was checked 2.4 times, final trust 0.23

#### alien_rule (optimal 12.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore_body_only | 30 | 100% | 100% | 1.0 | 30 | 6.0 (100%) |
| acore_experienced | 30 | 100% | 100% | 1.0 | 26 | - (0%) |
| acore_experienced_advisor | 30 | 100% | 100% | 1.0 | 26 | - (0%) |
| acore_fresh | 30 | 100% | 100% | 1.0 | 34 | 6.0 (100%) |
| acore_fresh_advisor | 30 | 100% | 100% | 1.0 | 34 | 5.9 (100%) |
| acore_ablation_transfer_off | 30 | 100% | 100% | 1.0 | 29 | 6.0 (100%) |
| acore_ablation_explore_c_off | 30 | 100% | 100% | 1.0 | 26 | - (0%) |
| q_true_state | 30 | 7% | 100% | 3.3 | 442 | 97.0 (90%) |
| q_true_state (first 10 ep) | 30 | 7% | 100% | 3.3 | 442 | - (0%) |
| rl2_meta | 30 | 3% | 23% | 3.7 | 500 | - (0%) |

- belief probe: 60% of button combinations predicted correctly, perfect in 0% of seeds
- Acore episodes that failed: 53, of which 0 were deliberate experiment episodes (Acore chose to test a rival rule)
- acore_experienced_advisor: consulted the neural predictor 2 times per run; its advice was checked 0.1 times, final trust 0.49
- acore_fresh_advisor: consulted the neural predictor 6 times per run; its advice was checked 3.8 times, final trust 0.19

#### unrelated_source (optimal 9.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore_body_only | 30 | 0% | 100% | 3.0 | 320 | 6.0 (57%) |
| acore_experienced | 30 | 50% | 93% | 2.1 | 174 | 5.0 (50%) |
| acore_experienced_advisor | 30 | 17% | 93% | 2.9 | 292 | 5.0 (17%) |
| acore_fresh | 30 | 0% | 100% | 2.3 | 213 | 6.0 (40%) |
| acore_fresh_advisor | 30 | 0% | 100% | 2.3 | 223 | 6.0 (40%) |
| acore_ablation_transfer_off | 30 | 0% | 100% | 2.8 | 303 | 6.0 (77%) |
| acore_ablation_explore_c_off | 30 | 3% | 93% | 3.2 | 343 | 5.0 (3%) |
| q_true_state | 30 | 0% | 100% | 22.0 | 3209 | 64.9 (100%) |
| q_true_state (first 10 ep) | 30 | 0% | 7% | 7.0 | 934 | - (0%) |
| rl2_meta | 30 | 0% | 3% | 5.0 | 716 | - (0%) |

- belief probe: 85% of button combinations predicted correctly, perfect in 40% of seeds
- Acore episodes that failed: 42, of which 0 were deliberate experiment episodes (Acore chose to test a rival rule)
- acore_experienced_advisor: consulted the neural predictor 3 times per run; its advice was checked 0.7 times, final trust 0.38
- acore_fresh_advisor: consulted the neural predictor 5 times per run; its advice was checked 2.4 times, final trust 0.23

#### id_shuffle_only (optimal 6.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore_body_only | 30 | 60% | 100% | 1.7 | 113 | 5.5 (77%) |
| acore_experienced | 30 | 100% | 100% | 1.0 | 7 | 3.0 (100%) |
| acore_experienced_advisor | 30 | 100% | 100% | 1.0 | 7 | 3.0 (100%) |
| acore_fresh | 30 | 50% | 100% | 1.8 | 130 | 5.9 (50%) |
| acore_fresh_advisor | 30 | 43% | 100% | 1.8 | 140 | 5.4 (70%) |
| acore_ablation_transfer_off | 30 | 100% | 100% | 1.0 | 12 | 4.0 (100%) |
| acore_ablation_explore_c_off | 30 | 100% | 100% | 1.0 | 7 | 3.0 (100%) |
| q_true_state | 30 | 17% | 100% | 3.1 | 350 | 28.8 (100%) |
| q_true_state (first 10 ep) | 30 | 17% | 100% | 3.1 | 350 | - (0%) |
| rl2_meta | 30 | 40% | 87% | 2.2 | 234 | - (0%) |

- belief probe: 98% of button combinations predicted correctly, perfect in 93% of seeds
- acore_experienced_advisor: consulted the neural predictor 0 times per run; its advice was checked 0.0 times, final trust 0.50
- acore_fresh_advisor: consulted the neural predictor 5 times per run; its advice was checked 1.8 times, final trust 0.40

#### lava_look_is_safe (optimal 9.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore_body_only | 30 | 0% | 97% | 3.4 | 382 | 5.9 (53%) |
| acore_experienced | 30 | 0% | 0% | - | - | - (0%) |
| acore_experienced_advisor | 30 | 0% | 0% | - | - | - (0%) |
| acore_fresh | 30 | 0% | 100% | 2.2 | 201 | 5.7 (73%) |
| acore_fresh_advisor | 30 | 0% | 100% | 2.2 | 201 | 5.7 (73%) |
| acore_ablation_transfer_off | 30 | 0% | 97% | 2.8 | 287 | 6.0 (57%) |
| acore_ablation_explore_c_off | 30 | 0% | 0% | - | - | - (0%) |
| q_true_state | 30 | 0% | 100% | 20.4 | 2981 | 65.1 (100%) |
| q_true_state (first 10 ep) | 30 | 0% | 13% | 6.2 | 838 | - (0%) |
| rl2_meta | 30 | 0% | 10% | 5.0 | 716 | - (0%) |

- belief probe: 98% of button combinations predicted correctly, perfect in 93% of seeds
- stepped on the lava-looking safe tile: 0% of seeds
- acore_experienced_advisor: consulted the neural predictor 0 times per run; its advice was checked 0.1 times, final trust 0.49
- acore_fresh_advisor: consulted the neural predictor 5 times per run; its advice was checked 2.7 times, final trust 0.22

### 3. Combining rules from two worlds

World A teaches 'door iff lever', world B 'door iff no alarm (a +5 lure)'; world C needs both at once and was never seen.

#### a_plus_b_to_c (optimal 15.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore_a_plus_b | 30 | 100% | 100% | 1.0 | 15 | 3.0 (77%) |
| acore_body_only | 30 | 0% | 0% | - | - | - (0%) |
| acore_fresh | 30 | 0% | 0% | - | - | - (0%) |
| acore_ablation_combine_off | 30 | 0% | 0% | - | - | - (0%) |
| q_true_state | 30 | 0% | 100% | 226.5 | 33906 | 393.3 (10%) |
| q_true_state (first 10 ep) | 30 | 0% | 0% | - | - | - (0%) |
| rl2_meta | 30 | 0% | 0% | - | - | - (0%) |

- belief probe: 100% of button combinations predicted correctly, perfect in 100% of seeds

### 4. Stress worlds

rule_change: the door needs P for episodes 1-5, then Q. Q-learning keeps its table and meets the switch half-way through its 400 episodes.

#### delay_5 (optimal 11.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 100% | 100% | 1.0 | 45 | 4.0 (100%) |
| acore_advisor | 30 | 100% | 100% | 1.0 | 45 | 4.0 (100%) |
| q_observation | 30 | 100% | 100% | 1.0 | 44 | 30.0 (100%) |
| q_observation (first 10 ep) | 30 | 100% | 100% | 1.0 | 44 | - (0%) |
| q_true_state | 30 | 100% | 100% | 1.0 | 43 | 17.6 (100%) |
| q_true_state (first 10 ep) | 30 | 100% | 100% | 1.0 | 43 | - (0%) |
| random | 30 | 93% | 100% | 1.1 | 80 | - (0%) |
| random (first 10 ep) | 30 | 93% | 100% | 1.1 | 80 | - (0%) |
| rl2_meta | 30 | 90% | 100% | 1.1 | 87 | - (0%) |

- delay belief exactly right (cause and lag): 100% of seeds
- acore_advisor: consulted the neural predictor 1 times per run; its advice was checked 1.0 times, final trust 0.67

#### delay_10 (optimal 16.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 100% | 100% | 1.0 | 49 | - (0%) |
| acore_advisor | 30 | 100% | 100% | 1.0 | 49 | - (0%) |
| q_observation | 30 | 100% | 100% | 1.0 | 48 | 40.5 (100%) |
| q_observation (first 10 ep) | 30 | 100% | 100% | 1.0 | 48 | 10.0 (3%) |
| q_true_state | 30 | 100% | 100% | 1.0 | 50 | 22.8 (100%) |
| q_true_state (first 10 ep) | 30 | 100% | 100% | 1.0 | 50 | - (0%) |
| random | 30 | 90% | 100% | 1.1 | 86 | - (0%) |
| random (first 10 ep) | 30 | 90% | 100% | 1.1 | 86 | - (0%) |
| rl2_meta | 30 | 90% | 100% | 1.1 | 93 | - (0%) |

- delay belief exactly right (cause and lag): 0% of seeds
- acore_advisor: consulted the neural predictor 11 times per run; its advice was checked 2.0 times, final trust 0.72

#### door_80pct (optimal 11.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 97% | 100% | 1.0 | 43 | 5.5 (67%) |
| acore_advisor | 30 | 97% | 100% | 1.0 | 43 | 5.5 (67%) |
| q_observation | 30 | 83% | 100% | 1.2 | 124 | - (0%) |
| q_observation (first 10 ep) | 30 | 83% | 100% | 1.2 | 124 | - (0%) |
| q_true_state | 30 | 50% | 100% | 1.7 | 199 | 69.9 (100%) |
| q_true_state (first 10 ep) | 30 | 50% | 100% | 1.7 | 199 | - (0%) |
| random | 30 | 50% | 100% | 2.1 | 262 | - (0%) |
| random (first 10 ep) | 30 | 50% | 100% | 2.1 | 262 | - (0%) |
| rl2_meta | 30 | 37% | 97% | 2.6 | 325 | - (0%) |

- belief probe: 62% of button combinations predicted correctly, perfect in 20% of seeds
- stated door rules: `#&P` x1, `P` x6, `P&Q` x1, `P&R` x1, `P&~R` x1
- Acore episodes that failed: 22, of which 1 were deliberate experiment episodes (Acore chose to test a rival rule)
- acore_advisor: consulted the neural predictor 5 times per run; its advice was checked 3.9 times, final trust 0.22

#### switch_closes (optimal 4.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 43% | 100% | 2.1 | 179 | 4.6 (100%) |
| acore_advisor | 30 | 43% | 100% | 2.1 | 179 | 4.6 (100%) |
| q_observation | 30 | 50% | 100% | 1.5 | 93 | 7.9 (100%) |
| q_observation (first 10 ep) | 30 | 50% | 100% | 1.5 | 93 | 7.6 (93%) |
| q_true_state | 30 | 50% | 100% | 1.5 | 93 | 7.9 (100%) |
| q_true_state (first 10 ep) | 30 | 50% | 100% | 1.5 | 93 | 7.6 (93%) |
| random | 30 | 50% | 100% | 1.9 | 168 | - (0%) |
| random (first 10 ep) | 30 | 50% | 100% | 1.9 | 168 | - (0%) |
| rl2_meta | 30 | 47% | 100% | 2.4 | 241 | - (0%) |

- acore_advisor: consulted the neural predictor 2 times per run; its advice was checked 1.6 times, final trust 0.57

#### lava_while_pressed (optimal 12.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 100% | 100% | 1.0 | 31 | 6.6 (40%) |
| acore_advisor | 30 | 100% | 100% | 1.0 | 31 | 6.6 (37%) |
| q_observation | 30 | 73% | 100% | 1.4 | 154 | - (0%) |
| q_observation (first 10 ep) | 30 | 73% | 100% | 1.4 | 154 | - (0%) |
| q_true_state | 30 | 57% | 100% | 1.5 | 177 | 29.3 (100%) |
| q_true_state (first 10 ep) | 30 | 57% | 100% | 1.5 | 177 | - (0%) |
| random | 30 | 27% | 100% | 3.7 | 512 | - (0%) |
| random (first 10 ep) | 30 | 27% | 100% | 3.7 | 512 | - (0%) |
| rl2_meta | 30 | 13% | 27% | 3.6 | 463 | - (0%) |

- belief probe: 75% of button combinations predicted correctly, perfect in 50% of seeds
- stated door rules: `H` x15, `P` x15
- Acore episodes that failed: 17, of which 4 were deliberate experiment episodes (Acore chose to test a rival rule)
- acore_advisor: consulted the neural predictor 4 times per run; its advice was checked 2.7 times, final trust 0.26

#### lure_locks_door (optimal 11.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 17% | 23% | 2.0 | 173 | 6.1 (23%) |
| acore_advisor | 30 | 17% | 23% | 2.0 | 173 | 6.1 (23%) |
| q_observation | 30 | 13% | 100% | 8.8 | 1236 | - (0%) |
| q_observation (first 10 ep) | 30 | 13% | 50% | 2.3 | 255 | - (0%) |
| q_true_state | 30 | 17% | 100% | 8.7 | 1213 | 108.9 (100%) |
| q_true_state (first 10 ep) | 30 | 17% | 80% | 3.1 | 374 | - (0%) |
| random | 30 | 20% | 87% | 3.7 | 483 | - (0%) |
| random (first 10 ep) | 30 | 20% | 87% | 3.7 | 483 | - (0%) |
| rl2_meta | 30 | 10% | 80% | 4.1 | 548 | - (0%) |

- belief probe: 77% of button combinations predicted correctly, perfect in 7% of seeds
- stated door rules: `P` x5, `P&~Q` x2
- Acore episodes that failed: 237, of which 0 were deliberate experiment episodes (Acore chose to test a rival rule)
- acore_advisor: consulted the neural predictor 6 times per run; its advice was checked 3.8 times, final trust 0.34
- episodes in which Acore ate the lure (mean of 10): 7.9

#### decoys (optimal 12.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 100% | 100% | 1.0 | 40 | 6.3 (100%) |
| acore_advisor | 30 | 100% | 100% | 1.0 | 40 | 6.2 (100%) |
| q_observation | 30 | 57% | 100% | 1.8 | 221 | - (0%) |
| q_observation (first 10 ep) | 30 | 57% | 100% | 1.8 | 221 | - (0%) |
| q_true_state | 30 | 37% | 100% | 2.0 | 244 | 55.2 (100%) |
| q_true_state (first 10 ep) | 30 | 37% | 100% | 2.0 | 244 | - (0%) |
| random | 30 | 10% | 83% | 4.8 | 677 | - (0%) |
| random (first 10 ep) | 30 | 10% | 83% | 4.8 | 677 | - (0%) |
| rl2_meta | 30 | 7% | 70% | 4.2 | 586 | - (0%) |

- belief probe: 100% of button combinations predicted correctly, perfect in 100% of seeds
- stated door rules: `P` x30
- acore_advisor: consulted the neural predictor 6 times per run; its advice was checked 3.3 times, final trust 0.25

#### rule_change (optimal 11.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 100% | 100% | 1.0 | 37 | 5.0 (90%) |
| q_true_state | 30 | 57% | 100% | 1.6 | 182 | 69.7 (97%) |
| q_true_state (first 10 ep) | 30 | 57% | 100% | 1.6 | 182 | - (0%) |
| rl2_meta | 30 | 37% | 100% | 2.5 | 317 | - (0%) |

- Acore episodes that failed: 3, of which 0 were deliberate experiment episodes (Acore chose to test a rival rule)
- after the switch (optimal 5.0 steps): Acore solved the first new-rule episode in 97% of seeds and 98% of all new-rule episodes; mean steps [38.5, 5.7, 15.6, 49.4, 27.0]. Q-learning solved 44% of its first 5 episodes after its switch; first near-optimal episode after 16.0 episodes

### Where Acore breaks

82 (task, seed) pairs end their last episode unsolved; all are listed in `broken_worlds.json` with the world definition.

| task | seeds unsolved at the end |
|---|---|
| transfer:lava_look_is_safe | 30 |
| within:lure_locks_door | 23 |
| transfer:alien_rule | 21 |
| within:door_80pct | 4 |
| transfer:wrong_rule_inverted | 2 |
| transfer:unrelated_source | 2 |

