# DECOMPOSITION — the task in named parts, before any code

Replace this whole template with your own text. Delete the line above (the `STUDENT: replace`
marker) once you have, and delete these instructions and the guiding questions too. Keep the
numbered headings. Which dimension each section is graded against is in the README.

**Commit this file to your fork before you touch the notebook.** The commit order is part of the
evidence: this document is meant to be written *before* any code, from the task as the README states it.
(The GitHub web editor is enough: open this file in your fork, edit, commit.)

**The task you are decomposing:** *Given the shop, obtain an ordering policy by each of three routes
(order-up-to sweep, value iteration, Q-learning), score all three by one rule, see what changes when one
condition of the shop changes, and recommend one route in writing.*

The guiding questions are prompts, not a form. Write in your own words; a table is fine where it is clearer.

## 1. The subproblems

(Dimension: Subproblem Identification and Boundaries.)

Subproblem 1 - Shop and scoring rule:

Fixes the shop: states (stock 0..10), actions (order 0..10 − stock), the day's reward, the demand distribution, start stock 5, optional delivery fee K. Exposes it in the two forms the routes need: a simulator (one day at a time) and the exact model (P, R). Also fixes the one scoring rule: a policy's exact expected discounted return from stock 5 in an endless shop, γ = 0.95, and regret = optimum − score.

Subproblem 2 - Route A: order-up-to sweep:

Uses only the simulator. Simulates every level S = 0..10, picks the S with the best mean simulated return, returns "order up to S".

Subproblem 3 - Route B: value iteration:

Uses only the model (P, R), no days. Repeats the Bellman optimality backup until V stops moving, returns the greedy policy. My part: the backup V → Q.

Subproblem 4 - 	Route C: Q-learning:

Uses only days of experience. Chooses orders ε-greedily, updates one Q(s, a) per day, returns the greedy policy of the final Q. My part: the choice and the update.

Subproblem 5 - Comparison and recommendation:

Runs S2–S4 under identical conditions and interprets the result, in four stages: (a) the lecture shop, same γ, same scoring rule, same ten seeds; (b) the same with one condition changed, a delivery fee K > 0; (c) the sweep and Q-learning given the same number of days (1,000 … 100,000); (d) all numbers written to results.json

Completeness and no overlap. A reader can check the set against the task sentence: "the shop" and "score by one rule" = S1; "obtain a policy by each route" = S2, S3, S4; "see what changes when one condition changes" and "recommend in writing" = S5. Each piece of the task maps to exactly one subproblem, and each subproblem owns one thing: only S1 defines the shop and judges a policy, only S2–S4 produce policies, only S5 decides what is run under which conditions and what it means. No route scores itself, and S5 never changes a route: it only calls it.

## Why not fewer?

The three routes stay three subproblems. Merged into one "learner", the difference in what each route may know (simulator vs model vs experience) would be hidden inside one box, and that difference is exactly what the comparison is about.
S1 stays apart from the routes, because the scoring rule must be the same for every route; if a route carried its own evaluation, nothing would guarantee the scores are comparable.
S5 stays apart from the routes, because the conditions (seeds, fee, budget of days) must be set in one place for all of them.

So five is the smallest set that keeps "who produces a policy", "who judges it" and "who sets the conditions" in different hands. Shop and scoring are in one subproblem because both are the same kind of thing: the fixed ground that no route may change. The four stages of S5 are one subproblem because (b) and (c) rerun (a) with one input changed, and (d) only reads the tables of (a)–(c).

## 2. Inputs, outputs and data flow

(Dimension: Specification of Inputs, Outputs and Data Flow.)

Subproblem 1 - Shop and scoring rule: 

Inputs: the shop's parameters capacity, price, unit_cost, holding_cost, shortage_cost, start_stock and horizon (ints), demand_probs (tuple of floats), the delivery fee order_fixed_cost K (int), and the discount factor γ (float).

Outputs: a simulator InventoryEnv (reset(seed) gives the starting stock; step(order) gives next_stock, reward, terminated, truncated); the model p_next of shape (m, n, n) and reward of shape (n, m); the legality mask of shape (n, m), bool; and the scoring function, which turns a policy of shape (n, m) into a score (float, tenge).

Subproblem 2 - Route A: order-up-to sweep:  

Inputs: the simulator, γ, the number of episodes per level, a seed.  

Outputs: the best level S (int), its policy of shape (n, m), and the days used = 11 × episodes × 100.

Subproblem 3 - Route B: value iteration:  

Inputs: p_next, reward, mask, γ and the stopping tolerance.  

Outputs: the values V of shape (n,), Q of shape (n, m), the greedy policy of shape (n, m), the number of sweeps, and the backups = sweeps × legal pairs. Days used = 0.

Subproblem 4 - Route C: Q-learning:  

Inputs: the simulator, mask, γ, the number of days N, a seed, the step size α (decaying) and the exploration rate ε.  

Outputs: Q of shape (n, m) with −∞ on orders that do not fit, the greedy policy of shape (n, m), days used = N and backups = N.

Subproblem 5 - Comparison and recommendation:  

Inputs: Subproblem 1 for each shop, Subproblems 2-4, the ten seeds (ints), the fee K and the list of day budgets.  

Outputs: for every route and seed, the score, regret, days, backups and seconds; summary tables (mean, sd, min and max of regret) for K = 0 and for the chosen K; for every budget, the regret of Q-learning (mean, sd, max) and of the sweep (mean, max); results.json; and the written recommendation.


