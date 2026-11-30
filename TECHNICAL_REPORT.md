# Acore: a reasoning core that discovers the rules of unseen worlds, measured honestly

**Arda Göktaş** · technical report · December 2026 · live demo: https://ardagoktas-ai-acore-demo.hf.space

## Abstract

Acore is a general-purpose reasoning core I built from first principles. It is
dropped into a world it knows nothing about: it sees only a grid of integers,
does not know which cell is its body, what its actions do, or what any object
means. It finds its body, induces causal rules (including hidden state and
delayed effects), designs experiments to tell rival rules apart, and carries
what it learned into worlds it has never seen by structural analogy. It has no
pretraining and no neural network inside.

Next to it I trained Acore-WM, a 27.6M-parameter transformer world model, on
millions of randomly generated worlds. External testers found that its first
version (v1) predicted the frame well on average but missed exactly the rare
events that matter: it never predicted an episode end and recognised lava 9.5%
of the time. Version 3 fixes this (exit recognised 76.8% of the time, episode
end 78.8%, changed cells 95.5%).

I evaluated both with a frozen benchmark of 21 tasks × 30 seeds against tabular
Q-learning (including a version given the hidden state), a random agent, an
oracle, and RL², a meta-reinforcement-learning agent meta-trained for 56 million
steps. Acore solves most worlds in its first episode where RL² rarely solves
them at all; it also has clear failure modes, which this report lists and which
are kept as a test set.

## 1. Setting and stated priors

Every world emits only an integer grid. The mapping from symbols to integers
and from actions to directions is shuffled per seed, so nothing can be read
from the numbers themselves. Rewards and episode ends are observed; rules are
never given.

The claims in this report hold under these priors, which are built into Acore:

- observations are 2-D integer grids and exactly one cell is "my body";
- there are 4 discrete actions, each a fixed move in some direction;
- objects are cell values, and an interaction is bumping the cell ahead;
- hidden state is explained by conjunctions of past events within one episode;
- delayed effects are searched up to 5 steps;
- rewards and episode ends are observed, never given as rules.

## 2. How Acore works

1. **Body discovery.** By babbling, Acore finds which cell value moves with its
   actions and which action moves it in which direction.
2. **Schemas.** Each experience becomes a local rule: in this context (my cell,
   the cell ahead, what I remember), this action changes these cells, gives
   this reward and may end the episode. The most specific matching schema
   predicts.
3. **Hidden causes.** When the same bump gives different outcomes (a door that
   sometimes opens), Acore keeps a version space of formulas over remembered
   events ("opens iff P was pressed and Q was not") and eliminates every formula
   a new observation contradicts.
4. **Delayed causes.** A change with no local cause is linked to earlier events
   at a fixed lag (a timer that opens a gate 3 steps later).
5. **Experiments.** Rival hypotheses that would lead to different behaviour earn
   an information bonus, so Acore designs clean tests, for example pressing one
   button alone. After a success it may spend a budgeted "science episode" to
   resolve harmless-looking rivals (superstitions).
6. **Planning.** Acore imagines a graph of reachable situations with its own
   model and solves it by value iteration (native C++ kernel, float64,
   bit-identical to the numpy path).
7. **Transfer by structural analogy.** In a new world with new integers, Acore
   enumerates whole-role mappings ("this new value plays the role of the
   lever"), weighs them by profile similarity, eliminates every structure whose
   predictions fail, and can fuse roles learned in two different worlds into
   one law (rule synthesis).

The engine's 25-test suite runs in 564 ms on my PC (768 ms before this round of
optimisation), with identical decisions through the native, numpy and
pure-Python paths.

## 3. Feedback from external testers and what changed

I shared the live demo in developer communities and received detailed feedback
from five people. Each point became a change that can be checked in the code
and in the numbers:

