# JUSTIFICATION — which route, and why


## 1. What was held identical

(Dimension: Correct Application of the Candidate Strategies.)

I wrote three functions: bellman_backup (value iteration's one-step lookahead Q(s, a) = R(s, a) + γ Σ P(s'|s, a) V(s'), as one matrix product), epsilon_greedy (random legal order with probability ε, otherwise the best legal order) and q_update (one Q-learning step towards r + γ max over legal a' of Q(s', a')). The shop, the model (P, R), the drivers, the sweep, the scoring rule and the comparison harness were supplied. I chose K = 100. check_bellman_backup passed all three tests: V = 0 gives Q = R; constant V = 1000 gives R + γ·1000 (so I discount and sum over the next state); a lumpy V matches the average over demand computed directly from the day's rules. check_q_learning passed: ε = 0 picks the best legal order; ε = 1 never picks an illegal order and spreads over the legal ones; ε = 0.2 picks the greedy order about 80–93 % of the time; one update gives exactly 18.7 on the hand-computed example and touches no other entry. What they do not test: whether value iteration converges to the right policy (only one backup is checked), whether Q-learning actually learns a good policy over many days, or the truncation rule at the end of an episode (that is in the supplied driver). The end-to-end evidence for those is that my value iteration reproduces the best order-up-to level 4 on the lecture shop (8,460.2 tenge, the best row of the Part 1 table), and that the Q-learning run on seed 0 reached the same policy.
  
Held identical:

