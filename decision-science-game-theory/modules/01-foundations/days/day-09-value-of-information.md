# Day 9 — The Value of Information

> **Today's one idea:** The value of learning something new equals the improvement it creates in your best decision — and this quantity is precisely computable, telling you exactly when to gather more data and when to act now.
> **Reading time:** ~35 min · **Prereqs:** [Day 2](day-02-expected-value.md), [Day 5](day-05-bayesian-updating.md)
> **Primary source for today:** Howard, Ronald A. & Abbas, Ali E. *Foundations of Decision Analysis*. Pearson, 2015. Chapter 7 ("The Value of Information").

---

## The Hook

A junior PM asks: "Should we run a user study before we build this feature?"

A senior PM asks: "What decision would this user study change, and by how much?"

The junior PM is asking a question about process. The senior PM is asking a question about *value* — and it is the only question that matters. Information is not free. User studies, A/B tests, market research, and technical spikes all cost time, money, and opportunity. The only way to decide whether to gather information is to estimate what it is worth.

The surprising thing: this is computable. Not precisely — but with enough precision to make better decisions about when to investigate and when to ship.

---

## Building the Intuition

### A toy problem

You are deciding whether to launch Feature X. Based on current knowledge:
- 40% chance the feature succeeds (generates $500K in revenue)
- 60% chance the feature fails (costs $100K in engineering with no revenue gain)

**Option A — Launch now:**
```
EV(launch) = (0.40 × $500K) + (0.60 × −$100K)
           = $200K − $60K
           = +$140K
```

**Option B — Don't launch:**
```
EV(don't launch) = $0
```

Launch now. EV = $140K > $0.

Now a researcher offers you a perfect oracle: before you launch, the oracle will tell you whether the feature will succeed or fail. What is this oracle worth?

If the oracle says "success" (40% of the time):
→ You launch. Gain $500K.

If the oracle says "failure" (60% of the time):
→ You don't launch. Gain $0 (avoid the $100K loss).

```
EV(with perfect information) = (0.40 × $500K) + (0.60 × $0)
                              = $200K
```

**Value of Perfect Information (EVPI):**
```
EVPI = EV(with perfect info) − EV(best decision without info)
     = $200K − $140K
     = $60K
```

The oracle is worth at most $60,000. If a user study costs $10K and gives you something close to perfect information, run it. If it costs $80K, don't.

**This is the fundamental insight:** EVPI is the maximum any information could possibly be worth for this decision. No research project, however perfect, should cost more than EVPI. If it does, act now.

---

### The geometry of EVPI

There's an elegant way to see why EVPI is always non-negative and often positive.

Without information, you must choose the action with the highest EV *across all scenarios* — you commit to one action before knowing the outcome.

With perfect information, you can *tailor* your action to each scenario — launch if success, don't if failure. You always choose the best action given the state.

The expected value of perfect information is exactly the *cost of uncertainty* — how much better you could do if the world had no uncertainty. It measures the regret of being forced to commit without knowing.

```
State: Success (p=0.4)          State: Failure (p=0.6)

Without info: launch             Without info: launch
  Payoff: +$500K                   Payoff: −$100K

With info: launch                With info: don't launch
  Payoff: +$500K                   Payoff: $0

Improvement from info:
  Success state: $0                Failure state: +$100K

EVPI = 0.4×$0 + 0.6×$100K = $60K  ✓
```

EVPI is the probability-weighted average *improvement* from being able to choose optimally in each state.

---

### Imperfect information: EVSI

Real research doesn't give you an oracle — it gives you a noisy signal. A user study might reveal "users seem to like it" or "users seem confused." These signals are correlated with success/failure but not perfectly so.

**Expected Value of Sample Information (EVSI):**
```
EVSI = EV(best strategy with the signal) − EV(best decision without signal)
```

