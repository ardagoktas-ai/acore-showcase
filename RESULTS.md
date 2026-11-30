# Acore evaluation

Engine: A-CORE v1.9 | seeds per task: 30 | worlds fingerprint: `70829b795e87c2d4` | wall time: 535 s

Worlds were fixed before this run and the engine was not tuned on these results. Near-optimal = solved within optimal + 2 steps. Acore gets 10 episodes per world; tabular Q-learning gets 400 (its first 10 are shown separately for the same budget). `q_true_state` is privileged: it is given the hidden state (buttons pressed, key, timer) that Acore must infer.

`rl2_meta` (from `rl2_results.json`): an RL^2 recurrent policy meta-trained with PPO for 56,328,192 environment steps on randomly generated worlds (927,429 parameters); memory is kept across episodes and worlds, no gradient steps at test time. Acore has no pretraining at all.

`*_wm` agents (from `wm_results.json`): Acore with the world model (`checkpoints_v3/latest.pt`) attached as an advisor for outcomes Acore cannot imagine yet. The advice enters imagination as a reward prior, weighted by how often it proved right; warnings fade by half per episode unless confirmed.

## 1. Learning inside one world

Ablations on lever_alarm switch off the information bonus, the science episodes, or shrink working memory to one event.

### key_door (optimal 7.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 100% | 100% | 1.0 | 16 | 5.0 (100%) |
| acore_wm | 30 | 100% | 100% | 1.0 | 16 | 5.0 (100%) |
| q_observation | 30 | 100% | 100% | 1.0 | 69 | 15.1 (100%) |
| q_observation (first 10 ep) | 30 | 100% | 100% | 1.0 | 69 | 10.0 (3%) |
| q_true_state | 30 | 100% | 100% | 1.0 | 69 | 15.1 (100%) |
| q_true_state (first 10 ep) | 30 | 100% | 100% | 1.0 | 69 | 10.0 (3%) |
| random | 30 | 70% | 100% | 1.4 | 128 | - (0%) |
| random (first 10 ep) | 30 | 70% | 100% | 1.4 | 128 | - (0%) |
| rl2_meta | 30 | 47% | 100% | 1.9 | 217 | - (0%) |

- acore_wm: consulted the world model 6 times per run; its advice was checked 2.1 times, final trust 0.41

### chest_door (optimal 6.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 100% | 100% | 1.0 | 14 | 7.0 (100%) |
| acore_wm | 30 | 100% | 100% | 1.0 | 14 | 7.0 (100%) |
| q_observation | 30 | 100% | 100% | 1.0 | 51 | - (0%) |
| q_observation (first 10 ep) | 30 | 100% | 100% | 1.0 | 51 | - (0%) |
| q_true_state | 30 | 100% | 100% | 1.0 | 61 | 12.9 (100%) |
| q_true_state (first 10 ep) | 30 | 100% | 100% | 1.0 | 61 | 9.8 (17%) |
| random | 30 | 73% | 100% | 1.3 | 111 | - (0%) |
| random (first 10 ep) | 30 | 73% | 100% | 1.3 | 111 | - (0%) |
| rl2_meta | 30 | 53% | 100% | 1.7 | 179 | - (0%) |

- acore_wm: consulted the world model 2 times per run; its advice was checked 2.0 times, final trust 0.35

### switch_gate (optimal 7.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 100% | 100% | 1.0 | 36 | 4.0 (100%) |
| acore_wm | 30 | 100% | 100% | 1.0 | 36 | 4.0 (100%) |
| q_observation | 30 | 100% | 100% | 1.0 | 36 | 10.1 (100%) |
| q_observation (first 10 ep) | 30 | 100% | 100% | 1.0 | 36 | 9.3 (70%) |
| q_true_state | 30 | 100% | 100% | 1.0 | 36 | 10.1 (100%) |
| q_true_state (first 10 ep) | 30 | 100% | 100% | 1.0 | 36 | 9.3 (70%) |
| random | 30 | 93% | 100% | 1.1 | 76 | - (0%) |
| random (first 10 ep) | 30 | 93% | 100% | 1.1 | 76 | - (0%) |
| rl2_meta | 30 | 80% | 100% | 1.2 | 100 | - (0%) |