In Parts 3 and 4b all three routes ran through compare_strategies with the same ShopParams, the same GAMMA = 0.95, the same score_policy and the same SEEDS = (0..9); the regret of every route is measured against the same optimum (value iteration's score on that shop).

Not identical:

The amount of experience. Value iteration used 0 days (it reads the table), the sweep 33,000 simulated days, Q-learning 100,000 days. Part 4c removes that difference for the two sample-based routes by giving them the same budget of days (the sweep needs at least 2,200 days, so at 1,000 it used more than Q-learning).

## 2. Why each route behaves as it does

(Dimension: Grounding in Computational Principles.)

Value iteration: 

The Bellman optimality operator is a γ-contraction. Each sweep shrinks the largest error in V by at least a factor γ = 0.95, so V converges geometrically to the unique fixed point V*, and the greedy policy of V* is optimal. Expected: convergence in a few hundred sweeps, no randomness, an exactly optimal policy. Observed: 386 sweeps (25,476 backups on the lecture shop, 25,146 on the fee shop), 0 days of experience, 0.025 s, and by construction no other route scored above it. Because it optimises over all policies, it found the different shape of the optimum in the fee shop: "order up to 5 when stock <= 2". Where it stops applying: when P and R are not known, or are wrong (e.g. demand changes over time), it is exactly optimal for the wrong shop; when the state space is too large to tabulate (many products, delivery delays that add units on the road to the state), a sweep over the table is no longer affordable.

Order-up-to sweep: 

Monte Carlo search inside a restricted policy class. It estimates each of 11 levels by simulation and keeps the best, so it can never do better than the best order-up-to rule. Expected: on the lecture shop with no fixed cost the best order-up-to rule is already optimal (base-stock policies are optimal for this kind of problem), so the sweep should match value iteration; with a fixed cost per delivery the optimum orders less often and in bigger batches (an (s, S) rule with a gap between the reorder point s and the level S), which an order-up-to rule cannot express. Observed: on the lecture shop regret 0.0 on all ten seeds (picked level 4 every time); on the fee shop regret 352.1 on all ten seeds, i.e. it finds the best rule in its class, and the loss is the class itself. Part 4c confirms that this loss is structural: from 27 episodes upward the sweep's regret is 352.1 on every seed and does not fall with more days. With few episodes noise adds a second error: at 2–9 episodes some seeds picked a worse level (mean 370.9, worst 540.3). Where it stops applying: whenever the optimal policy is outside the class (here: any delivery fee), and when levels are so close that the simulation noise picks the wrong one.

Q-learning: 

stochastic approximation of the Bellman optimality equation. Each day it moves one entry of Q towards a sampled target. It converges to Q* if every legal (s, a) pair keeps being tried (ε-greedy with ε = 0.2 ensures that) and the step sizes shrink slowly enough (Σ α = ∞, Σ α² < ∞; the harmonic-like decay α / (1 + n / 50) satisfies both). Expected: no model needed, but many days, and a result that depends on the seed, because the targets are noisy and rarely visited pairs (high stock, large orders) get few updates. Observed: lecture shop, 100,000 days: mean regret 39.2 tenge, score sd 41.5, and the best seeds hit the optimum exactly (score max 8,460.2 = optimum). Fee shop: mean regret 81.8, sd 86.7, max regret 296.0 — the fee makes rewards on order days and no-order days very different, so the targets are noisier and the spread doubles. Part 4c shows the cost in days: mean regret 844.1 at 1,000 days, 330.4 at 3,000, 136.0 at 10,000, 81.1 at 30,000, 81.8 at 100,000. The flat end (30,000 → 100,000) is what a finite budget with a decaying step looks like: convergence is only asymptotic, and the rare pairs are still not settled. Where it stops applying: when each day is a real day (100,000 days ≈ 274 years), when demand drifts faster than it learns, and when the state space is too large for a table.


## 3. What was measured

(Dimension: Empirical Evidence for the Choice.)

Conditions as stated at the top; reproducible by running lab07_three_routes.ipynb top to bottom with FIXED_COST = 100.

Lecture shop (K = 0), Part 3. Optimum 8,460.2 tenge.

Sweep: regret 0.0 (sd 0.0), 33,000 days, 0.68 s per run.
Value iteration: regret 0.0, 0 days, 25,476 backups, 0.025 s.
Q-learning: regret 39.2 mean (score sd 41.5, min 8,341.5, max 8,460.2), 100,000 days, 4.39 s per run.

Fee shop (K = 100), Part 4b. Optimum 7,123.3 tenge.

Sweep: regret 352.1 on every seed (sd 0.0), 33,000 days, 0.62 s.
Value iteration: regret 0.0, 0 days, 25,146 backups, 0.016 s.
Q-learning: regret 81.8 mean (score sd 86.7, min 6,827.3, max 7,123.3), 100,000 days, 4.94 s.

Same days, fee shop, Part 4c (regret, ten seeds).

days	Q-learning mean / sd / max	sweep (days used) mean / max
1,000	844.1 / 339.8 / 1,330.3	(2,200) 370.9 / 540.3
3,000	330.4 / 286.2 / 905.5	(2,200) 370.9 / 540.3
10,000	136.0 / 152.5 / 490.8	(9,900) 370.9 / 540.3
30,000	81.1 / 64.5 / 233.2	(29,700) 352.1 / 352.1
100,000	81.8 / 86.7 / 296.0	(99,000) 352.1 / 352.1

Why K = 100. In the fee scan of Part 4a the best order-up-to rule is optimal at K = 0 (regret 0.0) and still close at K = 50 (54.3). At K = 100 its regret jumps to 352.1, about 5 % of the optimum, so 100 is the smallest fee in the scan at which the cheapest route loses clearly, and value iteration's policy changes shape there ("order up to 5 when stock <= 2"). Larger fees (200–400: regret 983.3 to 2,864.5) only make the same loss bigger; at 100 the gap between the routes is still small enough that the spread across seeds matters, which makes the comparison a real test.

Why regret and not the score. The score's level depends on the shop (with a fee it drops by over 1,300 tenge for every route, and with larger fees it could go negative, where percentages mean nothing). Regret is the distance to the best possible policy on that shop, so it is comparable across shops and has a fixed zero.

Why the same seeds. With the same seeds, a difference between two routes is not caused by one of them having drawn luckier demand. The spread across the ten seeds tells how far a single run can be trusted: a difference smaller than that spread is not yet a finding.

## 4. The choice, and what would reverse it

(Dimension: Defence of the Selected Solution.)

Recommendation: value iteration, for a shop manager who knows the demand distribution — or can estimate it from past sales records, which a shop with a till already has — and knows the prices and costs. That manager has the model, so one day of experience is not needed at all: value iteration gives the exact optimum in 0.016 s and 0 days, on both shops.

Against the alternatives, on the fee shop:

vs. the sweep: value iteration is better by 352.1 tenge of discounted return on every seed (about 5 % of the optimum), and the sweep cannot close that gap with more days (352.1 at 29,700 and at 99,000 days), because the optimal (s, S)-shaped policy is outside its class. The sweep also needs a simulator, which in practice means having the same model value iteration uses.
vs. Q-learning: value iteration is better by 81.8 tenge on average and by up to 296.0 on the worst seed, and it needs no days, where Q-learning used 100,000 (≈ 274 years of a real shop) and still did not reach the optimum on most seeds. Accuracy and cost both point the same way.

For a manager with no model, only the days that pass (a new product, no sales history), my measurements say neither sample-based route is good at a realistic budget. At about 3 years (1,000 days) Q-learning is much worse than the sweep (844.1 vs 370.9 mean regret, worst 1,330.3 vs 540.3); it is clearly better only from 10,000 days (136.0 vs 370.9, worst 490.8 vs 540.3), which is about 27 years. For that manager I would use the sweep's simple rule first (safer worst case), record sales, and switch to value iteration once the demand distribution can be estimated.

What would reverse the choice:

The model is unknown or demand drifts over time → value iteration is optimal for the wrong shop; a route that learns from current days (Q-learning) becomes the candidate, if many days or a trusted simulator exist.
No fixed cost per delivery (K = 0) → the sweep is exactly as good (regret 0.0) and its rule is easier to explain to staff; I would choose it for simplicity.
A cheap, faithful simulator with a large budget (≥ 30,000 simulated days) but no table → Q-learning (mean regret 81.1) beats the sweep (352.1) on the fee shop.
A state space too large to tabulate (many products, delivery lead times) → tabular value iteration no longer fits; an approximate method would be needed, and this comparison does not cover it.

## 5. What this comparison cannot settle

(Dimension: Limits and Sensitivity of the Conclusion.)

One shop, one fee. Everything is one synthetic shop with K = 0 and K = 100 (plus the 4a scan for the sweep only). I did not test other demand distributions, capacities or delivery lead times.
Ten seeds. Small for a stochastic route. At 3,000 days Q-learning's mean regret (330.4) is below the sweep's (370.9), but the difference (40.5) is far smaller than Q-learning's sd (286.2), and its worst seed (905.5) is worse than the sweep's (540.3). So "Q-learning beats the sweep from 3,000 days", which the notebook prints, is not a finding; from 10,000 days on the difference is larger than the spread. The 30,000 vs 100,000 comparison (81.1 vs 81.8) is also within the spread: I cannot say whether more days help.
One learner setting. I did not vary α, its half-life or ε; the README warns that a constant step size behaves differently. Q-learning's numbers are for these defaults only. The sweep was run with 30 episodes only in Part 3/4b.
The model is assumed right. Value iteration's "optimum" is optimal for the stated P. I did not test what happens if the manager's estimated demand distribution is wrong, which is the condition most likely to overturn my recommendation.
Timing (seconds per run) was measured once on Colab and is indicative only.

What I would run next: 30–100 seeds for Q-learning in Part 4c to get confidence intervals; a sweep over ε and the step-size half-life; value iteration on a deliberately misestimated P, scored on the true shop, to see how much error in the model it tolerates; and an (s, S) sweep, which would test whether the sweep's loss is only the class. Until then, my claim in section 4 is firm for the comparison of value iteration with the other two (the gaps are larger than any spread), and tentative for the ranking of the sweep against Q-learning at budgets below 10,000 days.

## 6. AI-use declaration

AI tools that were used during this lab work:

ChatGPT - for translating the instruction to Russian.
Claude - to get codes for formulas in the Part 2 and also to define the subproblems in the Justification (.md file). 
