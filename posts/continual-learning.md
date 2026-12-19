---
slug: continual-learning
date: 2026-12-19
category: Work / AI
read_time: 7 min read
title: Continual Learning: AI’s Biggest Flaw & Next-level Unlock
deck: AI is a brilliant senior engineer who never learns on the job. That flaw is holding up more than we think.
archive_deck: AI is a brilliant senior engineer who never learns on the job. That flaw is holding up more than we think.
---

## Two revolutions, and a third waiting

AI has had two real revolutions so far, and they were different in kind.

The first was chat. When GPT-4 arrived in 2023, machines learned to talk: to answer, explain, draft and reason out loud well enough that hundreds of millions of people changed how they look things up. But the human stayed in the loop. You asked, it answered, you decided what to do with the answer.

The second came in late 2025, when models like Claude Opus 4.5 running inside Claude Code made autonomous software engineering practical. An agent could read a codebase, plan, edit, run the tests, fix what broke and come back with something that mostly worked. Within months, vibe coding went from a joke to a workflow. The human moved from doing the work to directing it.

Each was a threshold crossed, not a dial turned: chat crossed the threshold of language, agentic coding the threshold of autonomy. What is the third?

**My answer: learning from working in the world, not just from being trained on it. Continual learning. I think it is the most important unsolved problem in AI, and it gets far too little attention.**

## A brilliant L5 on its first day, every day

On a big-tech engineering ladder, I would put today’s best agents at roughly L5: a serious engineer who can take a well-scoped project and carry it end to end. In breadth and speed or in specific tasks such as math or performance optimization, they may already beat any L5 alive. No human knows every library, language and API by heart.

Now imagine hiring an unusually talented engineer with a strange condition. Every morning they arrive having forgotten nearly everything from the day before. They still know their textbooks, languages, algorithms and design patterns. They can read yesterday’s notes. But yesterday never sinks in. They crack a very hard problem on Monday and make an elementary mistake on Tuesday.

You can get enormous value from this person, but you can never manage them like a normal senior engineer. You keep supervising, reminding, re-explaining and checking. Six months later, they need the same supervision as on day one.

That is what working with today’s agents feels like. **AI has absorbed something like the accumulated knowledge of civilization without a dependable way to accumulate experience of its own.**

## Knowledge is not experience

An engineer’s first month at a company is mostly learning what isn’t written down: the stale architecture diagram, the service that misbehaves only in production, the tests that pass when the system is broken. By month six they have a working model of the place and stop making whole categories of mistakes. That is real learning: not remembering how you solved a problem, but becoming less likely to meet it again.

That is how an L5 becomes an L6, L7... AI improves the other way: after six months with you, a model gets better only when the lab ships a new one.

Humans improve through deployment. Models improve through development.

![Illustrative chart titled "What the missing benchmark should measure," plotting job competence from Low to High against accumulated work experience from Day 1 to Day 180. Both lines start at the same point on Day 1: a rising green curve labeled "Continual learner" climbs toward High, while a flat dashed orange line labeled "Limited learning" stays near its Day 1 level.](continual-learning-trajectory.png)

## Memory is not learning

The obvious objection: agents have memory now, from instruction files and stored conversations to reusable skills and retrieval. All useful. But a junior engineer who searches a notebook of past mistakes every morning doesn’t have experience. An experienced engineer doesn’t look lessons up; experience changes how they approach the problem.

Say an agent breaks backward compatibility in an API, and a human adds a rule to its instructions. The real test comes two weeks later, on a different interface. If the agent sees the principle unprompted, it has learned. If it only follows the rule written for the old case, we have programmed it. The weights needn’t change; the behavior must. Memory retrieves the past. Learning uses it to get better at the future.

