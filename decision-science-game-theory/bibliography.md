# Bibliography — Annotated Course Shelf

> Every source listed here has been verified to exist. Sources marked `[VERIFY]` should be confirmed before citing. Full citation format: Author(s), *Title*, Publisher, Year — plus chapter/section/timestamp pointers and a role annotation.

---

## Foundational Books

### 1. Kahneman, Daniel. *Thinking, Fast and Slow*. Farrar, Straus and Giroux, 2011.

**Role in course:** Spine for Module 1 (Days 1–13). The definitive popular-academic treatment of dual-process theory, cognitive biases, Prospect Theory, and the limits of rational models.

**Coverage:** Part I (Systems 1 and 2) maps to Days 1 and 6–7. Part II (Heuristics and Biases) maps to Days 6–7. Part III (Overconfidence) maps to Day 4. Part IV (Choices, Prospect Theory) maps to Days 3 and 8. Part V (Two Selves) rounds out Day 12.

**Hardest section:** Chapter 25 (Bernoulli's errors) — requires patience with the formalism, but it's worth it; it's the most important 15 pages in the book for this course.

**Favoured intuition:** Kahneman's intuitions are always empirical — built from decades of lab experiments. He will make you doubt yourself productively.

**Days relying on it most:** 1, 3, 6, 7, 8.

---

### 2. Dixit, Avinash K. & Nalebuff, Barry J. *The Art of Strategy: A Game Theorist's Guide to Success in Business and Life*. W.W. Norton, 2008.

**Role in course:** Primary intuition engine for Module 2 (Days 14–27). Extraordinary at building strategic instinct through vivid, real-world examples before any formalism. Read this alongside Tadelis — Dixit & Nalebuff give you the picture, Tadelis gives you the proof.

**Coverage:** Chapter 1 (Ten Tales of Strategy) maps to Day 14. Chapters 2–3 (Dominant Strategies, Nash) map to Days 15–16. Chapter 4 (Beautiful Mind) maps to Day 18. Chapter 6 (Sequential games) maps to Day 19. Chapter 7 (Commitment) maps to Day 20. Chapter 10 (Auctioning and Bidding) maps to Day 26.

**Hardest section:** Chapter 11 (Bargaining) — the formal model comes late; supplement with Day 25's treatment.

**Favoured intuition:** Business-world analogies and political examples. Excellent for connecting theory to product strategy decisions.

**Days relying on it most:** 14, 15, 16, 17, 19, 20, 26.

---

### 3. Tadelis, Steven. *Game Theory: An Introduction*. Princeton University Press, 2013.

**Role in course:** Formal backbone for Modules 2–3 (Days 14–39). Rigorous enough for L2 builders, clear enough for practitioners. The most accessible graduate-level game theory text available. Proofs are included but cleanly motivated.

**Coverage:** Part I (Rational Decision-Making) maps to Days 2–3. Part II (Static Games) maps to Days 15–18. Part III (Dynamic Games) maps to Days 19–20. Part IV (Incomplete Information) maps to Days 27–29. Part V (Advanced Topics) maps to Days 30, 36–38.

**Hardest section:** Chapter 12 (Repeated Games with Incomplete Information) — treat as optional deep dive for L2.

**Favoured intuition:** Mathematical rigour with deliberate pacing. Every definition is motivated before being stated. If Dixit & Nalebuff is the novel, Tadelis is the textbook.

**Days relying on it most:** 16, 18, 19, 25, 27, 28, 29, 30.

---

### 4. Sutton, Richard S. & Barto, Andrew G. *Reinforcement Learning: An Introduction*. 2nd ed. MIT Press, 2018.

**Free PDF:** `http://incompleteideas.net/book/the-book-2nd.html`

**Role in course:** Spine for Module 4 (Days 41–50). The authoritative RL textbook. Every AI builder who works with RL needs this on their shelf. We use a focused subset — the full book is 500+ pages.

**Coverage:** Chapter 1 (Introduction) maps to Day 41. Chapter 2 (Multi-Armed Bandits) maps to Day 43. Chapters 3–4 (MDP, Dynamic Programming) map to Day 44. Chapter 6 (TD Learning, Q-Learning) maps to Day 45. Chapter 13 (Policy Gradient Methods) maps to Day 46. Chapter 16 (Applications and Case Studies) enriches Day 47.

**Hardest section:** Chapter 9 (On-policy Approximation with Function Approximation) — skip on first pass unless you're implementing deep RL.

**Favoured intuition:** Engineering-first. Sutton & Barto always motivate algorithms from the agent's experience, not from equations downward.

**Days relying on it most:** 41, 43, 44, 45, 46, 47.

---

### 5. Thaler, Richard H. & Sunstein, Cass R. *Nudge: Improving Decisions About Health, Wealth, and Happiness*. Yale University Press, 2008. (Revised & Expanded ed., Penguin, 2021 also available.)

**Role in course:** Primary source for Day 53 and the behavioural design thread through Modules 4–5. The book that created behavioural product design as a discipline.

**Coverage:** Part I (Humans and Econs) reinforces Days 6–8 with policy framing. Part II (Money) maps to Day 57 (portfolio thinking). Part III (Health) maps to Day 53 (nudge architecture). Part IV (Objections) maps to Day 62 (decision hygiene).

**Hardest section:** The chapters on retirement savings — dense with US-specific policy, but the *principles* transfer universally.

**Favoured intuition:** Policy and product examples, never mathematical. Complements the more formal treatments in Module 1.

**Days relying on it most:** 53, 58, 62.

---

## Landmark Papers

### 1. Nash, John F. "Equilibrium Points in N-Person Games." *Proceedings of the National Academy of Sciences*, 36(1):48–49, 1950.

**Why it matters:** The two-page paper that launched modern game theory. Nash proves existence of equilibrium in any finite game using Kakutani's fixed-point theorem. Read it in full — it is genuinely two pages.

**Where to find it:** PNAS digital archive; also freely available via JSTOR.

**Day:** 16 (primary source). Read on the evening of Day 16 or morning of Day 17.

---

### 2. Kahneman, Daniel & Tversky, Amos. "Prospect Theory: An Analysis of Decision under Risk." *Econometrica*, 47(2):263–291, 1979.

**Why it matters:** One of the most-cited papers in social science. Introduces the value function (S-shaped, asymmetric), the probability weighting function, and the reference dependence framework that replaces Expected Utility as the *descriptive* model.

**Where to find it:** JSTOR; also available at `prospect-theory.com` (fan archive — verify access).

**Read:** Sections I–IV (pages 263–279). Section V (the axioms) is for L3 readers only.

**Day:** 8 (primary source).

---

### 3. Axelrod, Robert & Hamilton, William D. "The Evolution of Cooperation." *Science*, 211(4489):1390–1396, 1981.

**Why it matters:** Shows that Tit-for-Tat wins iterated Prisoner's Dilemma tournaments — cooperation can emerge from selfish agents without central enforcement. The foundation of evolutionary game theory.

**Where to find it:** Science magazine archive; widely available on research-gate and institutional access.

**Day:** 23 (primary source). Read in full — 6 pages.

---

### 4. Myerson, Roger B. "Optimal Auction Design." *Mathematics of Operations Research*, 6(1):58–73, 1981.

**Why it matters:** The mechanism design paper that earned Myerson a share of the 2007 Nobel Prize. Proves that revenue-optimal auctions must be incentive-compatible, and derives the optimal reserve price.

**Where to find it:** JSTOR; Myerson's website at University of Chicago.

**Read:** Introduction and Section 2 for intuition. Section 3 (the proof) is for L2 builders.

**Days:** 26 (background), 30 (primary source for mechanism design formalism).

---

### 5. Vickrey, William. "Counterspeculation, Auctions, and Competitive Sealed Tenders." *Journal of Finance*, 16(1):8–37, 1961.

**Why it matters:** Introduced the second-price (Vickrey) auction and the principle of incentive compatibility — bidding your true value is a dominant strategy. Google's ad auction is a Vickrey auction at scale.

**Where to find it:** JSTOR; Wiley Online Library.

**Read:** Sections I–III (pages 8–20). The "competitive sealed tenders" section is less relevant.

**Day:** 26 (primary source for auction theory).

---

### 6. Mnih, Volodymyr et al. "Human-level control through deep reinforcement learning." *Nature*, 518:529–533, 2015. DOI: `10.1038/nature14236`.

**Why it matters:** The DQN paper — the moment deep RL became real. A single algorithm (Q-learning + convolutional networks + experience replay) achieves human-level performance across 49 Atari games. The paper that triggered the modern RL research wave.

**Where to find it:** `nature.com/articles/nature14236`; preprint on DeepMind's website.

**Read:** Main paper (5 pages) + Methods section. The supplementary data shows the per-game performance and is worth scanning.

**Day:** 45 (supplementary reading after Q-Learning page).

---

### 7. Shapley, Lloyd S. & Shubik, Martin. "A Method for Evaluating the Distribution of Power in a Committee System." *American Political Science Review*, 48(3):787–792, 1954.

**Why it matters:** Original Shapley value paper — 6 pages, readable in full. The Shapley-Shubik power index operationalises the abstract Shapley value for voting games. Directly ancestral to SHAP explainability in ML.

**Where to find it:** Cambridge University Press / APSR archive; JSTOR.

**Day:** 37 (primary source for the Shapley value).

---

### 8. Roughgarden, Tim. "Algorithmic Game Theory." *Communications of the ACM*, 53(7):78–86, 2010. `[VERIFY — confirm volume/page via ACM Digital Library]`

**Why it matters:** Accessible 8-page survey of the Price of Anarchy, mechanism design complexity, and the interface between CS theory and game theory. Written for a computer science audience — good bridge article before Day 39.

**Day:** 39 (preparatory reading).

---

## Video Lectures & Courses

### 1. Polak, Ben. *Game Theory (ECON 159)*. Yale Open Courses, 2007.
**Access:** `oyc.yale.edu/economics/econ-159` and YouTube (search "Yale Game Theory Ben Polak").
**Format:** 24 lectures, ~75 min each.

**Why it's here:** The clearest spoken introduction to game theory in existence. Polak is a superb teacher who does blackboard derivations slowly and carefully, fields student questions live, and connects theory to real examples.

**Course mapping:**
- Lectures 1–3 → Days 14–16
- Lectures 4–6 → Days 17–18
- Lectures 7–9 → Days 19–20
- Lectures 10–12 → Days 21, 23
- Lectures 14–16 → Days 25–27
- Lectures 19–21 → Days 28–30

---

### 2. Silver, David. *Introduction to Reinforcement Learning*. DeepMind / UCL, 2015.
**Access:** YouTube (search "David Silver RL UCL 2015" or "DeepMind x UCL RL").
**Format:** 10 lectures, ~90 min each.

**Why it's here:** The canonical RL course from the lead researcher behind AlphaGo. Silver's lectures are precise, well-paced, and perfectly aligned with Sutton & Barto.

**Course mapping:**
- Lecture 1 (Introduction to RL) → Day 41
- Lecture 2 (MDPs) → Day 44
- Lecture 3 (Dynamic Programming) → Day 44 extension
- Lecture 4 (Model-Free Prediction) → Day 45
- Lecture 5 (Model-Free Control) → Day 45 extension
- Lecture 7 (Policy Gradient) → Day 46

---

### 3. Brunskill, Emma. *CS234: Reinforcement Learning*. Stanford University, 2023.
**Access:** YouTube (Stanford Online channel, search "CS234 2023").
**Format:** ~16 lectures, ~75 min each.

**Why it's here:** More recent than Silver; covers bandits, RLHF, and offline RL. Excellent for the AI product focus of Module 4.

**Course mapping:**
- Lecture 2 (Bandits) → Day 43
- Lectures 3–5 (MDPs, Q-Learning) → Days 44–45
- Lecture 10 (Policy Gradient) → Day 46
- Lecture 14 (RLHF / Alignment) → Day 52

---

### 4. Case, Nicky. *The Evolution of Trust*. Interactive web game, 2017.
**Access:** `ncase.me/trust`
**Format:** 30-minute interactive simulation.

**Why it's here:** The best single piece of game theory pedagogy on the internet. Simulates iterated Prisoner's Dilemma tournaments, lets you play different strategies, and builds deep intuition for why cooperation emerges. Not a lecture — play it.

**Course mapping:** Play the night before Day 21 or Day 23.

---

### 5. Thrun, Sebastian & Norvig, Peter. *CS221: Artificial Intelligence — Principles and Techniques*. Stanford, various years.
**Access:** YouTube (Stanford Online channel, search "CS221 Stanford AI").
**Format:** Selected lectures.

**Why it's here:** The lectures on MDPs and utility theory offer an alternative exposition to Silver — useful if Silver's framing doesn't click.

**Course mapping:**
- MDP lecture → Day 44 (alternative framing)
- Utility / decision theory lecture → Day 3 (alternative framing)

---

## Optional Deeper Dives

| Work | Why it's worth it | After which day |
|------|-------------------|-----------------|
| Russell, Stuart. *Human Compatible: Artificial Intelligence and the Problem of Control*. Viking, 2019. | The most compelling book-length argument for preference-based AI and alignment by design. Deepens Day 52 significantly. | Day 52 |
| Axelrod, Robert. *The Evolution of Cooperation*. Basic Books, 1984. | Full book treatment of the tournament results summarised in the 1981 paper. Richer case studies and implications. | Day 23 |
| Roughgarden, Tim. *Twenty Lectures on Algorithmic Game Theory*. Cambridge University Press, 2016. Free: `timroughgarden.org`. | Graduate textbook for Day 39's material. Chapters 1–5 are accessible; go deeper for L3. | Day 39 |
| Tetlock, Philip & Gardner, Dan. *Superforecasting: The Art and Science of Prediction*. Crown, 2015. | Decades of forecasting research distilled into practical calibration training. Directly applicable to Days 4, 5, and 63. | Day 63 |
| Osborne, Martin J. *An Introduction to Game Theory*. Oxford University Press, 2004. Free PDF: `economics.utoronto.ca/osborne/igt/`. | A clean, freely available alternative to Tadelis for the formal game theory material. Excellent exercises. | Day 14 |
| Fudenberg, Drew & Tirole, Jean. *Game Theory*. MIT Press, 1991. | The graduate-level reference — encyclopaedic and rigorous. For L3 readers or when Tadelis leaves gaps. | Day 38 |
| Milgrom, Paul. *Putting Auction Theory to Work*. Cambridge University Press, 2004. | Deep dive into auction design for practitioners — spectrum auctions, combinatorial auctions. After Day 26 for L2. | Day 26 |
