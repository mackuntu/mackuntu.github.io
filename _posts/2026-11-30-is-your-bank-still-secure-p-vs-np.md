---
layout: post
title: "Is Your Bank Still Secure?"
subtitle: "P vs NP in plain English, and what the AI labs actually showed"
date: 2026-11-30
categories: [technology, AI]
tags: [P vs NP, Complexity Theory, AI, Mathematics]
description: "The headlines made it sound as if P versus NP had been solved. It hasn't. Here's the question in plain language, what OpenAI and Anthropic actually claimed this fall, and what either answer would mean in practice."
author: martin
image: assets/images/p-vs-np-hero.jpg
featured: false
hidden: false
comments: true
---

Short answer: yes, as far as anyone has publicly shown. The locks on your bank account, your messages, and most of the internet rest on a bet that some puzzles are easy to check but hard to solve. This fall, AI labs started chipping away at the math around that bet.

Over the last few weeks, I've watched headlines imply that someone finally settled P versus NP, the most famous open question in computer science. Some of those headlines were sloppy. The question is still open. What actually happened is still worth understanding, because it is the closest this problem has come to feeling like news in a very long time.

## So what is the significance of P = NP?

Imagine a Sudoku puzzle. If I hand you a finished grid, you can check it quickly: every row, column, and box has the numbers 1 through 9, once each. Finding that grid in the first place can take much longer. A jigsaw is the same idea. Once the picture is together, you can see that it is right. Searching for the arrangement is the hard part. So is a lock and key: with the key, opening the lock is easy; without it, trying every combination is a slog, and it gets worse fast as the lock gets longer.

Computer scientists split problems into two informal families. **P** is the family we can *solve* quickly. **NP** is the family where, if someone hands us an answer, we can *check* it quickly. Every problem in P is also in NP: if you can find the answer quickly, you can certainly check it. The famous question is the other direction. If checking is easy, is finding always easy too?

