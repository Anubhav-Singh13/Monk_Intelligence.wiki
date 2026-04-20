# Glossary

> Alphabetical. Each entry: plain-English definition · formal definition · first introduced on Day N.
> Updated as pages are written — if a term appears before its day, the page will define it in context.

---

### Anchoring
**Plain:** Your first number poisons all subsequent estimates, even when you know the anchor is arbitrary.
**Formal:** A cognitive heuristic in which an initial piece of information (the anchor) disproportionately influences subsequent judgements under adjustment.
**Introduced:** Day 6

### Arrow's Impossibility Theorem
**Plain:** No ranked-choice voting system can simultaneously satisfy fairness, unanimity, independence of irrelevant alternatives, and non-dictatorship.
**Formal:** For three or more alternatives, no social welfare function satisfying unanimity and independence of irrelevant alternatives is non-dictatorial (Arrow, 1951).
**Introduced:** Day 32

### Availability Heuristic
**Plain:** You judge probability by how easily an example comes to mind — vivid, recent events feel more likely than they are.
**Formal:** A cognitive shortcut in which the judged frequency or probability of an event is proportional to the ease with which instances are retrieved from memory.
**Introduced:** Day 6

### Backward Induction
**Plain:** Solve a sequential game by starting at the last possible move and working backward — each player anticipates the rational response at every node.
**Formal:** A solution procedure for extensive-form games: assign payoffs at terminal nodes, then at each predecessor node assign the payoff of the action that maximises the current player's payoff, iterating backward to the root.
**Introduced:** Day 19

### Bandit Problem (Multi-Armed Bandit)
**Plain:** You have K slot machines with unknown payoff distributions — the problem is which to pull, and how often, to maximise total reward.
**Formal:** A sequential decision problem with K actions (arms), each yielding stochastic rewards drawn from an unknown distribution; the goal is a policy π mapping histories to actions that maximises expected cumulative reward.
**Introduced:** Day 43

### Bayesian Updating
**Plain:** When you see new evidence, multiply your prior belief by how much more likely that evidence is given your hypothesis vs. not — then normalise.
**Formal:** P(H|E) = P(E|H) · P(H) / P(E). The posterior probability of hypothesis H given evidence E equals the likelihood times the prior divided by the marginal probability of the evidence.
**Introduced:** Day 5

### Calibration
**Plain:** A forecaster is well-calibrated if, among all the times they say "70% likely," roughly 70% of those events actually occur.
**Formal:** A probability assessor is calibrated if for all stated probabilities p, the empirical frequency of events in the class {events assigned probability p} converges to p.
**Introduced:** Day 4

### Coalition
**Plain:** A subset of players who agree to cooperate and pool their payoffs.
**Formal:** In a cooperative game (N, v), a coalition is any subset S ⊆ N. The characteristic function v(S) specifies the maximum value coalition S can guarantee itself.
**Introduced:** Day 36

### Commitment Device
**Plain:** A mechanism you voluntarily install today to constrain your future choices — removing the option to defect when temptation strikes.
**Formal:** A pre-commitment is a binding contract or constraint that modifies the game tree faced by a future self, rendering certain actions unavailable or costly.
**Introduced:** Day 58

### Correlated Equilibrium
**Plain:** A mediator sends each player a private recommended action; each player's best response is to follow the recommendation, given that others do too.
**Formal:** A probability distribution σ over action profiles is a correlated equilibrium if, for every player i and every pair of actions (aᵢ, aᵢ'), E[uᵢ(aᵢ, a₋ᵢ) | rec = aᵢ] ≥ E[uᵢ(aᵢ', a₋ᵢ) | rec = aᵢ].
**Introduced:** Day 38

### Decision Tree
**Plain:** A branching diagram that maps all choices and chance events in sequence — solved by folding back from the end.
**Formal:** A rooted directed tree where decision nodes (squares) represent agent choices, chance nodes (circles) represent stochastic outcomes with associated probabilities, and terminal nodes carry payoffs. Solved by backward induction.
**Introduced:** Day 10