So far the evidence is sobering. When researchers at Berkeley and Snorkel AI built [a benchmark](https://arxiv.org/html/2606.05661v1) this year for whether agents improve with experience, memory systems didn’t help; plain full-context prompting beat them.

## Taste is compressed experience

What separates L5 from L7 is not mainly knowledge. An L5 answers how; an L7 answers what and why: why this feature, why this architecture will hurt in two years, why to stop a project that is technically succeeding. We call it taste or judgment, but much of it is compressed experience: thousands of observations, most long forgotten.

Models train on finished work: merged code, published papers. Taste also lives in what never got finished: rejected designs, dead-end experiments, failed products. Little of that reaches a training corpus. An agent that learns on the job could get at it by taking part rather than reading.

## The extrapolation argument misses a curve

The strongest case against complacency: [METR’s 2025 measurements](https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/) found the length of tasks agents could complete doubling roughly every seven months. Extend that line and L7, L8 and L9 look like a question of when, not if.

But there are two curves: how capable a model is when it leaves the lab, and how much better it gets by working in the world. The first has been extraordinary; the second has barely begun.

*A model ten times smarter would make fewer mistakes on its first day, but it would still be on its first day.*

## Why it is hard

The fix isn’t letting a model update itself after every task. Learning is not hoarding. An agent must tell a lesson from a coincidence, keep old skills while gaining new ones and know when to forget. Feedback is harder still: no compiler tells an agent its architecture was wrong when the consequences surface two years later.

**A bad learning system could be worse than none, piling up misconceptions and growing more confident while growing less competent.** And the incentives point the wrong way: a frozen model can be tested, certified and shipped; a learning model is a moving target.

## The missing benchmark

*Every frontier release brings another table of scores. But where is the learning curve?*

Every headline benchmark hands a frozen model a fresh task and grades it once. A job is the opposite: the same codebase, people and mistakes, for months. Research benchmarks for learning on the job have only just appeared; on one, the [Continual Learning Exam](https://arxiv.org/pdf/2610.33956), the best agent setup completed under half the levels. We grade the entrance exam far more closely than the career.

The test I’d want: take two identical copies of an agent, give one a month of real work and leave the other untouched. The model stays fixed; the agent has to gather its own experience. Then give both the same new tasks and measure:

- **Learning rate:** how fast performance improves.
- **Mistake recurrence:** whether corrected errors come back.
- **Generalization:** whether lessons transfer to new problems.
- **Retention:** whether lessons last for months.
- **Supervision:** whether the human attention it needs keeps falling.

If I were hiring an AI employee, I would care more about the slope than the starting point.

## The load-bearing flaw

**Right now, AI’s inability to accumulate experience is doing a strange job: it is holding up the market for expert knowledge work.**

Models already know more than most of the people they might replace. The expert’s moat is no longer knowledge; it is what starts after week one: the unwritten history and judgment that separate a plausible answer from a good one. An agent stuck on day one can take only day-one work, the kind that is well-specified, self-contained and easy to check. Everything else still needs someone with context to supervise it.

Suppose agents gain that capacity. You would hand an agent work not just because it is cheap today, but because doing the work makes it better tomorrow. And unlike human expertise, machine experience scales. A thousand agents can pool their lessons, so a mistake made once is avoided everywhere. AI would shift from consuming human expertise to producing its own, expertise that compounds and outlives any individual. That is the third revolution.

## Risks to human employment

**Once an agent can learn the rest of a job and push those lessons to every copy, it won’t climb the ladder one hire at a time. Labor markets have absorbed big technologies before because change came slowly enough to retrain. Pooled experience may not offer that grace period.**

The answer isn’t panic. Having changed fields roughly every five years, I’ve learned to prepare when the shift arrives, not years ahead of a guess.

Just watch for the right signal. It won’t be a benchmark jump. It will be the day you haven’t corrected the same mistake twice, then the day an agent catches a mistake you were about to make because it remembers something you forgot. No new model, no training run. Just work turning into expertise.

Until then, the flaw stays load-bearing: agents that can’t learn from experience still need people who have.
