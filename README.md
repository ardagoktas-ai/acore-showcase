# Acore

Acore is a general AI that I am building on my own, from the learning core up to my own chip design. My goal is general intelligence. Today Acore is measured on two kinds of tasks: learning the grammar of a language from examples, and discovering the rules of worlds it has never seen. Every number below says what was measured, under which conditions, and whether the test was blind.

- **Language demo:** [huggingface.co/spaces/ardagoktas-ai/acore-language](https://huggingface.co/spaces/ardagoktas-ai/acore-language)
- **Unseen-worlds demo:** [huggingface.co/spaces/ardagoktas-ai/acore-worlds](https://huggingface.co/spaces/ardagoktas-ai/acore-worlds)

## Language: learning grammar from examples

Acore is given no grammar. It learns which words do what, how they combine and what the sentence means only from training pairs (sentence → meaning). Scoring is exact match of the whole output.

| Benchmark | What it tests | Acore | Strongest comparison | Blind? |
|---|---|---|---|---|
| SCAN (Lake & Baroni 2018) | commands → actions, with 10 training examples | **100%** | Transformer: 96.5% with 1,600 examples (my baseline run) | not blind |
| SCAN, new word ("add jump") | a word seen only on its own, used in longer commands | **100%** (25 examples) | Transformer: 0% (14,670 examples, my baseline run) | not blind |
| COGS (Kim & Linzen 2020) | 21,000 sentences in structures unseen in training | **100%** | Transformer 35%, LSTM 16% (published) | not blind |
| SLOG (Li et al. 2023), best blind run | 17,000 sentences: relative clauses, center embedding, questions, deep recursion | **69.1%** | AM-Parser 70.8% ± 4.3 (published) | **blind** |
| SLOG, final run | same set | **94.7%** | AM-Parser 70.8% ± 4.3 (published) | not blind |
| CFQ (Keysers et al. 2020), mean of MCD1-3 | questions → database queries, in combinations unseen in training | **93.9%** | LLM prompting 95.0%, LeAR 90.9%, T5-11B 40.9% (published) | **blind** |

"Blind" means: I developed only on training and validation data, froze and hashed the code, and ran the test set once. "Not blind" means that a result does not meet all of these conditions; the reason is given under "Honest limits". On SLOG I had seen only per-category scores of my earlier blind run, never a test sentence or an error; this still makes the final run not blind.

A 2026 preprint (arXiv 2607.02307) reported 75.9% ± 6.4 (CCG + BERT-base) and 90.7% ± 4.9 (CCG + DeBERTa-v3-large) on SLOG. Its author withdrew it on 16 August 2026 because of an evaluation-metric mismatch, so I list those numbers for reference only and do not compare against them.

![SLOG](results/SLOG_overall.png)

## Unseen worlds: discovering rules and transferring them

Acore enters grid worlds it has never seen. It does not know which cell is its body, what its actions do or what any object means. It finds hidden and delayed causes, tests rival explanations, and carries what it learned into new worlds. It has no pretraining.

Frozen benchmark, 21 tasks × 30 seeds, against tabular Q-learning (including a version given the hidden state), a random agent, an oracle, and RL², a meta-RL agent meta-trained for 56 million steps. The worlds were fixed before the run and Acore was not tuned on these results; some of them were also used while I built Acore, so I label this benchmark not blind.

| Task (first episode in the world) | Acore | RL² |
|---|---|---|
| Unseen world: same rule, new layout and integers | **100%** | 0% |
| Rule synthesis: two rules from two worlds, combined in a third | **100%** | 0% |
| Full world: lava, noise, delayed timer | **100%** | 3% |
| Door that works only 80% of the time | **97%** | 37% |

Next to the core, I trained a 27.6M-parameter neural predictor that forecasts the next frame, the reward and the episode end of these worlds. First model → current model, on held-out worlds:

| | First model | Current model |
|---|---|---|
| Cells that change, predicted right | 34.9% | **95.5%** |
| Exit (+100) recognised | 0% | **76.8%** |
| Episode end recognised | 0% | **78.8%** |
| Next frame exactly right | 31.2% | **70.0%** |

## Hardware

<!-- chip -->
I design my own hardware for Acore: a core accelerator (two versions) and an NPU, with my own driver. These are designs, measured in simulation and in the open-source SkyWater 130 nm physical-design flow; no chip has been manufactured.

| | Core accelerator v0.1 | Core accelerator v0.2 |
|---|---|---|
| Clock, guaranteed at all 9 process/voltage/temperature corners | 13.3 MHz | 35.7 MHz |
| Clock at the typical corner | 22.4 MHz | 65.3 MHz |
| Die area (130 nm) | 0.52 mm² | 0.87 mm² |
| Sign-off checks (timing at all corners, DRC, LVS, antenna) | all clean | all clean |

Every design is checked bit-exact against a reference model in RTL and gate-level simulation; the NPU driver passes 2,000 random and edge-case problems bit-exact through a cycle-accurate model of the chip.

NPU layout: in progress; I will publish results once they meet my own bar.
<!-- /chip -->

## Honest limits

- My best SLOG result (94.7%) is not blind. My best blind SLOG result (69.1%) is below AM-Parser (70.8%).
- COGS is not a blind test: I looked at its generalization errors while building Acore. SCAN was not run as a frozen, single-shot test, so I label it not blind as well.
- One small rule about English question word order is set by hand; everything else in the language results is learned from the training data.
- SCAN, COGS and SLOG are synthetic English with small vocabularies. They test structural generalization, not general language ability.
- Results for other models are taken from their papers, except the SCAN Transformer, which I trained myself (one seed per size).
- In the grid worlds, Acore breaks on a +5 lure that locks the door, lava-looking tiles that are actually safe, 10-step delays and unreliable rules. These cases are measured and kept in [`broken_worlds.json`](broken_worlds.json).

## More

- **Results, all numbers:** [RESULTS.md](RESULTS.md)
- **Technical report:** [TECHNICAL_REPORT.md](TECHNICAL_REPORT.md)
- **Charts and raw data:** [results/](results/)
- **Neural predictor weights (access on request):** [huggingface.co/ardagoktas-ai/acore-predictor](https://huggingface.co/ardagoktas-ai/acore-predictor)
- **Hugging Face:** [huggingface.co/ardagoktas-ai](https://huggingface.co/ardagoktas-ai)

The source code is private. Access for due diligence is available on request.

## License

Copyright © 2026 Arda Göktaş. All rights reserved. See [LICENSE](LICENSE).
