---
slug: math-of-the-foothills
date: 2026-12-11
category: Futures / AI
read_time: 13 min read
title: The Math of the Foothills: Unpacking Anthropic's Model of Recursive Self-Improvement
deck: A heavyweight team of growth economists just plugged the last two years of AI acceleration into an R&D model. Their headline projection—superhuman cognitive capabilities by the end of 2028 in 69% of the scenarios they examine—is striking. The mechanics underneath are even more illuminating.
archive_deck: A heavyweight team of growth economists just plugged the last two years of AI acceleration into an R&D model. Their headline projection—superhuman cognitive capabilities by the end of 2028 in 69% of the scenarios they examine—is striking. The mechanics underneath are even more illuminating.
---

If you have been paying attention to frontier AI over the last few months, it has been hard to shake the feeling that the slope of the curve changed.

Two years ago, the best models on earth famously failed to count the *r*'s in "strawberry" or read an analog clock. By late 2026, Claude is writing more than 90% of the code added to Anthropic's own codebase, frontier models are helping make fundamental advances in biology, and—as I [recently wrote about](https://www.gokhanmergen.com/blog-math-is-so-back.html)—AI is now solving Millennium Prize–level math problems, including the Riemann Hypothesis.

In Silicon Valley, people describe this moment in dramatic prose. Demis Hassabis calls it the "foothills of the singularity." Dario Amodei warns that progress could soon become "staggeringly fast" unless labs deliberately "pace the frontier." Skeptics, meanwhile, point to historical hype cycles and ask a fair question: *Is this actually recursive self-improvement, or are we just watching the predictable payoff of throwing 5× more compute and 2× more researchers at the problem every year?*

On December 10, 2026, The Anthropic Institute released a working paper that tries to answer that question with the tools of formal macroeconomics: [*Recursive Self-Improvement and the Pace of AI Progress*](https://www.anthropic.com/research/working-papers/2026-04) (Working Paper 2026-04). What makes this paper unusual is its author list: Anthropic's Johannes Hermle and Peter McCrory, plus four economists best known from academia—Charles I. Jones, Benjamin F. Jones, and Anton Korinek, all now at Anthropic on leave from their universities, and Stanford's Christopher Tonetti. If you know modern growth theory, those names carry weight. Chad Jones literally wrote the canonical 1995 paper on semi-endogenous growth and co-authored *"Are Ideas Getting Harder to Find?"*—the classic empirical argument *against* effortless exponential acceleration.

When the economists most famous for showing that ideas get harder to find sit down to model AI progress and conclude that, absent efforts to pace it, there is a "better than even chance" of broadly superhuman cognitive AI by the end of 2028, it is worth opening the hood and checking the math.

## What 53 Points Bought Us—and What 300 Means

The empirical anchor of the paper is the **Anthropic Epoch Capabilities Index (AECI)**, Anthropic's own version of Epoch AI's composite benchmark index. Because the AECI is constructed on a logarithmic scale, a straight line upward represents steady exponential growth in capability.

Here is the anomaly that kicked off the paper:

- **Before October 2025**, the AECI frontier rose at a steady **15.3 points per year**.
- **Since October 2025**, the slope more than doubled to **32.3 points per year**—a factor of 2.1 jump (with a 95% confidence interval of 1.7 to 2.6 across benchmark resamplings). The newest internal model sits even above that accelerated trendline.

![Line chart of the AECI frontier from 2024 to 2030. Frontier models rise along a 15.3-points-a-year trend until a slope break in October 2025, then along a steeper 32.3-points-a-year line to today's 186. Extended as a straight line, the 2026 pace reaches 254 by the end of 2028 and the AECI 300 benchmark for broadly superhuman AI in June 2030, while the 2025 pace would stay below 230.](foothills-01-aeci-frontier.png)

*Model points read off Figure 4 of the paper (approximate); slopes, break date, 254 and June 2030 as the paper reports them*

Corroborating signals point in the same direction. Pretraining loss is falling faster in 2026 than in prior years at both Anthropic and OpenAI, an agent-team version of the AECI shows an even sharper slope break, and Anthropic's latest estimates suggest Claude may already be doubling the company's overall rate of capabilities progress.

To make index points concrete, consider what happened between late 2024 and late 2026. Over those two years, the AECI rose from **133 to 186**—a gain of **53 points**. That 53-point jump is the entire distance from "cannot count letters in strawberry" to "writes 90% of a frontier lab's codebase and helps prove deep theorems."

The authors use **AECI 300**—114 points above today's frontier—as their benchmark for broadly superhuman intelligence. What does 300 mean? They offer two anchors:

1. **The GPT-2 yardstick:** Going from today's frontier (186) to 300 is at least as large a leap as going from GPT-2 (a 2019 model that struggled to hold together a coherent paragraph) to today's frontier, a distance the authors put at about 80 points.
2. **The task-horizon yardstick:** Historically, every 5 points on the index has roughly doubled the length of software tasks an AI can complete with 50% reliability (the METR time horizon). GPT-2 sat around 2 seconds; today's frontier sits around a week of human work. Extrapolating 114 more points pushes that horizon past 100,000 years of human labor. Obviously, the benchmark breaks long before that number has literal meaning—which is the point. AECI 300 represents a regime off the scale of human cognitive measurement, or what Amodei has called a "country of geniuses in a datacenter."

![A ruler of the AECI scale with four marks: GPT-2 in 2019 (task horizon 2 seconds), late 2024 at 133, today at 186 (about a week of work) and AECI 300 (over 100,000 years). Late 2024 to today is 53 points; GPT-2 to today is about 80 points, or 16 doublings of the task horizon; today to AECI 300 is 114 points, about 23 doublings.](foothills-02-aeci-ruler.png)

*Figures from the paper; GPT-2's position is the authors' estimate from the task horizon (16 doublings at 5 points each)*

In the paper's main simulation grid (assuming no deliberate slowdown), **69% of scenarios surpass AECI 300 by the end of 2028**. Even if you simply draw a straight ruler along the 2026 pace with *zero* further acceleration, you still hit 254 by late 2028 and 300 by June 2030.

## Four Parameters Governing the Future

To move beyond naive curve-fitting, the authors build a stripped-down macroeconomic model of AI R&D resting on two equations.

First, an **idea production function** directly descended from Romer (1990) and Jones (1995):

$$
\frac{\dot{Q}_t}{Q_t} = \bar{q}\, R_t^{\lambda}\, Q_t^{-\beta}
$$

Here Q is AI capability and R is the composite research input. Two forces tug in opposite directions:

- **Diminishing returns to research (λ ∈ (0, 1]):** At any moment, doubling your lab's research inputs increases the flow of new ideas by less than double (researchers "step on each other's toes").
- **Ideas getting harder to find (β > 0):** As Q rises, low-hanging fruit is exhausted, pulling the growth rate of capabilities down.

Second, an **automation equation** describing how AI enters its own R&D pipeline:

$$
R_t = F(Q_t K_t,\; L_t)
$$

Research output is produced by combining human researchers (L) with "effective compute" (Q×K), where raw compute (K) becomes proportionally more productive as AI capability (Q) improves.

Taking logs and differentiating yields the paper's central **acceleration equation**:

$$
\frac{d \ln g_{Q,t}}{dt} = \underbrace{\lambda\, g_{\kappa,t}}_{\text{more inputs}} + \big(\underbrace{\lambda\, s_{K,t}}_{\text{better AI}} - \underbrace{\beta}_{\text{harder ideas}}\big)\, g_{Q,t}
$$

where \(g_Q\) is the growth rate of AI capabilities, \(g_\kappa\) is the weighted growth rate of raw physical inputs (compute and human researchers), and \(s_K\) is the **compute elasticity**—the share of research spending going to compute under cost minimization, which can rise as AI automates a larger fraction of research tasks.

Once you add a fourth parameter—**weak links (θ ≤ 1)**, capturing how fast AI improves on the *hardest* research tasks—the entire long-run fate of AI progress boils down to a single dimensionless feedback ratio:

$$
\text{Feedback ratio} = \frac{\lambda\, s_K\, \theta}{\beta}
$$

![Diagram of the model as one loop. Inputs (compute growing about 5× a year, researchers about 2× a year) feed research input R = F(Q×K, L), which raises AI capability Q with returns λ. Harder ideas (β) pull growth down, while a feedback arrow shows better AI doing more of the research (s_K), scaled down by progress on the weakest tasks (θ). Net feedback = λ × s_K × θ / β: above 1, growth explodes; below 1, it settles at a faster steady pace.](foothills-03-feedback-loop.png)

*The idea production function and automation equation as one loop · four parameters*

This ratio cleanly separates two worlds:

- **Explosive growth (ratio > 1):** The positive feedback from better AI automating research outweighs the drag of ideas getting harder to find. Growth feeds on itself and reaches a mathematical singularity in finite time (not literal infinity in the physical universe, of course, but a rapid ascent past human cognitive limits).
- **Semi-endogenous transition (ratio < 1):** Ideas getting harder to find ultimately wins. Growth does not explode; instead, it converges to a steady, elevated long-run pace determined by how fast we keep pouring in compute and researchers. With the compute share fixed and all tasks improving alike, that pace is:

$$
g_Q^{*} = \frac{\lambda\, g_\kappa}{\beta - \lambda\, s_K}
$$

(In the weak-links version, where \(s_K\) eventually reaches 1, the denominator becomes β − λθ.)

Here is the first subtle insight of the paper: **observing acceleration today does not prove we are in an intelligence explosion.** Even in the stable, semi-endogenous world, if capability growth starts below its new steady state \(g^{\ast}\), the growth rate speeds up sharply along the transition path before leveling off.

![Illustration of the growth rate of AI capability over time. Both paths match what the 2024–26 data can see up to today. The explosive path, with a feedback ratio above 1, runs away to a singularity in finite time; the semi-endogenous path, with a ratio below 1, accelerates for a while and then levels off at g*.](foothills-04-takeoff-vs-transition.png)

*Illustration of the model's two regimes (shapes only, after Figure 3 of the paper)*

## The Identification Puzzle—and Why Rising Automation Tilts the Scales

So which world are we in? Can the AECI data tell us?

Over the 2024–2026 sample, the slope of the AECI has accelerated at an average rate of about 0.48 per year (meaning the annual pace of progress rises by roughly 62% each year). In the model, that 0.48 must equal the sum of two terms:

$$
0.48 = \lambda\, g_\kappa + \tilde{b}\; \overline{\Delta \text{AECI}}
$$

where \(\tilde{b} = (\lambda s_K - \beta)/c\) is the net feedback term scaled into AECI units.

Crucially, raw inputs have been growing fast: training compute at roughly 5× per year (ln 5 ≈ 1.6) and technical headcount at roughly 2× per year (ln 2 ≈ 0.7). That creates a fascinating identification trade-off:

- If **λ is small** (below about 0.35 at the baseline compute share, meaning raw compute and headcount hit steep diminishing returns), then input growth alone *cannot* explain the 0.48 acceleration. Net feedback b̃ *must* be positive—which means we are already in the **explosive regime**.
- If **λ is large** (say λ = 0.5 or 1), input growth explains all of the acceleration and then some, forcing b̃ to be negative—meaning we are in a **semi-endogenous transition**.

![Bar chart for five values of λ, compute share fixed at 0.75. Input growth contributes 0.14, 0.35, 0.48, 0.69 and 1.38 a year against the observed acceleration of 0.48. At λ = 0.10 and 0.25 a positive feedback term of +0.34 and +0.13 fills the gap (explosive); at λ ≈ 0.35 inputs alone explain it; at λ = 0.50 and 1.00 feedback must be −0.21 and −0.90 (transition).](foothills-05-identification.png)

*The paper's equation (11) with compute growing 5× and researchers 2× a year (\(g_\kappa = 1.38\) at \(s_K = 0.75\))*

When the authors hold the compute elasticity constant—at 0.5, 0.75 or 0.9, with 0.75 (the top of the range estimated from OpenAI's 2024 budget) as the baseline—the scenarios split roughly down the middle: **44%** of their 108 constant-elasticity cases reach AECI 300 by the end of 2028 (with a median date of February 2029).

**Then comes Section 4, which changes everything.**

Why would compute's share of research (\(s_K\)) stay frozen if AI keeps getting smarter? As models take over more tasks from humans, cost-minimizing labs naturally shift spending from researchers to compute, pushing \(s_K\) toward 1. The authors show that even if underlying research tasks are complements, the reallocation of tasks from humans to AI makes aggregate compute and labor act as substitutes (an elasticity of substitution σ > 1, with baseline σ = 1.1).

When \(s_K\) rises toward 1, the long-run condition for an intelligence explosion relaxes from \(\lambda s_K > \beta\) to simply \(\lambda > \beta\). Most cases that looked stable under a fixed \(s_K\) flip into explosive territory. Across the 108 rising-elasticity scenarios:

- **82%** experience an intelligence explosion.
- **94%** exceed AECI 300 by the end of 2028, with a median arrival date of **January 2028**—just over a year from now.

![Dot plot of when the AECI reaches 300 with no pacing, median and range of cases. Rising compute share: January 2028, 94% of 108 cases by the end of 2028. All 216 scenarios: June 2028, 69%. Constant compute share: February 2029, 44%. A straight line at the 2026 pace reaches 300 in June 2030 and 254 by the end of 2028.](foothills-06-when-aeci-300.png)

*Medians and shares from the paper (Figure 2, Section 7); ranges read from its Figures 6 and 8, approximate*

And notably, the result is surprisingly insensitive to how fast \(s_K\) rises (σ). Only as σ approaches 1, where the share stops rising, do the dates slip—and even at σ = 1, AECI 300 arrives before the end of 2029.

## The Weak-Link Brake: Baumol's Disease Inside the AI Lab

If you have read my previous posts—particularly [*Low-Hanging Superintelligence*](https://www.gokhanmergen.com/blog-low-hanging-superintelligence.html) and [*How Will We Interact with ASI?*](https://www.gokhanmergen.com/blog-interacting-with-asi.html)—you already know my favorite skepticism about straight-line takeoff models: **verifiable tasks are not the whole world.**

Writing code, proving theorems in Lean, and solving math olympiad problems have crisp feedback signals. They are the low-hanging fruit of reinforcement learning. Real scientific and engineering research also depends on fuzzier, non-verifiable skills: "research taste," experimental design, noticing when a metric is lying to you, and deciding which of a hundred plausible directions is actually worth a ten-million-dollar training run.

To the authors' credit, they devote Section 5 explicitly to this objection. They introduce a task-based model where research tasks are **weak links** (complements with \(\sigma_\tau < 1\)) and AI improves at different speeds \(\theta_i\) across tasks.

The economics here is pure **Baumol's cost disease** applied to machine intelligence. As AI gets exponentially cheaper and better at fast-improving tasks (coding, math), spending and compute automatically pile up on the *slowest-improving* tasks—the ones with the lowest \(\theta_i\), denoted θ. In the long run, the entire R&D engine is bottlenecked by its weakest link. The explosion condition tightens to:

$$
\lambda\, \theta > \beta
$$

If the slow tasks barely improve (θ ≤ 0.25), there is no singularity, and when returns to research (λ) are also high, reaching AECI 300 slips into the 2030s.

Yet even here, the paper surfaces a counterintuitive twist: **a weak link can cap the long run while still allowing a violent near-term surge.** Why? Because spending shifts toward the slow tasks only gradually as capability climbs. In the meantime, automating the other 90%–98% of research tasks pushes \(s_K\) up and frees human researchers to concentrate on the remaining bottlenecks. In the authors' uneven-progress simulations (with θ = 0.5 on slow tasks), the AECI still surges to between **260 and 335 by the end of 2028** before moderating to a steadier pace.

![Chart of AECI points per year on three uneven-progress paths with slow tasks at θ = 0.5. With 2% slow tasks spread across all tasks, the pace peaks at 96 and the AECI reaches 335 by the end of 2028; with 10% slow tasks, 57 and 290; with the 2% hardest tasks automated last, 54 and 260. All three settle to a long-run pace near today's 32 points a year; the straight line gives 254.](foothills-07-weak-link-surge.png)

*The paper's Figure 11 (λ = 0.5, c = 6, \(s_K\) starting at 0.75); paces given there in years of 2025 progress, converted at 15.3 points each*

In other words, you do not need full, human-free recursive self-improvement to experience a massive acceleration. Partial automation that eliminates every bottleneck except human taste still supercharges the humans providing the taste.

## Pacing the Frontier: Why Freezing Compute Fails If Feedback Takes Over

Section 6 may be the most practically important part of the paper. Dario Amodei has recently called for frontier labs and policymakers to "pace the frontier." The authors ask a sharp, quantitative question: *Suppose we actually try to slow down on January 1, 2027. Which levers actually work?*

They test two mechanisms, and the contrast between them is striking.

### 1. Freezing research inputs (\(g_K = g_L = 0\))

Suppose frontier labs freeze both research compute and researcher headcount permanently starting in 2027.

- In **transition** (non-explosive) scenarios, a freeze is extraordinarily effective: it delays AECI 300 by a median of **5.6 years** (67.4 months), because progress relies on continuous input growth.
- In **explosive** scenarios, a permanent freeze barely buys a season: the median delay is just **3.4 months**.

Why is an input freeze so toothless in an explosive regime? Look back at the acceleration equation. Setting \(g_\kappa = 0\) kills the first term, leaving:

$$
\frac{d \ln g_{Q,t}}{dt} = \left(\lambda s_{K,t} - \beta\right) g_{Q,t}
$$

If \(\lambda s_K > \beta\), the feedback loop is already self-sustaining. Existing compute plus smarter software keeps compounding on its own. To actually *stop* an explosion via input controls alone, a one-time cut is not enough—you have to **shrink compute and researchers exponentially** every year to outrun software compounding. In their baseline rising-elasticity scenario (λ = 0.5, c = 6), stopping the explosion requires cutting inputs in half immediately *and* shrinking them by more than **46% per year** thereafter.

![Bar chart of when the AECI reaches 300 after a policy starting in January 2027. No pacing: January 2028. Cutting inputs in half, then freezing: May 2029. Cutting in half, then shrinking 40% a year: August 2030. Cutting in half, then shrinking 75% a year, above the 46%-a-year threshold: never, as the AECI levels off at 246.](foothills-08-cut-and-shrink.png)

*The paper's Figure 14 (λ = 0.5, \(s_K\) rising from 0.75, c = 6, σ = 1.1); inputs cut on 1 January 2027*

### 2. Waiting periods before deploying new models internally

The second lever attacks the feedback loop directly: labs impose a mandatory waiting period τ before using a newly trained frontier model to assist in further AI capabilities research. (Anthropic recently announced it is delaying its next pretraining run by at least six weeks and experimenting with a 14-day internal waiting period.)

With a waiting period τ, the lab performs R&D with an older model Q(t−τ) while facing the rising difficulty of finding ideas at the current frontier Q(t):

$$
\frac{d \ln g_{Q,t}}{dt} = \lambda\, g_{\kappa,t} + \lambda\, s_{K,t}\, g_{Q,\,t-\tau} - \beta\, g_{Q,t}
$$

This acts like an automatic governor. The faster progress tries to accelerate, the further behind the frontier the lagging model falls, and the harder the brake bites. Mathematically, as long as β > 0, *any* positive waiting period eliminates a literal finite-time singularity.

Quantitatively, the results are impressive:

- Waits of **1, 2, and 3 months** postpone AECI 300 by medians of **3.5, 6.4, and 9.0 months** across all 216 cases.
- In the **explosive** cases, a mere **1-month waiting period** produces the exact same median delay (3.4 months) as **freezing compute and researchers forever**.
- Combining a **freeze plus a 3-month wait** drops the share of scenarios hitting AECI 300 by late 2028 from 69% down to **20%**, pushing the median date back by more than two and a half years (30.7 months).

![Dot plot of the median delay in reaching AECI 300, explosive versus transition cases, on a log scale. Waiting 1 month: 3.4 and 3.5 months. Waiting 2 months: 5.9 and 6.5. Waiting 3 months: 7.9 and 9.1. Freezing inputs: 3.4 and 67.4. Freeze plus a 3-month wait: 15.7 and 95.9. Shares at 300 by the end of 2028: 57%, 47%, 39%, 42% and 20%, against 69% with no pacing.](foothills-09-wait-vs-freeze.png)

*The paper's Table 1 · 216 cases; percentages are shares of the parameter grid, not probabilities*

Because we do not yet know whether we live in the transition world or the explosive world, pairing input restraint with deployment lags hedges against both regimes.

## Where the Map Is Not the Territory

Good economists tell you how their own model could be wrong, and the authors close with an admirable list of caveats. Reading the paper from the perspective of a practitioner and a long-time observer of markets and systems, four limitations stand out to me as decisive.

### 1. The AECI may be flattering the verifiable

Composite capability indices are built from suites of non-randomly selected benchmarks, and they estimate benchmark difficulty and model capability jointly under functional-form assumptions that can drift. Even holding the methodology fixed, sampling noise in the benchmarks swings the 2028 AECI-300 share from **39%** (at the lower end of the slope-jump confidence interval) to **96%** (at the upper end). More fundamentally, if frontier labs are optimizing heavily on verifiable domains—code, math, structured puzzles—the AECI can double its slope while generalization to messy, ambiguous, open-ended research lags quietly behind.

![Interval chart of the share of cases at AECI 300 by the end of 2028, across the slope-jump confidence interval of 1.7× to 2.6×. All 216 cases: 69%, from 39% to 96%. Rising compute share: 94%, from 71% to 100%. Constant compute share: 44%, from 6% to 92%. Average over 1,000 resamples: 71%, with a 95% interval of 34% to 100%.](foothills-10-measurement-noise.png)

*The paper's Section 7 and Figure 16; these intervals hold the AECI's construction method fixed*

### 2. Structural breaks in the idea production function

Every extrapolation assumes the underlying production function is stable across orders of magnitude. Yet history—and machine learning—is full of regimes where scaling laws hit a wall or shift slope right after you fit your regression. A sudden jump in β (hitting a data wall, an architectural ceiling, or a verification bottleneck) would invalidate the projection overnight.

### 3. Intelligence is not GDP

The authors state this explicitly, and it deserves to be underlined twice: **an intelligence explosion in a datacenter does not automatically produce a GDP explosion in the physical economy.** Even if a "country of geniuses" arrives in 2028 and drafts a thousand brilliant candidate cures for cancer in an afternoon, wet-lab biology still runs on cellular clocks, clinical trials still take years, chip fabs still take billions in capital and concrete, and regulators still move at institutional speed. As I have argued before, an irreducible physical world will continue to demand experiments, energy, and time. Cognitive superintelligence is a massive tailwind, not a magic wand that deletes friction from physical reality.

### 4. The missing game theory of pacing

Finally, there is a glaring silence in Section 6: **the model has only one lab.**

Writing a 3-month internal waiting period or an input freeze into a differential equation is clean. Implementing it in a hyper-competitive, multi-polar race—spanning Anthropic, OpenAI, Google DeepMind, well-funded open-weight ecosystems, and rival nation-states—is a brutal collective-action problem. If one lab waits three months while competitors compound uninterrupted, the unilateral pauser does not slow the global frontier; it merely surrenders its seat at the table. Until pacing policies grapple with verification, commercial incentives, and international coordination, the math of Section 6 describes what *could* work in principle, not yet what will happen in practice.

## The Bottom Line

Strip away the sci-fi vocabulary, and what this paper really delivers is a sobering reframing.

For years, the AI debate has been polarized between two caricatures: true believers expecting a vertical singularity next Tuesday, and skeptics insisting that diminishing returns will inevitably flatten the curve. What Jones, Korinek, and their co-authors show is that **the distinction between a "takeoff" and a "transition" may matter much less over the next 24 months than either side assumes.**

Whether the feedback ratio \(\lambda s_K \theta / \beta\) ultimately lands slightly above 1 or slightly below 1—and even if stubborn weak links eventually slow down the long run—the combination of massive capital inputs and rapidly rising software automation is already enough to generate a jarring leap in cognitive capability between 2026 and 2028.

You do not have to accept the 69% figure as a literal probability (the authors explicitly warn that it is a grid fraction, not a calibrated forecast) to take the core message seriously. The foothills are no longer theoretical. Whether we climb them in two years or five, and whether society learns to pace the climb before the grade turns vertical, is rapidly becoming the defining engineering, economic, and governance question of our time.
