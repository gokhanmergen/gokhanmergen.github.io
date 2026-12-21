---
slug: price-of-the-gold-rush
date: 2026-12-20
time: 19:20
category: Work / AI
read_time: 8 min read
title: The Price of the Gold Rush: AI and Unemployment in Switzerland
archive_deck: The gold-rush hypothesis holds for now. Switzerland shows what getting there costs, and who pays first.
---

In a series of essays, from [Why the Upcoming AI Job-Apocalypse Predictions Will Be Proven Wrong](https://www.gokhanmergen.com/blog-ai-job-apocalypse.html) to [A Gold Rush Without Miners?](https://www.gokhanmergen.com/blog-gold-rush-without-miners.html), I have tested a hypothesis against the data: that the AI job apocalypse is overhyped, and that AI is more likely to set off a gold rush than a wave of mass unemployment.

Until now, the data mostly pointed that way. Studies in the US, Denmark, Norway and Finland found small or no effects of generative AI on employment; the clearest signal was fewer young people hired into exposed jobs. In [Is AI Eating Jobs?](https://www.gokhanmergen.com/blog-is-ai-eating-jobs.html), I found the US white-collar job gap real but not clearly caused by AI.

This month, five economists at the University of Zurich and ETH Zurich, among them David Dorn of China Shock fame, released [“Generative AI and Unemployment”](https://jklaeui.github.io/download/DEKMS_genai_unemployment.pdf). It is the first study to track flows into and out of unemployment using a whole country’s unemployment insurance records. It adds data the earlier studies lacked: in Switzerland, the authors find that AI is already raising unemployment, that the effect is still growing, and that it hits the highly educated hardest. Here is what the paper shows, what it does not, and what it adds to the picture.

## Why Switzerland Is the Canary

If you wanted to find AI unemployment early, Switzerland is where you would look. Three things set it apart.

- **Adoption.** In 2025, 41% of Swiss workers used generative AI on the job, nearly double the EU’s 22%. In Europe, only Norway was higher. The share of Swiss firms using AI roughly tripled between 2023 and 2025, to about a third.
- **Easy firing.** On the OECD’s index of dismissal rules, only four of 38 member countries are less strict, the US among them. Where firing is hard, AI shows up as fewer hires. In Switzerland, it can show up as layoffs.
- **Data.** Swiss unemployment insurance is mandatory and generous. It replaces 70–80% of earnings up to about CHF 148,000 a year, so even high earners register. The register records each job seeker’s last occupation and industry, and when and why they left unemployment. US studies rely on survey samples too small to detect an effect under about one percentage point.

The design is simple. Measure each occupation’s exposure as the share of its tasks GPT-4 can do in half the time, using the well-known “GPTs are GPTs” scores. Then compare unemployment in exposed and unexposed occupations within the same industry, before and after ChatGPT’s release in November 2022. A software developer and a clerk at the same bank are compared directly, so a slump that hits the whole bank washes out. Five years of data before ChatGPT, through a full business cycle and COVID, show whether exposed jobs were already on a different path. They were not.

## What They Found

By October 2026, unemployment in occupations at the 90th percentile of AI exposure had risen 44% more than in occupations at the 10th. In raw terms, unemployment in highly exposed occupations rose 72% after ChatGPT’s release, against 18% in barely exposed ones. The effect was modest in 2023, grew steadily from 2024 and shows little sign of leveling off. Unemployed software developers nearly quadrupled. Unemployed marketing professionals and mechanical engineers more than doubled, passing their COVID peaks.

![Unemployment rose 72% in highly AI-exposed jobs, 18% in barely exposed ones. Line chart, registered unemployed in Switzerland, 2018 to October 2026, October 2022 = 100. High- and low-exposure occupations move together through COVID, peaking near 159 and 157, and meet at 100 just before ChatGPT’s release. High exposure then climbs to 172 (+72%), low exposure to 118 (+18%).](swiss-ai-01-unemployment-by-exposure.png)

*Source: Dorn et al. (2026), Figure 2b · values taken from the paper's vector graphic, every third month, Jan 2018–Oct 2026*

Three findings stand out.

**It is job loss, not just a hiring freeze.** About two-thirds of the extra unemployment came from more people losing their jobs, and the rest from the unemployed taking longer to find new ones. The drop in job finding holds for comparable workers, so it is not just a change in who is unemployed. Late in the sample, layoffs leveled off while job finding kept falling: the damage is shifting toward longer spells.

**It is not just the young.** The effect is about the same for workers aged 18–34 and 35–49, and about half as large for those over 50. Workers with more years in their occupation were hit harder, not less. That cuts against the popular story that AI only removes the bottom rung of the career ladder.

**It hits the educated hardest.** The effect for university graduates is roughly four times that for everyone else. Registered unemployment among Swiss university graduates more than doubled in four years. This is not only Swiss: since 2022, the unemployment rate of tertiary-educated workers has risen 35% in Switzerland and 39% in the US, far more than for less educated workers.

![University graduates were hit about four times harder. Horizontal bars: extra rise in unemployment by October 2026 in high- versus low-exposure occupations. All workers +44%. By age: 18–34 +52%, 35–49 +53%, 50–65 +28%. By education: compulsory schooling +20%, upper secondary or vocational +22%, university +86%. The university estimate is imprecise; its gap from the other groups is significant at the 10% level.](swiss-ai-02-effect-by-age-and-education.png)

*Source: Dorn et al., "Generative AI and Unemployment" (Dec 2026), Figure 8 · effect of 0.5 higher GenAI exposure, Aug–Oct 2026*

## How Much of the Rise Is AI?

The authors’ preferred answer: just over half. In the 11 private-sector industries where they can measure AI adoption, unemployment rose from 3.7% in 2022 to 5.2% in 2026, and they attribute 0.8 points of that rise to generative AI.

Getting there takes an assumption, because comparing occupations only shows relative effects. Their preferred version assumes AI has no effect in industries whose firms do not use it. A simpler version assumes AI has no effect on unexposed jobs. Their other variants land between these two.

| Assumption | Rise from AI | Share of the 1.5-point rise | Share of the rise in benefits |
| --- | --- | --- | --- |
| No effect where firms don’t use AI (preferred) | 0.8 points | 54% | 74% |
| No effect on unexposed jobs | 1.2 points | 75% | 83% |

The bill is growing faster than the headcount. Swiss unemployment benefits rose by two-thirds in four years, to CHF 451 million a month. In exposed occupations, benefits rose faster than the number of unemployed, because the newly unemployed were higher earners who draw larger checks. AI is laying off people the insurance system was not built around.

## Does It Hold Up?

I read the paper looking for holes. The authors closed many of them, but not all.

![Before ChatGPT, exposed jobs tracked the rest. After it, a 44% gap opened. Line chart with a 95% confidence band: extra rise in unemployment at the 90th versus the 10th percentile of AI exposure in the same industry, 2018 to 2026. It stays near zero before ChatGPT’s release, apart from a bump to about 6% during COVID, then rises steadily to 44% in August–October 2026, with a band from 20% to 68%.](swiss-ai-03-main-estimate-over-time.png)

*Source: Dorn et al. (2026), Figure 3b · values taken from the paper's vector graphic, three-month periods, Nov 2017–Oct 2026*

- **No pre-trend.** Exposed occupations tracked the rest for five years before ChatGPT, through boom, COVID and recovery.
- **Not an industry slump.** Comparing occupations within an industry removes Switzerland’s manufacturing recession, the 2025 US tariffs and the tech downturn. Dropping any one industry, manufacturing included, changes little.
- **Not interest rates.** In the US, the 2022 rate shock is a serious rival, as I argued in [Is AI Eating Jobs?](https://www.gokhanmergen.com/blog-is-ai-eating-jobs.html). The Swiss National Bank peaked at 1.75% and was back at zero by June 2025, while unemployment in exposed jobs kept rising.
- **Not just tech.** Dropping all ICT occupations, or remote-work-heavy jobs, shrinks the effect from 44% to about 35% but leaves it standing.
- **A dose-response.** In industries that adopted more AI than their workforce predicts, unemployment in exposed occupations rose 99%, against 67% in low adopters. Actual usage, measured from Claude conversations, gives similar results.

![Where firms adopted more AI, unemployment in exposed jobs nearly doubled. Two line charts, registered unemployed, October 2022 = 100, 2018 to October 2026. In industries that adopted more AI than predicted, high-exposure occupations rose 99% and low-exposure ones 14%. In industries that adopted less than predicted, high-exposure occupations rose 67% and low-exposure ones 19%.](swiss-ai-04-by-industry-ai-adoption.png)

*Source: Dorn et al. (2026), Figure 4a–b · values taken from the paper's vector graphic, every third month, Jan 2018–Oct 2026*

What remains open:

- **Offshoring.** The paper never controls for it, and the tasks GPT-4 can do are largely tasks that can be done from Kraków or Bangalore, at a fraction of Swiss pay in a strong franc. One clue fits: dropping clerks, home to the most exposed occupation but hard to move abroad, raises the effect instead of lowering it. One clue cuts against: even in Europe’s low-wage, low-AI countries, where offshored work lands, graduates fared worse than less educated workers.
- **A low base.** The 44% is a percent change from low starting unemployment. In points, exposed occupations in high-adoption industries rose about 3 points from their 2023 low, against about 1 for unexposed ones. Large, but less dramatic.
- **Labor supply.** Employment data end in October 2024, so later rates are extrapolated. A faster-growing supply of graduates would raise unemployment without AI. Still, the effect on the unemployment rate was already significant in that last real survey.
- **Expectations, not productivity.** Some layoffs may come from managers betting on AI, or blaming it, rather than from AI doing the work. That is still AI’s doing, but it could reverse.
- **The aggregate.** The 0.8 points rests on imprecise estimates and an assumption; the simpler version gives more, not less. And Switzerland may be an outlier rather than a preview.

My read: the divergence is real and AI is part of it, but offshoring is not ruled out. The 0.8 points is an estimate to test, not a settled fact.

## What This Adds

**The friction now has a number.** Every big technology shift strands people along the way. This paper measures that friction: its size, its form and who pays. It comes as layoffs and longer unemployment spells, and job finding is still falling. In the authors’ words, the adjustment runs through “costly unemployment rather than through frictionless reallocation.” The paper does not refute demand expansion, and even hints at it: in industries that adopted more AI, unemployment in unexposed jobs grew slightly less. The gold-rush hypothesis survives; this is its price, measured early.

**It is not an apocalypse, yet.** Less than a point of unemployment over four years, in one of Europe’s most AI-intensive economies, is smaller than a mild recession. Switzerland’s official unemployment rate is 3.1%. That is a long way from Dario Amodei’s scenario of 20% without jobs, or Geoffrey Hinton’s fear of a permanent class of unemployed. What worries me is not the level but the slope: the effect has not leveled off.

**The timing fits AI.** In [Is AI Eating Jobs?](https://www.gokhanmergen.com/blog-is-ai-eating-jobs.html), timing was the weak link for AI as the cause of the US white-collar gap: it opened fastest in 2023, before most firms used AI. In Switzerland, the effect is small in 2023 and grows with adoption from 2024, which is what an AI effect should look like. That essay also listed signposts worth tracking, among them damage to mid-career workers and rising unemployment rather than slower hiring. Switzerland now shows both.

**A degree is not a shield.** Educated professionals, the likeliest miners of a gold rush, are losing jobs fastest in Switzerland. Education still matters. My guess is that what protects you is not the credential, but whether you steer the AI or compete with it.

## What to Watch

A canary does not tell you the mine will collapse. It tells you the air is changing, and that it changes first where exposure is highest.

Two things make me take the Swiss signal seriously beyond Switzerland. First, the exposure scores behind this study were rated by GPT-4 in early 2023. Today’s agents can do far more, and the paper shows the effect follows adoption. If that holds, the next two years will matter more than the last four. Second, Switzerland can absorb the shock: its insurance replaces up to 80% of insured pay. In the US, only about a third of the unemployed draw benefits.

![Graduate unemployment rose most in the US, Switzerland and high-AI Europe. Bar chart, change in the unemployment rate from 2022 to 2026 by education: university or tertiary, upper secondary, below upper secondary. Switzerland +35%, +23%, 0%. United States +39%, +12%, +4%. EU countries with high AI use +29%, +23%, +14%; medium AI use +5%, −4%, −5%; low AI use −6%, −10%, −14%.](swiss-ai-05-graduate-unemployment-by-country.png)

*Source: Dorn et al. (2026), Appendix Figure E3 · Eurostat EU Labour Force Survey and US BLS Current Population Survey*

I will watch three things: whether the Swiss effect levels off, whether displaced workers start finding jobs faster, and whether US unemployment insurance data start to look Swiss. Early claims data from California already show a rise among college graduates in exposed jobs. The gold-rush hypothesis holds for now. Switzerland shows what getting there costs, and who pays first.