| Feedback | Change | Effect |
|---|---|---|
| Transfer sometimes makes things worse than starting fresh | Four engine fixes: per-tick replay of steps seen before the body is known; structures refuted by every change they predict, including delayed ones; experiments that refuted nothing are not repeated; evidence counts restart per world | Cases where experience hurt in the demo's transfer matrix: 45 → 29 of 256 |
| The engine is slower than it needs to be | Imagined grids hash once; schema choice and event templates reused within a pass; flat arrays; strongly connected components on row numbers | Test suite 768 → 564 ms, identical results |
| The world model's reward and terminal heads do not separate lava from the exit; only ~23% of changed cells are right | Changed-cell weighting, class-balanced reward and terminal losses, event-rich training data, new metrics (section 5) | Changed cells 34.9% → 95.5%, exit 0% → 76.8%, episode end 0% → 78.8% |
| Compare against classical RL | Tabular Q-learning baselines on the same worlds and seeds | Section 6 |
| Use a real methodology: meta-RL as the main rival, oracle and random bounds, many seeds, wrong-rule transfer, id shuffling, belief probes, ablations, frozen worlds, and worlds built to break it | `eval_suite.py`, RL² baseline, stress worlds, a belief probe and `broken_worlds.json` | Sections 6 and 7 |

## 4. Acore-WM: the world model

A decoder-only transformer (8 layers, width 512, 27,581,846 parameters) reads a
trajectory as tokens: each frame as one token per row (cells embedded and
concatenated), each action as one token. From each action token and row token
it predicts the next frame row by row, plus the reward class (−1, −30, +100,
+5) and whether the episode ends. Training data is generated on the fly from
random layouts, palettes and action permutations with keys, chests, switches,
timers, lever and alarm rules, lures, lava and noisy cells.

**v1** was trained from scratch on one H100 for 57,668 steps. **v3**
fine-tunes v1 for 190,000 steps (2.48 h, $11.50) with:

- frame loss on cells that change between two frames weighted ×10 (only 2.0% of cells change);
- reward and terminal classes weighted by inverse square-root frequency
  (+100 and episode ends are each 0.8% of steps);
- 30% of training trajectories from an event-rich scripted policy.

`eval_loss` stays the plain, unweighted loss on the same 32 held-out worlds as
v1, so the versions are directly comparable. All other numbers below come from
256 held-out trajectories (11,903 steps).

| Held-out metric | v1 | v3 |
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

The price is visible in two places: ordinary steps are recognised less often
(99.1% → 89.4%), and episode-end precision is low (F1 0.34 at 78.8% recall),
because the model now raises alarms that v1 never raised.

**Imagination test.** From step 8 of a held-out trajectory, the model imagines
the future from its own predictions (each frame decoded row by row and fed
back, with the true actions), compared against a baseline that copies the
last frame:

| Horizon | Changed cells right (v1 → v3) | Exact frame (v1 → v3) | Copy baseline, exact frame |
|---|---|---|---|
| 1 step | 34.8% → **97.1%** | 33.9% → **71.1%** | 43.6% |
| 5 steps | 27.8% → **75.5%** | 23.3% → **42.4%** | 28.6% |
| 10 steps | 25.1% → **53.3%** | 16.6% → **26.6%** | 24.6% |

v3 beats copying at every horizon on changed cells and exact frames. At 10
steps its accuracy on all cells (96.0%) falls below copying (97.0%): imagined
errors accumulate, so long rollouts are not yet reliable.

**Hidden-rule probe.** In the frozen benchmark worlds, a press sequence is
scripted, the agent walks to the door, and the model is asked whether the next
bump opens it. It only sees this one episode. v3 scores 25–65% (v1 scores
50–75% only because it always answers "closed"). Inferring a hidden rule from a
single trajectory is beyond this model, while Acore, after 10 episodes, answers
95% (lever and alarm), 100% (decoys) and 100% (combined rule) of the same
questions correctly. This is the division of labour behind section 8.

## 5. The benchmark

`eval_suite.py` runs 21 frozen tasks × 30 seeds (worlds fingerprint
`70829b795e87c2d4`, fixed before results were seen; the engine was not tuned on
them):