That is [P versus NP](https://www.claymath.org/millennium/p-vs-np/), posed independently by Stephen Cook and Leonid Levin in 1971. The Clay Mathematics Institute put a $1 million prize on it in 2000, and still lists it as unsolved. Most researchers have long believed the answer is no: that some problems really are much harder to solve than they are to check.

"Quickly" here means the work grows like a polynomial in the size of the input — n squared, n cubed — rather than exploding exponentially, like 2 to the power of n. A few hundred on/off switches already give more combinations than atoms in the observable universe.

A surprising number of useful problems look like Sudoku. You can check a proposed answer quickly, but finding a good one can be brutal: routing deliveries, packing a schedule, designing a chip, searching for a molecule that fits a target, or looking for a short proof of a theorem. Modern encryption often relies on a related gap. With the key, unlocking a message is easy. Without it, the search is supposed to take far too long to be useful.

## What the labs actually claimed

They did not prove that P equals NP. They also did not prove that it doesn't.

In late October, [OpenAI](https://github.com/openai/math/tree/main/preprints/The-Exponential-Time-Hypothesis-is-False-October-25-2026) and [Anthropic](https://github.com/anthropics/formal-math/tree/main/eth) said their models had refuted the Exponential Time Hypothesis, a 1990s conjecture by Russell Impagliazzo and Ramamohan Paturi. ETH is a stronger claim than "P is not NP." It says that a particular kind of logic puzzle, 3-SAT, requires time that grows exponentially with the number of variables.

The new claim is that there are algorithms faster than that exponential wall — "sub-exponential" in the technical sense — but still not fast in the everyday sense. Anthropic's write-up says the result "is purely asymptotic and says nothing about solving formulas in practice." [Science](https://www.science.org/content/article/ai-cracks-27-year-old-pillar-computer-science-openai-and-anthropic-claim), on October 28, reported that Anthropic's paper says the approach is unlikely to beat a brute-force search on any puzzle with fewer than about 10 million switches, while brute force already becomes hopeless around 100. OpenAI's preprint is dated October 25; public discussion landed around October 26 and 27.

Ryan Williams of MIT, who helped OpenAI present the result, told [TechCrunch](https://techcrunch.com/2026/10/27/frontier-ai-labs-say-their-models-refuted-the-exponential-time-hypothesis-what-does-that-mean/) on October 27: "Every computer scientist should probably put a little more weight on the plausibility of P = NP, but one's weight may vary." He also asked whether the new algorithms broke any cryptographic systems. OpenAI, he said, "were reasonably confident that this didn't … imply any breaks." Both companies say the proofs were checked in Lean, a language a computer can use to verify each step. That is not the same as a community of experts signing off. Impagliazzo, one of the people who first stated ETH, told *Science*: "As far as I'm concerned, this is not 100% certain."

Then, on November 23, the labs posted claimed proofs that VP does not equal VNP, an algebraic cousin of P versus NP posed by Leslie Valiant in 1979. The easiest picture I know uses two formulas that look almost the same. The determinant of a grid of numbers can be computed quickly. The permanent looks like the determinant with the minus signs removed, and it appears to be horribly hard. VP versus VNP asks, roughly, whether you can compute the hard one quickly if you are only allowed to add and multiply.

[Anthropic](https://github.com/anthropics/formal-math/tree/main/vp-vnp) says an internal Claude model found a proof that you cannot, formalized it in Lean, and is explicit about the limits: "This does not settle P vs NP." The same page says no human mathematician has checked the proof. [OpenAI](https://github.com/openai/math/blob/main/preprints/VP-and-VNP-are-different-November-23-2026/README.md) posted its own proof the same day, also with a Lean formalization.

Lance Fortnow called this, on [November 24](https://blog.computationalcomplexity.org/2026/11/vp-vnp.html), "the most important computational complexity result of the year, which says a lot for 2026." He also explained why it stops short: the algebraic setting is narrower than ordinary computing on bits, so the technique does not automatically carry over. "Settling the P v NP question," he wrote, "remains far out of reach for man or machine."

Scott Aaronson, after the ETH claims, had slightly lowered his confidence that P is not equal to NP. After VP ≠ VNP, [he wrote](https://scottaaronson.blog/?p=10362) that he was back up to 96 percent, and a couple of days later that he now felt, "for the first time ever, that a proof of P ≠ NP is not far." That is a personal judgment, not a verification. Clay still lists P versus NP as unsolved. There have been rumors claiming the original problem was settled in private. I have not seen a public, expert-checked proof of either answer, and I don't think we should talk as if one exists.

## What it would mean, either way

If P equals NP, every problem whose answer is easy to check would also have a reasonably efficient way to find that answer. In the optimistic reading, logistics, scheduling, chip design, and parts of drug discovery could all get much faster. So could the search for mathematical proofs, and maybe some of the search that goes into building AI systems themselves.

Encryption is the part people jump to, and the caution here is important. Nicky Mouha, a cryptographer, told [Axios](https://www.axios.com/2026/11/28/ai-math-breakthroughs-encryption-p-vs-np) on November 28: "If P = NP were proven true, almost all cryptography would become theoretically breakable, though not necessarily broken in practice." A method that grows like n to the 100th power is technically "polynomial," and still useless on any machine we will ever build. A proof that P = NP would be historic. It would not, by itself, turn off the locks on the internet. Axios also noted that AI has not publicly demonstrated an ability to break widely used modern encryption. There has been speculation about unpublished work in that area. Aaronson has said he is "virtually certain" the labs are sitting on one or more results there, and also that he does not want to spread unverified details. Until something is public and checked, that is rumor, not a result.

If instead someone proved that P is not equal to NP, we would finally know that the gap between checking and finding is real for some problems, not just a failure of our imagination. That would be a landmark in mathematics, and it would confirm what most researchers already believe. It would not make today's encryption immortal. A proof that some problems are hard in general can still leave room for a surprising shortcut on a specific problem, like factoring a large number. The ETH episode is a reminder of that: a widely used hardness assumption can turn out to be too strong even if the big question stays open. We would still need approximations, special structure, and a lot of engineering. We just would not be waiting for a universal shortcut that never comes.

## Where that leaves us

Checking a finished Sudoku is easy. Filling in a hard one is not. This fall, two labs produced arguments that took down a long-standing conjecture about how fast those puzzles can be solved, and then arguments that a famous algebraic version of the question goes one way: the hard formula stays hard, at least in that narrower world.

Those claims are still being digested. A proof assistant can confirm that a formal argument follows from the statement it was given. Someone still has to check that the statement is the one we care about. Anthropic says this plainly: "Lean checks the proofs, but no machine checks that this file says what is claimed."

So no, P versus NP has not been solved. The honest version is already strange enough. Nearby pillars look like they have moved, experts disagree about which way that should shift our bets, and a question that has felt frozen for most of my adult life suddenly feels closer than I ever expected to see.
