# Acore: General-Purpose Reasoning Core

🚀 **Try the live demo (no installation):** [Launch Acore on Hugging Face Spaces](https://ardagoktas-ai-acore-demo.hf.space)

Acore is a general-purpose reasoning core I built from first principles. It enters worlds it has never seen, discovers their rules on its own, and transfers what it learned to new worlds. It is my path toward general intelligence.

It starts knowing nothing: not which cell is its body, not what its actions do, not what any object means. It finds hidden and delayed causes, designs experiments to separate rival explanations, and transfers what it learned to new worlds. It has no pretraining.

## Results

Frozen benchmark, 21 tasks × 30 seeds, against tabular Q-learning (including a version given the hidden state), a random agent, an oracle, and RL², a meta-RL agent meta-trained for 56 million steps:

| Task (first episode in the world) | Acore | RL² |
|---|---|---|
| Unseen world: same rule, new layout and integers | **100%** | 0% |
| Rule synthesis: two rules from two worlds, combined in a third | **100%** | 0% |
| Full world: lava, noise, delayed timer | **100%** | 3% |
| Door that works only 80% of the time | **97%** | 37% |

**Acore's neural predictor**, my 27.6M-parameter neural predictor, first model → current model on held-out worlds:

| | First model | Current model |
|---|---|---|
| Cells that change, predicted right | 34.9% | **95.5%** |
| Exit (+100) recognised | 0% | **76.8%** |
| Episode end recognised | 0% | **78.8%** |
| Next frame exactly right | 31.2% | **70.0%** |

Where Acore breaks (a +5 lure that locks the door, lava-looking tiles that are actually safe, 10-step delays, unreliable rules) is measured and published too.

- **Technical report:** [TECHNICAL_REPORT.md](TECHNICAL_REPORT.md)
- **Full benchmark:** [RESULTS.md](RESULTS.md)
- **Neural predictor:** [huggingface.co/ardagoktas-ai/acore-v1](https://huggingface.co/ardagoktas-ai/acore-v1)
- **Hugging Face:** [huggingface.co/ardagoktas-ai](https://huggingface.co/ardagoktas-ai)

The source code is private; access is available on request.

## License

See [LICENSE](LICENSE). © Arda Göktaş.