- **Inside one world:** key, chest, switch, timer, a full world with lava,
  noise and a delayed timer, and a lever/alarm world whose door opens iff P was
  pressed and Q was not.
- **Transfer to an unseen world** (disjoint integers): the same rule in a new
  layout, the opposite rule, an alien rule, an unrelated source world, an id
  shuffle only, and a world whose lava-looking tiles are actually safe.
- **Rule synthesis:** world A teaches "door iff lever", world B "door iff no
  alarm" (the alarm is a +5 lure); world C needs both together and was never seen.
- **Stress:** 5- and 10-step delays, a door that works 80% of the time, a
  switch that closes instead of opening, tiles that are lava only while a
  button is held, a rule that changes between episodes, a lure that locks the
  door, and useless but tempting decoys.

**Agents.**
- Acore (10 episodes per world, no pretraining).
- Fresh Acore and an Acore that knows only its own body, to separate rule
  transfer from body knowledge.
- Ablations of single mechanisms.
- Tabular Q-learning, 400 episodes: once on raw observations, and once
  privileged, given the true hidden state that Acore must infer.
- A random agent.
- An oracle (the optimal step count).
- **RL²**: a GRU policy (927k parameters) meta-trained with PPO for 56.3
  million steps on randomly generated worlds, keeping its memory across
  episodes and worlds, with no gradient steps at test time. My first RL² run
  collapsed (its policy entropy fell to 0.04 and it stopped exploring); I
  restarted it with a higher entropy bonus (0.05), and every number here comes
  from the healthy run.

## 6. Results

Share of 30 seeds solved in the **first** episode in the world, and the number
of episodes until the first success (`-`: never within the budget):

| Task | Acore | RL² (56M steps) | Q-learning, true state (first 10 ep) | Random |
|---|---|---|---|---|
| Full world (lava, noise, delayed timer) | **100%** | 3% | 0% (first success ep 7.0) | 0% |
| Lever and alarm (P and not Q) | 20%, solved by ep 3.2, 100% of seeds | 0% (3% ever) | 7%, ep 4.7, 71.6 lava hits | 17% |
| Decoys | **100%** | 7% | 37% | 10% |
| Door works 80% of the time | **97%** | 37% | 50% | 50% |
| Rule changes after episode 5 (first episode under the new rule) | **97%** | 60% | 44% of its first 5 episodes after the change | - |

Transfer (first episode in the unseen world):

| Task | Experienced Acore | Without analogy | Body only | Fresh Acore | RL² |
|---|---|---|---|---|---|
| Same rule, new layout | **100%** | 0% | 0% | 0% | 0% |
| Only the integers change | **100%** | 100% | 60% | 50% | 40% |
| Opposite rule | 0%, then near-optimal in 93% of seeds | 0% | 0% | 0% | 23% |
| Unrelated source (timer) | 50% | 0% | 0% | 0% | 0% |
| A + B → C (rule synthesis) | **100%** | 0% (synthesis off) | 0% | 0% | 0% |

Q-learning given the true state needs 226.5 episodes on average to first solve
world C.

**Does Acore use the rule it states?** The belief probe asks Acore's own
imagination, for every combination of buttons, whether the door will open, and
scores it against the true rule. Acore is right on:
- **100%** of combinations for the decoys and for the synthesised rule;
- **98.3%** after correct, inverted and id-shuffled transfer;
- **95%** in the lever/alarm world.

The delayed-cause belief (cause and lag both right) is correct in 100% of seeds
at 3- and 5-step delays.

**Ablations.**
- Switching analogy off removes first-episode transfer entirely (100% → 0% on
  the same rule in a new layout).
- In the lever/alarm world, the information bonus and the science episodes make
  no measurable difference.
- Shrinking working memory to one event drops reaching near-optimal behaviour
  from 100% to 60% of seeds.

## 7. Where Acore breaks

82 (task, seed) pairs end their last episode unsolved. All of them are kept,
with world definitions, in `broken_worlds.json`.