EVSI is always ≤ EVPI (you can't do better with imperfect than perfect information).

To compute EVSI, you need:
- The likelihood of each signal given each state (how diagnostic is the test?)
- Bayesian updating to compute the posterior given each signal (Day 5)
- The optimal action given each posterior

**Example — a diagnostic user study:**

The study costs $15K and has these properties:
- If the feature will succeed: 80% chance the study says "positive," 20% "negative"
- If the feature will fail: 30% chance the study says "positive," 70% "negative"

**Step 1: Compute probability of each signal**
```
P(positive signal) = P(pos|success)×P(success) + P(pos|failure)×P(failure)
                   = 0.80×0.40 + 0.30×0.60
                   = 0.32 + 0.18 = 0.50

P(negative signal) = 0.20×0.40 + 0.70×0.60
                   = 0.08 + 0.42 = 0.50
```

**Step 2: Update posteriors (Bayes' theorem)**
```
P(success | positive) = (0.80×0.40) / 0.50 = 0.32/0.50 = 0.64
P(success | negative) = (0.20×0.40) / 0.50 = 0.08/0.50 = 0.16
```

**Step 3: Optimal action under each signal**

*If study says positive (P(success) = 0.64):*
```
EV(launch | positive) = (0.64×$500K) + (0.36×−$100K) = $320K − $36K = $284K
EV(don't launch)      = $0
→ Launch. Value = $284K
```

*If study says negative (P(success) = 0.16):*
```
EV(launch | negative) = (0.16×$500K) + (0.84×−$100K) = $80K − $84K = −$4K
EV(don't launch)      = $0
→ Don't launch. Value = $0
```

**Step 4: Compute EVSI**
```
EV(with study) = P(positive)×$284K + P(negative)×$0
               = 0.50×$284K + 0.50×$0
               = $142K

EVSI = EV(with study) − EV(best without study)
     = $142K − $140K
     = $2K
```

The study is worth only $2,000 in expectation. Since it costs $15,000, **don't run it** — the study's diagnostic power is not strong enough to change your decision often enough to be worth the cost.

---

## The Formal Picture

**EVPI (Expected Value of Perfect Information):**

```
EVPI = E_θ[max_a u(a, θ)] − max_a E_θ[u(a, θ)]
```

Where:
- θ = uncertain state of the world
- a = action
- u(a, θ) = payoff of action a in state θ
- The first term: if you know θ before acting, take the best action for each θ
- The second term: take the action with highest expected payoff across all θ

EVPI ≥ 0 always (more information never hurts in theory).

**EVSI (Expected Value of Sample Information):**

```
EVSI = E_s[max_a E_θ[u(a, θ) | s]] − max_a E_θ[u(a, θ)]
```

Where s = the observed signal. Requires:
1. Specifying P(s | θ) — the signal model
2. Bayesian updating: P(θ | s) via Bayes' theorem
3. Re-optimising action given posterior

EVSI ≤ EVPI ≤ ∞ (in theory; bounded by the payoff range in practice).

**Key properties:**
- Information that doesn't change your optimal action has EVSI = 0 regardless of cost
- Information becomes more valuable when: (a) you are near-indifferent between actions, (b) the decision is high-stakes, (c) the signal is highly diagnostic
- Information becomes worthless when: (a) your optimal action is clear regardless of state, (b) the signal is noise, (c) the decision is irreversible and already made

---

### When is information most valuable?

Three factors drive high EVPI/EVSI:

**1. Decision sensitivity:** If your optimal action changes drastically with new information, information is valuable. If you'd do the same thing regardless, it is not.

**2. Payoff stakes:** A 5% probability update is worth much more on a $10M decision than a $10K decision.

**3. Signal quality (for EVSI):** The diagnostic value of your test — how much it discriminates between states — determines how much of EVPI you can capture.

A useful heuristic: *"What would have to be true for me to make a different decision?"* If the answer is plausible, information is valuable. If it requires extraordinary evidence, act now.

---

## Where It Breaks / What It Is Not

**Limitation 1: EVPI assumes you know your prior probabilities.**
The calculation requires you to estimate P(success) = 0.40. If this prior is wildly wrong, so is your EVPI. Calibration (Day 4) is the prerequisite.

**Limitation 2: Information has commitment costs.**
Waiting for information delays action. In competitive markets, delay has an option value of information but also an opportunity cost. The real calculation is EVSI minus the cost of delay — which requires estimating what you lose by waiting.

**Limitation 3: Information can change the decision context.**
Running a public user study about Feature X signals to competitors that you're building it. Sometimes "gathering information" is itself a strategic action with consequences (Module 2 will formalise this).

**Limitation 4: EVPI is not the value of certainty.**
Perfect information is not the same as certainty. EVPI tells you what it is worth to *know* the outcome before choosing — not what it is worth to *control* the outcome. Don't conflate the two.

---

## Try It Yourself

**Exercise 1 — Compute EVPI (10 min)**

You are deciding whether to enter a new market. Estimates:
- 30% chance the market is attractive: entry earns $2M profit
- 70% chance the market is unattractive: entry costs $500K with no return

a) What is the EV of entering?
b) What is the EV of not entering?
c) What is the EVPI?
d) A market research firm offers a study for $200K. Should you commission it, assuming perfect information?

<details>
<summary>Worked answer</summary>

**a)** EV(enter) = (0.30 × $2M) + (0.70 × −$0.5M) = $600K − $350K = **$250K**

**b)** EV(don't enter) = $0

**c)** With perfect info:
- Market attractive (30%): enter, earn $2M
- Market unattractive (70%): don't enter, earn $0

EV(perfect info) = (0.30 × $2M) + (0.70 × $0) = $600K

