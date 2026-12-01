---
layout: post
title: "Automation Should Lose Ties"
date: 2026-11-16
categories: [engineering, engineering-leadership]
tags: [Automation, Product Engineering, Systems Design]
description: "Three small bugs from one month on a side project, and the rule they share: when software and a person disagree, the person who looked last wins."
author: martin
image: assets/images/automation-should-lose-ties.jpg
featured: false
hidden: false
comments: true
---

Three things went wrong on a training app I build this month. None of them were crashes. All of them were software being confidently helpful in the wrong direction.

## The repair job that argued with a user

We had a nightly job that "healed" missing workouts: if a planned session wasn't on someone's watch, it put it back. Then one athlete's sessions kept failing to sync, and when we dug in, they had deleted them on purpose. The watch doesn't say who removed a workout, so the job assumed every gap was a bug.

It wasn't repairing anything. It was overruling them every night.

## The auto-fill that wouldn't stay fixed

An internal tool pre-fills race details from the web: name, date, venue, cutoffs. Useful, and sometimes wrong. The first version let a later refresh quietly put the old value back after a person had corrected it. The rule we wrote down: auto-filled values are defaults, every field stays editable, and a refresh never overwrites a human edit unless someone asks it to.

## The 0.44 minutes

The planner measured a week from each workout's steps, 33.56 minutes for one run, but counted a protected session by its stored, rounded value, 34. The week looked 0.44 minutes over budget, so the fitter could drop an entire session to make it fit. The code fix was boring: one unit on both sides.

The repair was the interesting decision. The obvious move was to restore what had been removed. I didn't want that, because putting several weeks of missing sessions back at once creates a different problem. Instead, the plan is to regenerate affected plans from what the person actually did. Fix the bug in the code; fix the damage going forward.

## The rule

Each of these was the system treating its own output as more authoritative than the human in front of it. The rule I've landed on:

- **A gap is a decision until proven otherwise.** If you can't tell a mistake from a choice, assume choice.
- **Automation fills in; people decide.** Defaults are fine. Silent overwrites aren't.
- **Repair forward.** Restoring the past state is often not the same as restoring the right state.

When software and a person disagree about a fact, the person who looked at it last should win. Ties go to the human.