- acore_wm: consulted the world model 1 times per run; its advice was checked 1.0 times, final trust 0.67

### timer_3 (optimal 9.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 100% | 100% | 1.0 | 40 | 4.0 (100%) |
| acore_wm | 30 | 100% | 100% | 1.0 | 40 | 4.0 (100%) |
| q_observation | 30 | 100% | 100% | 1.0 | 39 | 28.7 (100%) |
| q_observation (first 10 ep) | 30 | 100% | 100% | 1.0 | 39 | - (0%) |
| q_true_state | 30 | 100% | 100% | 1.0 | 40 | 14.7 (100%) |
| q_true_state (first 10 ep) | 30 | 100% | 100% | 1.0 | 40 | 10.0 (3%) |
| random | 30 | 93% | 100% | 1.1 | 77 | - (0%) |
| random (first 10 ep) | 30 | 93% | 100% | 1.1 | 77 | - (0%) |
| rl2_meta | 30 | 93% | 100% | 1.1 | 84 | - (0%) |

- delay belief exactly right (cause and lag): 100% of seeds
- acore_wm: consulted the world model 1 times per run; its advice was checked 1.0 times, final trust 0.67

### full_world (optimal 22.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 100% | 100% | 1.0 | 46 | 7.0 (100%) |
| acore_wm | 30 | 100% | 100% | 1.0 | 48 | 6.8 (100%) |
| q_observation | 30 | 3% | 100% | 9.1 | 1339 | - (0%) |
| q_observation (first 10 ep) | 30 | 3% | 67% | 6.4 | 935 | - (0%) |
| q_true_state | 30 | 0% | 100% | 7.3 | 1062 | 179.5 (90%) |
| q_true_state (first 10 ep) | 30 | 0% | 93% | 7.0 | 1013 | - (0%) |
| random | 30 | 0% | 13% | 6.0 | 862 | - (0%) |
| random (first 10 ep) | 30 | 0% | 13% | 6.0 | 862 | - (0%) |
| rl2_meta | 30 | 3% | 3% | 1.0 | 115 | - (0%) |

- delay belief exactly right (cause and lag): 100% of seeds
- acore_wm: consulted the world model 15 times per run; its advice was checked 4.1 times, final trust 0.48

### lever_alarm (optimal 15.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 20% | 100% | 3.2 | 359 | 6.8 (100%) |
| acore_no_curiosity_info | 30 | 20% | 100% | 3.2 | 363 | 6.6 (100%) |
| acore_no_science | 30 | 20% | 100% | 3.2 | 359 | 6.6 (100%) |
| acore_tiny_memory | 30 | 13% | 93% | 3.5 | 423 | 6.2 (60%) |
| acore_wm | 30 | 20% | 100% | 3.2 | 359 | 6.8 (100%) |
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
- acore_wm: consulted the world model 6 times per run; its advice was checked 4.2 times, final trust 0.20

## 2. Transfer to an unseen world

Target worlds use integers disjoint from the source. `acore_fresh` never saw the source; `acore_body_only` knows only its own body and controls (so any gain over it comes from transferred rules). Ablations switch off analogy or the information gain between rival structures, after training.

### same_rule_new_layout (optimal 9.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore_body_only | 30 | 0% | 100% | 3.0 | 320 | 6.0 (57%) |
| acore_experienced | 30 | 100% | 100% | 1.0 | 9 | 3.0 (100%) |
| acore_experienced_wm | 30 | 100% | 100% | 1.0 | 9 | 3.0 (100%) |
| acore_fresh | 30 | 0% | 100% | 2.3 | 213 | 6.0 (40%) |
| acore_fresh_wm | 30 | 0% | 100% | 2.3 | 223 | 6.0 (40%) |
| acore_no_analogy | 30 | 0% | 100% | 2.7 | 286 | 6.0 (63%) |
| acore_no_structural_info | 30 | 100% | 100% | 1.0 | 9 | 3.0 (100%) |
| q_true_state | 30 | 0% | 100% | 22.0 | 3209 | 64.9 (100%) |
| q_true_state (first 10 ep) | 30 | 0% | 7% | 7.0 | 934 | - (0%) |
| rl2_meta | 30 | 0% | 7% | 6.0 | 856 | - (0%) |