### Dominant Strategy
**Plain:** A strategy is dominant if it gives you the best outcome no matter what anyone else does — you play it without needing to predict others.
**Formal:** Strategy sᵢ strictly dominates sᵢ' if uᵢ(sᵢ, s₋ᵢ) > uᵢ(sᵢ', s₋ᵢ) for all s₋ᵢ ∈ S₋ᵢ. A weakly dominant strategy replaces strict inequality with ≥.
**Introduced:** Day 15

### Evolutionary Stable Strategy (ESS)
**Plain:** A strategy is evolutionarily stable if, when adopted by a population, no small group of mutants playing a different strategy can invade and spread.
**Formal:** Strategy s* is an ESS if for all s ≠ s*: u(s*, s*) > u(s, s*), or u(s*, s*) = u(s, s*) and u(s*, s) > u(s, s).
**Introduced:** Day 23

### Expected Utility
**Plain:** The weighted average of the utilities of outcomes, where weights are their probabilities. What rational agents maximise.
**Formal:** EU(L) = Σᵢ pᵢ · u(xᵢ) for a lottery L = {(x₁,p₁), ..., (xₙ,pₙ)}, where u is a von Neumann-Morgenstern utility function.
**Introduced:** Day 3

### Expected Value
**Plain:** The probability-weighted average of all possible monetary outcomes of a gamble.
**Formal:** EV(L) = Σᵢ pᵢ · xᵢ for a lottery L over outcomes {xᵢ} with probabilities {pᵢ}.
**Introduced:** Day 2

### Exploration-Exploitation Tradeoff
**Plain:** At every step, should you use your current best option (exploit) or try something new to gather information (explore)? You cannot fully do both.
**Formal:** In a bandit or MDP, the exploration-exploitation tradeoff is the tension between maximising immediate expected reward (exploiting the current greedy action) and reducing uncertainty (exploring sub-optimal actions to improve future policy performance).
**Introduced:** Day 42

### Extensive Form Game
**Plain:** A game represented as a tree — who moves when, what they know, and what happens at every branch.
**Formal:** An extensive form game specifies: a game tree, a player function assigning each non-terminal node to a player, information sets, a probability distribution over chance moves, and a payoff function over terminal nodes.
**Introduced:** Day 19

### Focal Point (Schelling Point)
**Plain:** When coordination is needed but communication is impossible, players gravitate toward options that are salient, prominent, or "obvious" by shared cultural knowledge.
**Formal:** A focal point is a Nash equilibrium selected in a coordination game by precedent, salience, or cultural convention in the absence of explicit communication.
**Introduced:** Day 24

### Framing Effect
**Plain:** Logically identical choices presented differently produce different decisions — "90% survival rate" and "10% mortality rate" feel different despite being the same.
**Formal:** A violation of description invariance in which preferences over options depend on the way they are described, not only on their objective properties.
**Introduced:** Day 6

### Game
**Plain:** Any situation in which your best action depends on what others choose, and they know that, and you know they know that...
**Formal:** A game in strategic form is a tuple (N, {Sᵢ}, {uᵢ}) where N is a set of players, Sᵢ is player i's strategy space, and uᵢ: S → ℝ is player i's payoff function over strategy profiles.
**Introduced:** Day 14

### Information Set
**Plain:** Everything a player knows at a given point in a sequential game — the set of nodes they cannot distinguish between.
**Formal:** An information set for player i is a set of nodes in the game tree such that the player has the same available actions at every node in the set and cannot distinguish which node they are at.
**Introduced:** Day 27