EVPI = $600K − $250K = **$350K**

**d)** Yes — $200K < $350K, so even a perfect study would be worth buying. Commission it.

</details>

---

**Exercise 2 — EVSI with a noisy signal (15 min)**

Same market entry problem. A consultant offers a report for $50K with these characteristics:
- If market is attractive: 75% chance report says "enter," 25% says "wait"
- If market is unattractive: 20% chance report says "enter," 80% says "wait"

a) What is EVSI?
b) Should you commission the $50K report?

<details>
<summary>Worked answer</summary>

**Signal probabilities:**
```
P("enter" signal) = 0.75×0.30 + 0.20×0.70 = 0.225 + 0.14 = 0.365
P("wait" signal)  = 0.25×0.30 + 0.80×0.70 = 0.075 + 0.56 = 0.635
```

**Posteriors:**
```
P(attractive | "enter") = (0.75×0.30)/0.365 = 0.225/0.365 ≈ 0.616
P(attractive | "wait")  = (0.25×0.30)/0.635 = 0.075/0.635 ≈ 0.118
```

**Optimal action under each signal:**

*If "enter" signal (P(attractive)=0.616):*
```
EV(enter) = 0.616×$2M + 0.384×(−$0.5M) = $1,232K − $192K = $1,040K
EV(don't) = $0 → Enter. Value = $1,040K
```

*If "wait" signal (P(attractive)=0.118):*
```
EV(enter) = 0.118×$2M + 0.882×(−$0.5M) = $236K − $441K = −$205K
EV(don't) = $0 → Don't enter. Value = $0
```

**EVSI:**
```
EV(with signal) = 0.365×$1,040K + 0.635×$0 = $379.6K
EVSI = $379.6K − $250K = $129.6K
```

**Decision:** $129.6K > $50K — **commission the report.**

Note: The report captures $129.6K of the $350K EVPI. It is imperfect (doesn't capture the full value) but still worth its cost.

</details>

---

**Exercise 3 — When not to research (5 min)**

Your team wants to run a $40K user study before deciding whether to add dark mode to your app.

Without research: you would add dark mode (EV positive, low downside).

Roughly: What would EVPI need to be for the $40K study to be worth it, and is that plausible for a dark mode decision?

*(No precise calculation needed — reason qualitatively using the "what would change my decision?" test.)*

<details>
<summary>Discussion</summary>

EVPI must be > $40K for any research to be worth it. For dark mode:
- The decision is low-risk (implementation cost is modest, reversal is easy)
- The outcome is relatively certain (dark mode is almost universally wanted and technically proven)
- The study cannot give you information that would make you *not* add dark mode

If your action is the same regardless of what the study reveals, EVSI = 0. This is a case where you should ship, not study. Save the $40K.

The VoI framework is particularly valuable for surfacing exactly this: many "should we do more research?" conversations are really "we're not comfortable deciding" conversations dressed up as epistemics.

</details>

---

## Connect It Back

Yesterday you learned that Prospect Theory describes how humans actually make decisions — systematically different from EU. Today you got one of the most practical tools in the course: a principled way to decide whether gathering more information is worth the cost. Together, these two form a complete picture for the decision before the decision: should I decide now, or learn more first?

Tomorrow (Day 10) you get the primary structural tool for *organising* a multi-stage decision: the decision tree. Decision trees are the operational form of everything you've built in Days 2, 5, and 9 — they make EV, Bayesian updating, and VoI calculations concrete and manageable for real decisions.

**The question you should be able to answer now:**
*If your optimal action is the same regardless of what a study reveals, what is its EVSI — and what does that tell you about whether to run it?*

---

## Suggested Readings for Today

**Required if you have 15 extra minutes:**
Howard & Abbas, *Foundations of Decision Analysis*, Chapter 7, Sections 7.1–7.4. The clearest textbook treatment of EVPI and EVSI with worked examples. Requires some comfort with probability notation but builds slowly.

**If you want the deep version:**

1. Raiffa, Howard. *Decision Analysis: Introductory Lectures on Choices Under Uncertainty*. McGraw-Hill, 1968. Chapter 4 ("The Value of Perfect Information"). — The original decision-analytic treatment of VoI. Dense but elegant; the numerical examples are still the clearest worked cases available.

2. Clemen, Robert T. & Reilly, Terence. *Making Hard Decisions with DecisionTools*. 3rd ed., Cengage, 2014. Chapter 12 ("Value of Information"). — Modern textbook with Excel-compatible examples and a thorough treatment of EVSI for continuous distributions.

3. For AI applications: Chapter 16 of Sutton & Barto, *Reinforcement Learning*, discusses the exploration bonus as an implicit value-of-information calculation — the agent trades immediate reward for information that improves future decisions. Preview for Day 42.