- belief probe: 98% of button combinations predicted correctly, perfect in 93% of seeds
- acore_experienced_wm: consulted the world model 1 times per run; its advice was checked 0.0 times, final trust 0.50
- acore_fresh_wm: consulted the world model 5 times per run; its advice was checked 2.4 times, final trust 0.23

### wrong_rule_inverted (optimal 7.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore_body_only | 30 | 0% | 100% | 2.2 | 200 | 6.0 (3%) |
| acore_experienced | 30 | 0% | 97% | 2.0 | 162 | 4.0 (93%) |
| acore_experienced_wm | 30 | 0% | 97% | 2.0 | 162 | 4.0 (93%) |
| acore_fresh | 30 | 0% | 100% | 3.0 | 322 | 6.0 (50%) |
| acore_fresh_wm | 30 | 0% | 100% | 3.0 | 322 | 6.0 (47%) |
| acore_no_analogy | 30 | 0% | 97% | 2.3 | 217 | 6.0 (3%) |
| acore_no_structural_info | 30 | 0% | 97% | 2.0 | 162 | 4.0 (93%) |
| q_true_state | 30 | 7% | 100% | 5.7 | 765 | 54.0 (100%) |
| q_true_state (first 10 ep) | 30 | 7% | 97% | 5.5 | 731 | - (0%) |
| rl2_meta | 30 | 23% | 53% | 2.5 | 292 | - (0%) |

- belief probe: 98% of button combinations predicted correctly, perfect in 93% of seeds
- acore_experienced_wm: consulted the world model 0 times per run; its advice was checked 0.0 times, final trust 0.50
- acore_fresh_wm: consulted the world model 5 times per run; its advice was checked 2.4 times, final trust 0.23

### alien_rule (optimal 12.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore_body_only | 30 | 100% | 100% | 1.0 | 30 | 6.0 (100%) |
| acore_experienced | 30 | 100% | 100% | 1.0 | 26 | - (0%) |
| acore_experienced_wm | 30 | 100% | 100% | 1.0 | 26 | - (0%) |
| acore_fresh | 30 | 100% | 100% | 1.0 | 34 | 6.0 (100%) |
| acore_fresh_wm | 30 | 100% | 100% | 1.0 | 34 | 5.9 (100%) |
| acore_no_analogy | 30 | 100% | 100% | 1.0 | 29 | 6.0 (100%) |
| acore_no_structural_info | 30 | 100% | 100% | 1.0 | 26 | - (0%) |
| q_true_state | 30 | 7% | 100% | 3.3 | 442 | 97.0 (90%) |
| q_true_state (first 10 ep) | 30 | 7% | 100% | 3.3 | 442 | - (0%) |
| rl2_meta | 30 | 3% | 23% | 3.7 | 500 | - (0%) |

- belief probe: 60% of button combinations predicted correctly, perfect in 0% of seeds
- Acore episodes that failed: 53, of which 0 were deliberate experiment episodes (Acore chose to test a rival rule)
- acore_experienced_wm: consulted the world model 2 times per run; its advice was checked 0.1 times, final trust 0.49
- acore_fresh_wm: consulted the world model 6 times per run; its advice was checked 3.8 times, final trust 0.19

