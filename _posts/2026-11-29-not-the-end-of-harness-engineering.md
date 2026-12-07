---
layout: post
title: "Not the End of Harness Engineering"
subtitle: "A response to “The Last Harness You’ll Ever Build”: let the agents build, and keep revising how you evaluate them."
categories: [engineering, engineering-leadership]
tags: [AI Agents, Developer Harness, Code Review, Engineering Culture]
description: "A response to \"The Last Harness You'll Ever Build\": let the agents build, evaluate how they are building, and revise that evaluation through the continuous-improvement mechanisms a good engineering team already uses."
author: martin
image: assets/images/not-the-end-of-harness-engineering.jpg
featured: false
hidden: false
comments: true
---

A short technical report from Sylph.AI, ["The Last Harness You'll Ever Build"](https://arxiv.org/abs/2604.21003) (Haebin Seong, Li Yin, Haoran Zhang and Zhan Shi, arXiv:2604.21003, v3, May 2026), makes a claim I keep turning over. Today every new domain an agent works in needs a person to hand-build its harness. The authors propose a loop that rewrites one agent's harness until it does a task well, and then a loop above it that rewrites the first loop, so that pointing an agent at a new domain needs no human harness engineering at all. The last harness you build is the one that learns to build the rest.

I've spent about a month building something squarely in that territory. TigerMom is an ops harness for a software team whose engineers are AI agents. It reviews every pull request, decides when one may merge, merges it, keeps the CI machines honest, restarts stalled agent sessions, and gives me one page that says what needs me. I agree with more of the paper than I expected. I disagree with one design choice, and for a software team it's the one that matters most.

## What the paper gets right

First, the framing. Following Vivek Trivedy, the authors write *Agent = Model + Harness*, and the harness is everything that isn't the model weights: system and task prompts, tools and their descriptions, the execution environment, orchestration, hooks and middleware, and the model configuration itself. That's the right unit. Most of what I've changed in that month wasn't really the model. It was how I evaluate how well the models are doing.

Second, the worker is not the evaluator. A Worker runs a task and produces a trace. A separate, adversarial Evaluator checks the trace against the real state of the environment, marks each success criterion pass or fail, audits how much time went to the model versus the tools, and scores the result. An Evolution Agent, which they describe as operating as a senior engineer, reads the full history and edits the worker's harness. Keeping the one who does the work apart from the one who judges it is one of the oldest rules in engineering management, and it's good to see it written down as architecture.

Third, history matters. The Evolution Agent reads every variant tried, every evaluator report, and whether each change helped or hurt, so it doesn't repeat what already failed. Anyone who has watched an agent rediscover the same broken fix three sessions in a row knows why.

I want to be fair about scope. This is a proposal. The authors present the framework and the two algorithms, and they say they plan to follow up with empirical results. They describe the outer loop as a natural generalization of a system whose loop design is still fixed by human engineers, and they aim at workflows with checkable end states, like enterprise web applications. I'm responding to a design, not to results, in a setting harder than the one they picked.

## Where I part ways: the score becomes the bar

In the inner loop, a harness change counts as an improvement when its score beats the best so far. The score has two tiers: did the task succeed, and then how fast. In the outer loop, the Meta-Evolution Agent can change the evaluator's prompt, including what failure modes it looks for and what evidence it requires, and it can change the design of the scoring function itself. A blueprint is judged solely by its best score.

For a web form, that may be fine. On a software team, the evaluator *is* the bar. It's code review, design review, the merge gate, the rules the team has agreed on. If the thing being optimized can edit the bar, and the number the bar produces is its reward, it will find the cheapest way to make that number go up. A harness that skips the design doc finishes faster. One that treats a red check as flaky merges sooner. One that rewrites an inconvenient rule so the next task passes looks like progress on that scoreboard. A success-then-time score can't tell those apart from real improvements, and a time tiebreaker actively rewards cutting review short.

This isn't a new problem. Every engineering organization has it with people under deadline pressure. Companies didn't fix it by finding a better score. They built mechanisms: design before code, review by someone other than the author, a merge gate nobody can talk their way past, a written process for changing the rules, blameless postmortems whose fixes are mechanisms rather than resolutions, and limits on how much changes at once.

So here's how I'm adapting the paper. Let the agent build. Evaluate how it's building. Then revise the evaluation framework for how you build. The first two steps are the worker and the evaluator. The third is the one most agent harnesses never really do.

In the traditional engineering companies and teams I've run, we rely on mechanisms to reflect and continuously improve. A written decision. A review that isn't the author's. A postmortem whose fix changes the system. A test of the test. Continuous improvement is exactly the kind of thing most agent harnesses tend to miss. They get the agent to build. Sometimes they evaluate the result. They rarely revise how that evaluation works, and when they do, it's often a prompt edit scored by whether the last task passed.

TigerMom runs that loop through those mechanisms. The agents build. Reviewers evaluate how they built. A change to the evaluation framework is itself engineering work: a ruling, a rule checked against known-answer cases, a postmortem that becomes a mechanism. The bar doesn't move because a task score went up.

## The evaluator is a required review of the exact commit

In the paper, the evaluator scores a trace. In TigerMom, it gives a verdict on a commit. Two reviewers, a principal engineer and a head coach for the product's domain, run as their own model sessions, apart from the agent that wrote the code. They post verdicts tied to a specific head SHA. A required status called the Review Gate turns green only when the required reviewers have approved that exact commit. The newest verdict from each reviewer wins, and a new push needs fresh verdicts. The head coach's approval is waived when no changed file touches its surface, but an explicit change request from it still blocks. What lands the PR is a merge queue, not a person clicking merge and not the platform's native auto-merge. It only takes a PR whose reviewer statuses and CI are green, tests a batch of them together, then lands each one.

A verdict isn't a number you can trade against speed, and the standards shape what reaches the reviewer. Work bigger than one small PR starts with a design (problem, end state, proposal, risks, alternatives) approved before any code. Each PR is held to 1,500 changed lines and 50 files, unless I override that, and names its place in the plan, and a defect fix leaves a test that fails first. Same guardrails I'd want on a human team, for the same reason: they make real review possible.

## A decision becomes a ruling, not a prompt edit

The paper's Evolution Agent fixes a recurring failure by editing a prompt or a tool. In a company, when the same argument keeps coming up in review, you write down a decision. In the product repo, decisions live in rulings ledgers, and reviews check against those files, not against any session's memory. A new ruling lands in its own docs change. Since November 16, an engineering ruling is decided by the principal engineer alone and recorded on the PR. A ruling that touches coaching goes to a vote of three, and every dissent is logged with its reasoning. (Until the third voter is wired up, that means the two reviewers have to agree.) If no majority forms, the question comes to me. I can still overrule a majority, and ledger entries are never admin-merged.

That's slower than an agent editing its own instructions, on purpose. The rule that governs the next thousand reviews should be harder to change than any one of them.

## A failure becomes a mechanism

A company's version of the paper's history is the blameless postmortem. TigerMom's postmortem template asks for five whys down to the systemic cause, and it says outright that each action item is "a durable mechanism (code, test, config), not a reminder." The standard template it ships to product repos adds that a postmortem names systems, decisions and missing checks, "never a person or session as the cause," and that every action item is a tracked issue. A prompt line saying "be more careful" is a reminder. A failing test is a mechanism.

## A change to the evaluator is scored against known answers

This is where the paper's meta-level question really applies. Sometimes the evaluator has to change. What is that change scored against?

In TigerMom, it's scored against cases, not against whether the next PR merged. The reviewer has a known-answer eval: a handful of real, already-reviewed PR heads, each with the findings a review must raise, replayed through the review pipeline to score reviewer configurations for what they caught and what they wrongly blocked. Each review rule can carry a bad example and a good one, and `tigermom rules eval` runs on every rule change. It turns those examples into cases: the reviewer must flag the bad example and must not block the good one. When a PR touches a rule file, a mutation probe selects multiple mutants for that rule file. It injects known-bad changes and fails if any survive. When the probe itself changes, a fixed sample of those mutants runs against the product repo's main before the change lands, so the checker can't quietly get weaker.

This is how the evaluation framework actually gets revised. It's the old corporate habit of testing the test. You don't get to loosen the grader because your last submission failed it.

## The human isn't removed

The paper wants no human harness engineering at all. I want less toil, with the decisions still mine. TigerMom's dashboard has a "Needs you" section listing PRs that are ready to merge, waiting on a reviewer, or blocked by CI. An agent or I can put a `hold` label on a PR. That keeps it out of the merge queue and asks for a written reason, and the dashboard flags a hold with no reason after an hour. There's an owner-only admin merge. Only I can approve it, from the dashboard, and the approval binds that exact commit. It can stand in for the reviewer gate. It never stands in for CI, and no agent can grant it. Rulings with no majority come to me. A watcher relaunches a waiting session when its PR changes, so no agent sits idle. That part is automation. The judgment stays with a person.

One honest footnote. TigerMom doesn't run this gate on its own changes right now. By my decisions on November 24 and 25, it has no PR-time CI and no PRs. A change lands with one command after the full local suite passes on the rebased head, under the same size cap. TigerMom *is* the CI. The review culture above is what the product repo runs.

## Not the end of harness engineering

The paper is right that a lot of harness engineering can be automated. Let the agents build. Evaluate how they built. That part should not stay a person in every loop.

I don't think that ends the job. A software team's harness isn't only prompts and tools. It's also how the team reflects and continuously improves: who decides what good looks like, how that evaluation framework gets revised, and who has the final word when the rules don't cover the case. Most agent harnesses miss that third step. The mechanisms those teams already use are how TigerMom does it.

Harness engineering doesn't end when a loop can rewrite itself toward a higher score. It moves to the evaluation framework, and to keeping that framework from being talked into a lower bar.