## Data flow (in the order it is run)

S1 builds the shop for K = 0.
S1 → S3: (p_next, reward, mask) → value iteration → policy*. S1's scoring rule scores it: this is the optimum.
S1 → S2: simulator → sweep policy; S1 → S4: simulator → Q-learning policy; both for each of the ten seeds.
All policies → S1's scoring rule → scores → regret against the optimum from step 2 → S5(a) table.
S5(b): S1 rebuilds the shop with K > 0, and steps 2–4 run again unchanged.
S5(c): S2 and S4 rerun on the fee shop at each day budget, regret against the same optimum.
S5(d): tables (a)–(c) → results.json → JUSTIFICATION.md.

The only thing that flows into a route is its allowed knowledge; the only thing that flows out is a policy plus its cost. The optimum flows from S3 back through S1's scoring rule into every regret, which is why S3 must be checked first.

Contracts and failure behaviour (enough to implement one subproblem without the others):

S3 backup: given V of shape (n,), return Q (n, m) with Q[s, a] = R[s, a] + γ Σ_{s'} P[a, s, s'] V[s']. Values on illegal orders are ignored. If Q has the wrong shape or a non-finite value on a legal order, the driver stops with an error. If V still moves by more than the tolerance after the sweep limit, it stops with an error rather than return an unconverged "optimum". Correctness is tested before use: V = 0 must give Q = R; constant V = c must give R + γc (rows of P sum to 1); a lumpy V must match the average over demand computed directly from the day's rules.
S4 choice: given Q, state, ε, mask, rng, return an order that fits: with probability ε uniform over the legal orders, otherwise the legal order with the largest Q. It must never return an illegal order (the simulator rejects it with an error).
S4 update: change only Q[s, a], in place, by α·(r + γ·max over legal a' of Q[s', a'] − Q[s, a]). The maximum must skip the −∞ entries of illegal orders. On the last day of a 100-day episode the update still looks ahead (calendar cut = truncation, not termination).
S1 scoring: must accept any valid policy table; a policy that puts weight on an order that does not fit is rejected when the table is built, so no route can be scored on an illegal policy.
S5: if a route raises an error, the comparison is not reported for that shop; a route is never silently dropped from a table. The recommendation may quote only numbers the notebook printed.


## 3. Constraints, assumptions and the reason for the split

(Dimension: Constraints, Assumptions and Justification of the Split.)

Constraints, by subproblem.

S2 may use only the simulator; S3 may use only P and R and no days; S4 may use only observed days and never P or R. This is what makes them three different routes, so it must not leak.
S1's scoring rule must be identical for every route and every shop: exact, noise-free, endless shop, γ = 0.95, start stock 5.
S5 must hold the shop, γ, the scoring rule and the seeds identical; only the route may differ. The days each route uses are not equal in S5(a) and (b) (value iteration uses none), which is why S5(c) adds an equal-days comparison. S5(b) changes exactly one condition, the fee K.
Practical: numpy only, the whole run should take minutes, not hours.

Assumptions, and where each matters.

Assumption 1 - Demand is independent from day to day and comes from a fixed, known distribution:

Matters for Subproblem 1; for Subproblem 3, because P is only correct if this holds; and for Subproblem 4, because old days stay informative only if demand does not change.

Assumption 2 - Zero lead time: an order arrives before the day's demand, so the stock alone is a Markov state:

Matters for Subproblems 1, 3 and 4. With a delivery delay the state would also have to include the units on the road.

Assumption 3 - Unmet demand is lost, not backlogged:

Matters for Subproblem 1 (how the day's reward and the next stock are computed).

Assumption 4 - γ = 0.95 and an endless shop describe the manager's goal:

Matters for the scoring rule in Subproblem 1, and so for what "optimal" means in Subproblem 3.

Assumption 5 - Ten seeds are enough to see the spread of a route that uses randomness:

Matters for Subproblem 5.

Assumption 6 - The supplied Q-learning settings (α decaying from 0.5, half-life 50, ε = 0.2) are reasonable:

Matters for Subproblem 4 and for the budget comparison in Subproblem 5(c).

Assumption 7 - Days from the simulator are free, while in a real shop each one is a real day:

Matters for Subproblem 5(c) and (d), where the budget of days is weighed.

## Why this split? 

It separates producing a policy (S2–S4) from the fixed ground that judges it (S1) and from the experiment and its reading (S5). That gives three things the task needs: (1) a fair comparison, because one judge scores everyone; (2) a reference line, because the exactly optimal value-iteration policy is scored by the same judge, so every other route can be read as a regret; (3) reuse, because the condition change only rebuilds the shop in S1 and reruns S5(a), without touching any route.

Alternative split considered and rejected: one pipeline per route ("value iteration: build, run, evaluate, report"; "Q-learning: build, run, evaluate, report"; "sweep: …"). It looks natural because each route is self-contained, but each pipeline would carry its own evaluation. The sweep would judge itself by its noisy simulated return, Q-learning by its own Q values, value iteration by its V. Those three numbers are not comparable, so the comparison would be unfair by construction, and the condition change would have to be repeated in three places.

The assumption that would hurt most if wrong: that the transition table P is known and correct (demand is stationary and its distribution is known). Value iteration is the reference for "optimal" in the whole comparison. If the real demand differs from demand_probs, value iteration is optimal for the wrong shop, every regret is measured against the wrong line, and the recommendation could flip towards the routes that learn from experience.