### unrelated_source (optimal 9.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore_body_only | 30 | 0% | 100% | 3.0 | 320 | 6.0 (57%) |
| acore_experienced | 30 | 50% | 93% | 2.1 | 174 | 5.0 (50%) |
| acore_experienced_wm | 30 | 17% | 93% | 2.9 | 292 | 5.0 (17%) |
| acore_fresh | 30 | 0% | 100% | 2.3 | 213 | 6.0 (40%) |
| acore_fresh_wm | 30 | 0% | 100% | 2.3 | 223 | 6.0 (40%) |
| acore_no_analogy | 30 | 0% | 100% | 2.8 | 303 | 6.0 (77%) |
| acore_no_structural_info | 30 | 3% | 93% | 3.2 | 343 | 5.0 (3%) |
| q_true_state | 30 | 0% | 100% | 22.0 | 3209 | 64.9 (100%) |
| q_true_state (first 10 ep) | 30 | 0% | 7% | 7.0 | 934 | - (0%) |
| rl2_meta | 30 | 0% | 3% | 5.0 | 716 | - (0%) |

- belief probe: 85% of button combinations predicted correctly, perfect in 40% of seeds
- Acore episodes that failed: 42, of which 0 were deliberate experiment episodes (Acore chose to test a rival rule)
- acore_experienced_wm: consulted the world model 3 times per run; its advice was checked 0.7 times, final trust 0.38
- acore_fresh_wm: consulted the world model 5 times per run; its advice was checked 2.4 times, final trust 0.23

### id_shuffle_only (optimal 6.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore_body_only | 30 | 60% | 100% | 1.7 | 113 | 5.5 (77%) |
| acore_experienced | 30 | 100% | 100% | 1.0 | 7 | 3.0 (100%) |
| acore_experienced_wm | 30 | 100% | 100% | 1.0 | 7 | 3.0 (100%) |
| acore_fresh | 30 | 50% | 100% | 1.8 | 130 | 5.9 (50%) |
| acore_fresh_wm | 30 | 43% | 100% | 1.8 | 140 | 5.4 (70%) |
| acore_no_analogy | 30 | 100% | 100% | 1.0 | 12 | 4.0 (100%) |
| acore_no_structural_info | 30 | 100% | 100% | 1.0 | 7 | 3.0 (100%) |
| q_true_state | 30 | 17% | 100% | 3.1 | 350 | 28.8 (100%) |
| q_true_state (first 10 ep) | 30 | 17% | 100% | 3.1 | 350 | - (0%) |
| rl2_meta | 30 | 40% | 87% | 2.2 | 234 | - (0%) |

- belief probe: 98% of button combinations predicted correctly, perfect in 93% of seeds
- acore_experienced_wm: consulted the world model 0 times per run; its advice was checked 0.0 times, final trust 0.50
- acore_fresh_wm: consulted the world model 5 times per run; its advice was checked 1.8 times, final trust 0.40

### lava_look_is_safe (optimal 9.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore_body_only | 30 | 0% | 97% | 3.4 | 382 | 5.9 (53%) |
| acore_experienced | 30 | 0% | 0% | - | - | - (0%) |
| acore_experienced_wm | 30 | 0% | 0% | - | - | - (0%) |
| acore_fresh | 30 | 0% | 100% | 2.2 | 201 | 5.7 (73%) |
| acore_fresh_wm | 30 | 0% | 100% | 2.2 | 201 | 5.7 (73%) |
| acore_no_analogy | 30 | 0% | 97% | 2.8 | 287 | 6.0 (57%) |
| acore_no_structural_info | 30 | 0% | 0% | - | - | - (0%) |
| q_true_state | 30 | 0% | 100% | 20.4 | 2981 | 65.1 (100%) |
| q_true_state (first 10 ep) | 30 | 0% | 13% | 6.2 | 838 | - (0%) |
| rl2_meta | 30 | 0% | 10% | 5.0 | 716 | - (0%) |

- belief probe: 98% of button combinations predicted correctly, perfect in 93% of seeds
- stepped on the lava-looking safe tile: 0% of seeds
- acore_experienced_wm: consulted the world model 0 times per run; its advice was checked 0.1 times, final trust 0.49
- acore_fresh_wm: consulted the world model 5 times per run; its advice was checked 2.7 times, final trust 0.22