### Incentive Compatibility
**Plain:** A mechanism is incentive-compatible if every participant's best strategy is to tell the truth (or follow the intended rule) — you cannot gain by gaming it.
**Formal:** A mechanism is incentive-compatible (IC) if for every type profile θ, truthful reporting is a Bayesian Nash equilibrium: uᵢ(θᵢ, θᵢ; θ₋ᵢ) ≥ uᵢ(θᵢ', θᵢ; θ₋ᵢ) for all θᵢ' ≠ θᵢ.
**Introduced:** Day 30

### Loss Aversion
**Plain:** Losing $100 feels roughly twice as bad as gaining $100 feels good — losses loom larger than equivalent gains.
**Formal:** In Prospect Theory, the value function v satisfies v(−x) > −v(x) for x > 0; Kahneman & Tversky estimate the loss aversion coefficient λ ≈ 2.25.
**Introduced:** Day 7

### Markov Decision Process (MDP)
**Plain:** A formal model of sequential decision-making: states of the world, actions available, transition probabilities, and rewards. The framework underlying all of modern RL.
**Formal:** An MDP is a tuple (S, A, P, R, γ) where S is the state space, A the action space, P: S × A × S → [0,1] the transition function, R: S × A → ℝ the reward function, and γ ∈ [0,1) the discount factor.
**Introduced:** Day 44

### Mechanism Design
**Plain:** Designing the rules of a game so that when selfish players follow their own interests, they produce an outcome you want. "Engineering incentives."
**Formal:** A mechanism M = (A, g) specifies an action space A for each agent and an outcome function g: A → X. The designer chooses M to implement a desired social choice function f(θ) as a Bayesian Nash equilibrium.
**Introduced:** Day 30

### Mixed Strategy
**Plain:** A deliberate randomisation over your available actions — rational when your opponent would exploit any predictable pure strategy.
**Formal:** A mixed strategy is a probability distribution σᵢ ∈ Δ(Sᵢ) over player i's pure strategy set Sᵢ. Expected payoff: uᵢ(σ) = Σₛ (Πⱼ σⱼ(sⱼ)) · uᵢ(s).
**Introduced:** Day 18

### Nash Equilibrium
**Plain:** A stable state where no player can improve their outcome by changing their strategy, assuming everyone else holds theirs fixed.
**Formal:** A strategy profile s* = (s₁*, ..., sₙ*) is a Nash equilibrium if for every player i: uᵢ(sᵢ*, s₋ᵢ*) ≥ uᵢ(sᵢ, s₋ᵢ*) for all sᵢ ∈ Sᵢ.
**Introduced:** Day 16

### Nudge
**Plain:** A change to the choice environment that predictably alters behaviour without forbidding options or significantly changing incentives.
**Formal:** A nudge is any aspect of choice architecture that alters people's behaviour in a predictable way without forbidding any options or significantly changing their economic incentives (Thaler & Sunstein, 2008).
**Introduced:** Day 53

### Policy (RL)
**Plain:** An agent's decision rule — a mapping from every situation to an action (or a distribution over actions).
**Formal:** A policy π: S → Δ(A) maps states to distributions over actions. A deterministic policy is a special case π: S → A.
**Introduced:** Day 41

### Price of Anarchy
**Plain:** The ratio of the worst-case social welfare under selfish equilibrium play to the optimal social welfare under a central planner — measures how much efficiency selfishness destroys.
**Formal:** PoA = min_{s ∈ NE} W(s) / max_{s} W(s), where W is the social welfare function and the minimum is over all Nash equilibria.
**Introduced:** Day 39

### Prior / Posterior
**Plain:** Prior = what you believe before seeing evidence. Posterior = what you believe after updating on evidence.
**Formal:** In Bayesian inference, the prior P(H) is the probability assigned to hypothesis H before observing data. The posterior P(H|E) = P(E|H)·P(H)/P(E) is the updated probability after observing evidence E.
**Introduced:** Day 5

### Prisoner's Dilemma
**Plain:** A game where two players each benefit from defecting — regardless of what the other does — but mutual defection leaves both worse off than mutual cooperation.
**Formal:** A symmetric 2×2 game with payoffs T > R > P > S (Temptation, Reward, Punishment, Sucker) satisfying 2R > T + S, where (D,D) is the unique Nash equilibrium despite (C,C) Pareto-dominating it.
**Introduced:** Day 17

### Prospect Theory
**Plain:** People evaluate outcomes as gains or losses relative to a reference point, weight losses more heavily than equivalent gains, and distort probabilities nonlinearly.
**Formal:** V(x, p) = Σᵢ π(pᵢ) · v(xᵢ), where v is an S-shaped value function (concave for gains, convex for losses, steeper for losses) and π is a probability weighting function satisfying π(0)=0, π(1)=1, with overweighting of small probabilities (Kahneman & Tversky, 1979).
**Introduced:** Day 8

### Q-function (Action-Value Function)
**Plain:** The expected total future reward of taking action a in state s, then following policy π forever after.
**Formal:** Qπ(s,a) = E[Σₜ γᵗ Rₜ₊₁ | S₀=s, A₀=a, π]. The optimal Q-function Q*(s,a) = maxπ Qπ(s,a) satisfies the Bellman optimality equation.
**Introduced:** Day 45

### Reward Function (RL)
**Plain:** The signal the agent receives after each action — the designer's specification of what "good" means.
**Formal:** R: S × A × S → ℝ. The agent's objective is to find a policy maximising Gₜ = Σₖ γᵏ Rₜ₊ₖ₊₁.
**Introduced:** Day 41

### Risk Aversion
**Plain:** Preferring a certain outcome to a gamble with the same expected value — the reason most people prefer insurance.
**Formal:** An agent is risk-averse if u is concave: u(E[X]) > E[u(X)] for all non-degenerate lotteries X. Degree of risk aversion is measured by the Arrow-Pratt coefficient −u''(x)/u'(x).
**Introduced:** Day 3

### Screening
**Plain:** A designer who can't observe what "type" someone is offers a menu of contracts designed so each type self-selects into the option intended for them.
**Formal:** A screening mechanism is an incentive-compatible, individually rational direct revelation mechanism (q(θ), t(θ)) where the designer induces each type θ to truthfully reveal their type and self-select the socially appropriate allocation.
**Introduced:** Day 29

### Shapley Value
**Plain:** Each player's fair share of the coalition's total value, defined as their average marginal contribution across all possible orderings of players joining the coalition.
**Formal:** φᵢ(v) = Σ_{S⊆N\{i}} [|S|!(|N|−|S|−1)!/|N|!] · [v(S∪{i}) − v(S)]. The unique value satisfying efficiency, symmetry, null-player, and additivity axioms.
**Introduced:** Day 37

### Signalling
**Plain:** A costly action taken to credibly communicate private information — costly enough that only the high-quality type would bother.
**Formal:** In a signalling game, a sender with type θ chooses signal m(θ) to maximise payoff. A separating equilibrium has m(θ) ≠ m(θ') for θ ≠ θ'; a pooling equilibrium has m(θ) = m(θ') for all θ. Signal credibility requires the single-crossing property.
**Introduced:** Day 28

### Stable Matching
**Plain:** A matching between two groups where no unmatched pair would both prefer to be matched to each other over their current partners.
**Formal:** A matching μ is stable if there is no blocking pair (i, j) such that j ≻ᵢ μ(i) and i ≻ⱼ μ(j). The Gale-Shapley deferred acceptance algorithm produces a stable matching in O(n²) time.
**Introduced:** Day 35

### Sunk Cost Fallacy
**Plain:** Continuing to invest in something because of past irrecoverable costs, rather than future expected value — throwing good money after bad.
**Formal:** A violation of consequentialist decision theory in which agents allow sunk costs (past expenditures that cannot be recovered) to influence forward-looking decisions. Rationally, only marginal future costs and benefits are decision-relevant.
**Introduced:** Day 7

### System 1 / System 2
**Plain:** System 1 is fast, automatic, intuitive. System 2 is slow, deliberate, effortful. Most decisions are made by System 1, even when System 2 should be in charge.
**Formal:** Dual-process theory of cognition (Kahneman, 2011, after Stanovich & West, 2000): Type 1 processes are associative, automatic, and parallel; Type 2 processes are rule-based, controlled, and serial.
**Introduced:** Day 1

### Value of Information (VoI)
**Plain:** The maximum amount you should pay to learn something before making a decision — the difference between your best decision with and without that information.
**Formal:** VoI = E[maxₐ u(a, θ) | learn θ] − maxₐ E[u(a, θ)]. The Expected Value of Perfect Information (EVPI) assumes you learn θ exactly; the Expected Value of Sample Information (EVSI) accounts for imperfect signals.
**Introduced:** Day 9

---

*This glossary is a living document. New terms are added as each day's page is written. If you encounter a term used before its introduction day, flag it as an error.*