- **A lure that locks the door** (23 of 30 seeds unsolved). Acore eats the +5
  lure in 7.9 of 10 episodes. Locally it is a reward; that it locks the door is
  a hidden effect Acore rarely isolates. RL² and Q-learning eventually solve
  this world in 80% of seeds. This is the clearest case where reward-driven
  baselines beat Acore.
- **Lava-looking tiles that are safe** (30 of 30 unsolved after transfer).
  The analogy maps the new tiles to lava; Acore never steps on one, so the wrong
  analogy is never refuted. Fresh Acore solves it. Negative transfer through an
  untested belief is the failure mode to fix next.
- **An alien rule** (P and R both needed; 21 of 30 unsolved at the end). Acore
  solves it in the first episode, then loses it: the belief probe is only 60%
  right.
- **A 10-step delay.** Acore still solves the world (the gate opens on its
  own), but its causal belief is wrong in every seed, because delays are
  searched only up to 5 steps.
- **A door that works 80% of the time.** Acore solves it, but its stated rule
  is confused (belief probe 62.5%): the rule model assumes determinism.
- **Lava only while a button is held.** Acore solves every first episode but
  hits the conditional lava 24 times over 10 episodes, against 7.8 for
  Q-learning given the true state.

## 8. Acore with the world model as an advisor

Acore can now attach an advisor: a callable that, for an action whose outcome
Acore cannot imagine at all, returns the expected reward shift. The advice
enters imagination as a reward prior keyed like a schema context, so the whole
plan uses it, and it is ignored once Acore experiences the outcome. Two
safeguards make a wrong advisor harmless:
- the advice is weighted by a running estimate of how often it proved right;
- a warning loses half its weight per episode unless confirmed.

With no advisor attached, every decision is identical to the plain engine.

The mechanism was checked with two synthetic advisors that read the true
physics (`advisor_check.py`, 10 seeds):
- **Oracle:** lava hits in the first episode of the full world fall from 1.0
  to 0.1, and first-episode success in the lever/alarm world doubles (20% → 40%).
- **Liar:** first-episode success drops, but Acore stops trusting the liar
  and is back to full success within one or two episodes (for example key and
  door: 0, 0, 1, 1, 1). Before the safeguards, a liar locked Acore out of the
  goal permanently.

With Acore-WM v3 as the advisor, the benchmark shows **no measurable gain**.
Trust settles at 0.2–0.5, and in one task first-episode success drops (50% →
17% after an unrelated source world). The reason is the same as in section 4:
the cases where Acore is blind are new objects in new worlds, and the world
model cannot infer their meaning from one episode either. The integration and
its safety are in place. The model's in-context rule inference is what must
improve before it helps.

## 9. Limitations and next steps

- The worlds are small grids and the priors in section 1 are strong; nothing
  here is claimed beyond them.
- The next engine work follows from section 7: test analogies that predict
  danger instead of avoiding them forever, handle stochastic rules, extend the
  delay search, and isolate hidden effects of rewarding objects.
- The world model needs in-context rule inference (longer contexts, multi-episode
  training) before it can help Acore in new worlds; long rollouts drift after
  about 10 steps.
- The NPU driver's simulation backend has not yet been built on a machine with
  Verilator; only the reference backend is verified.

## 10. Reproducibility

- `python test_v3.py`: 25 engine tests.
- `python eval_suite.py --seeds 30`: the benchmark, about 9 minutes on 2 CPU cores.
- `python advisor_check.py`: the oracle and liar advisor check.
- `python train.py --eval-only <checkpoint>`: held-out world-model metrics.
- `python wm_tools.py --ckpt <checkpoint> --rollout --probe`: the imagination
  test and the hidden-rule probe.
- `python rl2_baseline.py`: trains RL²; `--eval` scores it on the frozen tasks.
- GPU work for this report: one rented H100 for about 3.4 hours (about $16),
  with v3 and RL² trained at the same time.