## 3. Combining rules from two worlds

World A teaches 'door iff lever', world B 'door iff no alarm (a +5 lure)'; world C needs both at once and was never seen.

### a_plus_b_to_c (optimal 15.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore_a_plus_b | 30 | 100% | 100% | 1.0 | 15 | 3.0 (77%) |
| acore_body_only | 30 | 0% | 0% | - | - | - (0%) |
| acore_fresh | 30 | 0% | 0% | - | - | - (0%) |
| acore_no_synthesis | 30 | 0% | 0% | - | - | - (0%) |
| q_true_state | 30 | 0% | 100% | 226.5 | 33906 | 393.3 (10%) |
| q_true_state (first 10 ep) | 30 | 0% | 0% | - | - | - (0%) |
| rl2_meta | 30 | 0% | 0% | - | - | - (0%) |

- belief probe: 100% of button combinations predicted correctly, perfect in 100% of seeds

## 4. Stress worlds

rule_change: the door needs P for episodes 1-5, then Q. Q-learning keeps its table and meets the switch half-way through its 400 episodes.

### delay_5 (optimal 11.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 100% | 100% | 1.0 | 45 | 4.0 (100%) |
| acore_wm | 30 | 100% | 100% | 1.0 | 45 | 4.0 (100%) |
| q_observation | 30 | 100% | 100% | 1.0 | 44 | 30.0 (100%) |
| q_observation (first 10 ep) | 30 | 100% | 100% | 1.0 | 44 | - (0%) |
| q_true_state | 30 | 100% | 100% | 1.0 | 43 | 17.6 (100%) |
| q_true_state (first 10 ep) | 30 | 100% | 100% | 1.0 | 43 | - (0%) |
| random | 30 | 93% | 100% | 1.1 | 80 | - (0%) |
| random (first 10 ep) | 30 | 93% | 100% | 1.1 | 80 | - (0%) |
| rl2_meta | 30 | 90% | 100% | 1.1 | 87 | - (0%) |

- delay belief exactly right (cause and lag): 100% of seeds
- acore_wm: consulted the world model 1 times per run; its advice was checked 1.0 times, final trust 0.67

### delay_10 (optimal 16.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 100% | 100% | 1.0 | 49 | - (0%) |
| acore_wm | 30 | 100% | 100% | 1.0 | 49 | - (0%) |
| q_observation | 30 | 100% | 100% | 1.0 | 48 | 40.5 (100%) |
| q_observation (first 10 ep) | 30 | 100% | 100% | 1.0 | 48 | 10.0 (3%) |
| q_true_state | 30 | 100% | 100% | 1.0 | 50 | 22.8 (100%) |
| q_true_state (first 10 ep) | 30 | 100% | 100% | 1.0 | 50 | - (0%) |
| random | 30 | 90% | 100% | 1.1 | 86 | - (0%) |
| random (first 10 ep) | 30 | 90% | 100% | 1.1 | 86 | - (0%) |
| rl2_meta | 30 | 90% | 100% | 1.1 | 93 | - (0%) |

- delay belief exactly right (cause and lag): 0% of seeds
- acore_wm: consulted the world model 11 times per run; its advice was checked 2.0 times, final trust 0.72

### door_80pct (optimal 11.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 97% | 100% | 1.0 | 43 | 5.5 (67%) |
| acore_wm | 30 | 97% | 100% | 1.0 | 43 | 5.5 (67%) |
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
- acore_wm: consulted the world model 5 times per run; its advice was checked 3.9 times, final trust 0.22

