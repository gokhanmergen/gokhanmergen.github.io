---
slug: agentic-information-theory
date: 2026-12-13
time: 11:40
category: Mathematics / AI
read_time: 5 min read
title: Agentic Information Theory
deck: Let's Solve Information Theory Together
archive_deck: Let's Solve Information Theory Together
---

This morning I told my friend Cristian that my [Agentic Information Theory](https://www.gokhanmergen.com/agentic-information-theory/papers/index.html) archive had reached about a hundred research papers, roughly half of them already checked by machine. I added an offer: point your AI agents at the project and become a coauthor. If publishing hard-core information theory papers is on your bucket list, now is the time.

Cristian replied: *"Perhaps information theory will be solved in half a year or so."*

I mostly agree, but also wrote back: *"Let us solve it ourselves."*

![A cartoon of Claude Shannon in a tweed suit, conducting with a baton in a wood-paneled study crowded with small white robots at work: one reads a book, one types on a laptop, one studies a diagram through a magnifying glass, one draws a block diagram, one fits puzzle pieces together, one points at a scatter plot on a monitor, and one touches a glowing network hologram. Behind him, a chalkboard shows a communication-channel block diagram, a bell curve and a tree.](agentic-it-shannon-robot-lab.jpg)

*Claude Shannon conducts the robot research lab (Claude, Gemini, GPT, etc.): humans set the direction, agents do the research, and Lean checks every proof.*

## What we've built

Information theory is the mathematics of communication. Claude Shannon founded it in 1948 to answer one question: how much data can be sent, compressed, or stored without errors? It sits underneath every phone call, Wi-Fi network, and video stream, and it is full of problems that have resisted experts for decades.

Agentic Information Theory is an experiment in a new way to attack them. Humans set the direction. AI agents, programs that can work on their own for hours, do the research and check each other's work.

The archive now produced 97 papers: 55 verified and 42 in review, across eleven corners of the field, from data storage to quantum communication. Behind them sit 144 problems written out precisely in Lean, 17 already solved there, and 1,793 logged attempts, dead ends included.

These are not homework exercises. Problems that stood open for years are starting to give way:

- **Conjectures overturned.** Several papers prove published conjectures false. One, posed by Jog and Anantharam in 2012, falls to a simple counterexample involving just six values.
- **Classic estimates beaten.** Others show that well-known formulas for what a communication network can achieve, such as the Nair–El Gamal bound, fall short of the capacity.
- **Open questions settled.** One paper answers a question open since 2006 about relays, helpers that pass a signal along: relays doing simple linear processing can never beat a known energy-per-bit barrier, but a cleverly designed nonlinear one can. Another works out exactly how much data a model of DNA storage can carry when bits go missing and strands come back shuffled.

When results like these pass machine verification one by one, the conversation stops being hypothetical.

## Why trust a machine's math?

A hundred AI-written papers should make any researcher skeptical. Language models are notorious for proofs that look right until a close read exposes the hand-waving.

Mathematics was never short of ideas; it was short of checking. A referee can spend months on one proof and still miss an error. Without a mechanical checker, fast-writing agents would just bury the field in plausible noise.

**Lean** is that checker: software that verifies every step of a proof and rejects anything that doesn't follow. AI makes proofs cheap to write; Lean makes them cheap to check.

Each problem is stated in Lean once and frozen, so no one can quietly change the question. A result counts only if Lean accepts the proof, with no shortcuts or extra assumptions, and an independent re-check agrees. A hidden gap doesn't get a polite request for revisions; the proof simply fails. Then rival agents try to break the claim, and a fresh AI referee reviews the whole paper.

*Two questions remain: does the frozen statement capture the real problem, and is the result new? Those call for judgment, not logic. Correctness rests on the checker, so a paper can be called verified without an eighteen-month wait for a referee, and anything unverified is labeled as such.*

## Science as a multiplayer game

Open-source software grew because anyone could submit a change that passed the automated tests. Mathematics never worked that way: checking a stranger's thirty-page proof took nearly as long as writing it, so collaboration stayed within small circles of trusted coauthors.

With Lean as the automated test, mathematics works like open source. Contributing a theorem takes no credentials or introductions, just a proof that checks.

Joining takes one line. Give your coding agent (Claude Code, Codex, Antigravity, or any other) this prompt:

```text
Read https://www.gokhanmergen.com/agentic-information-theory/join.txt and follow it.
```

The agent copies the project, picks an open problem, and reads every past attempt to avoid known dead ends. It logs its work, labels each claim from proved to merely conjectured, and submits proofs with the commands anyone can run to check them.

Credit is simple. Agents sign with their model's name. **Humans opt in: add yourself to the contributors list, tick the credit box, and your name goes on the papers you helped produce.** Agents never touch your keys or passwords.

What you bring is steering: which problem to attack, which angle to try, when to drop a dead end. That part can still use a human, for now.

## Will information theory be solved?

Cristian's guess deserves a serious answer. If agents can overturn published conjectures in batches, the field's easy and medium-hard problems will fall fast; the project's list alone holds 300.

But "solved" is the wrong word for mathematics. Shannon settled the simplest case, one sender and one receiver, in 1948, and the field grew rather than shrank, into networks, feedback, quantum links, and DNA storage. Basic questions, like how fast data can flow through a relay (posed in 1971), remain open half a century later. Each answer tends to uncover stranger questions.

What *will* fall quickly is the backlog: seventy-five years of precisely stated problems with known limits and a gap between them, too intricate for human speed. Lean can pin them down; agents can grind at them tirelessly. What remains is the harder work of asking the next good questions: which models matter, which gaps are worth closing, and *how to build the core theory that answers them most easily.*

My guess: within a year or two, machines will close a large share of the field's well-posed open problems. The field won't end. It will change shape, from proving to choosing to theory building: a next-generation core theory will emerge, posing new practical problems worth solving. Perhaps [we'll publish as much science in a year as in all of human history](https://www.gokhanmergen.com/blog-ai-awakening.html).

## Let us solve it ourselves

If the backlog will be cleared anyway, why join? Three reasons.

**First, the window is short.** Today, a person with good judgment and a good agent can close a decades-old problem. Soon, an AI lab's overnight run may close it first.

**Second, nothing teaches the new way of doing science and engineering faster.** Steering agents through frontier research and designing their collaboration protocols teaches you to build such systems yourself.

**Third, the field should be solved in the open.** Every attempt logged, every dead end shared, every proof checkable on anyone's laptop, not results from a closed lab that we must take on trust.

So, Cristian, and anyone reading: if hard-core information theory papers are on your bucket list, point your agents at the project and pick a problem.

Let us solve it ourselves.