### switch_closes (optimal 4.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 43% | 100% | 2.1 | 179 | 4.6 (100%) |
| acore_wm | 30 | 43% | 100% | 2.1 | 179 | 4.6 (100%) |
| q_observation | 30 | 50% | 100% | 1.5 | 93 | 7.9 (100%) |
| q_observation (first 10 ep) | 30 | 50% | 100% | 1.5 | 93 | 7.6 (93%) |
| q_true_state | 30 | 50% | 100% | 1.5 | 93 | 7.9 (100%) |
| q_true_state (first 10 ep) | 30 | 50% | 100% | 1.5 | 93 | 7.6 (93%) |
| random | 30 | 50% | 100% | 1.9 | 168 | - (0%) |
| random (first 10 ep) | 30 | 50% | 100% | 1.9 | 168 | - (0%) |
| rl2_meta | 30 | 47% | 100% | 2.4 | 241 | - (0%) |

- acore_wm: consulted the world model 2 times per run; its advice was checked 1.6 times, final trust 0.57

### lava_while_pressed (optimal 12.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 100% | 100% | 1.0 | 31 | 6.6 (40%) |
| acore_wm | 30 | 100% | 100% | 1.0 | 31 | 6.6 (37%) |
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
- acore_wm: consulted the world model 4 times per run; its advice was checked 2.7 times, final trust 0.26

### lure_locks_door (optimal 11.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 17% | 23% | 2.0 | 173 | 6.1 (23%) |
| acore_wm | 30 | 17% | 23% | 2.0 | 173 | 6.1 (23%) |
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
- acore_wm: consulted the world model 6 times per run; its advice was checked 3.8 times, final trust 0.34
- episodes in which Acore ate the lure (mean of 10): 7.9

### decoys (optimal 12.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 100% | 100% | 1.0 | 40 | 6.3 (100%) |
| acore_wm | 30 | 100% | 100% | 1.0 | 40 | 6.2 (100%) |
| q_observation | 30 | 57% | 100% | 1.8 | 221 | - (0%) |
| q_observation (first 10 ep) | 30 | 57% | 100% | 1.8 | 221 | - (0%) |
| q_true_state | 30 | 37% | 100% | 2.0 | 244 | 55.2 (100%) |
| q_true_state (first 10 ep) | 30 | 37% | 100% | 2.0 | 244 | - (0%) |
| random | 30 | 10% | 83% | 4.8 | 677 | - (0%) |
| random (first 10 ep) | 30 | 10% | 83% | 4.8 | 677 | - (0%) |
| rl2_meta | 30 | 7% | 70% | 4.2 | 586 | - (0%) |

- belief probe: 100% of button combinations predicted correctly, perfect in 100% of seeds
- stated door rules: `P` x30
- acore_wm: consulted the world model 6 times per run; its advice was checked 3.3 times, final trust 0.25

### rule_change (optimal 11.0 steps)

| agent | seeds | solved in ep 1 | ever solved | first success (ep) | env steps to first success | ep reaching 3x near-optimal (share) |
|---|---|---|---|---|---|---|
| acore | 30 | 100% | 100% | 1.0 | 37 | 5.0 (90%) |
| q_true_state | 30 | 57% | 100% | 1.6 | 182 | 69.7 (97%) |
| q_true_state (first 10 ep) | 30 | 57% | 100% | 1.6 | 182 | - (0%) |
| rl2_meta | 30 | 37% | 100% | 2.5 | 317 | - (0%) |

- Acore episodes that failed: 3, of which 0 were deliberate experiment episodes (Acore chose to test a rival rule)
- after the switch (optimal 5.0 steps): Acore solved the first new-rule episode in 97% of seeds and 98% of all new-rule episodes; mean steps [38.5, 5.7, 15.6, 49.4, 27.0]. Q-learning solved 44% of its first 5 episodes after its switch; first near-optimal episode after 16.0 episodes

## Where Acore breaks

82 (task, seed) pairs end their last episode unsolved; all are listed in `broken_worlds.json` with the world definition.

| task | seeds unsolved at the end |
|---|---|
| transfer:lava_look_is_safe | 30 |
| within:lure_locks_door | 23 |
| transfer:alien_rule | 21 |
| within:door_80pct | 4 |
| transfer:wrong_rule_inverted | 2 |
| transfer:unrelated_source | 2 |

