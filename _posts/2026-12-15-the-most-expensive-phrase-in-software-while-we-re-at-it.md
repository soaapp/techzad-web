---
title: "The most expensive phrase in software: \"while we're at it\""
author: Ali
---

A ticket arrives to fix a typo on the checkout button. The change takes four minutes. Three weeks later, the checkout page is still in review, now carrying a redesigned layout, a new analytics event, and a refactored payment helper that nobody asked for. The typo, somewhere in there, did get fixed.

This is the quiet arithmetic of "while we're at it." Four small words that feel like thrift and behave like debt.

## Why it sounds so reasonable

The logic is genuinely appealing. We are already in this file. The context is loaded in our heads. Opening the same code again next week will cost us the ramp-up all over again. So we batch the extra work now and save ourselves a trip.

This does not imply bad judgment. In many cases, bundling truly is efficient. The problem is that we tend to notice the saved trip and forget the costs we just created.

## What the phrase actually buys you

- **A bigger blast radius.** The typo fix touched one line. The bundle touches twelve. When something breaks in production, you are no longer debugging a one-line change, you are bisecting an afternoon of good intentions.
- **A harder review.** A reviewer can verify a typo in seconds. A reviewer faced with a typo plus a refactor plus a new event either spends an hour, or waves it through. Neither outcome is the one you wanted.
- **A blurred intent.** Six months later, the commit history says "fix checkout button." Nobody will ever guess the payment helper changed inside it. The record of why no longer matches the record of what.
- **A moving finish line.** The original task was done in four minutes. The bundle has no natural end, because there is always one more thing you are already at.

## The incentive underneath

It is worth being fair here. Engineers reach for "while we're at it" partly because our systems punish small, frequent changes. If every deploy is slow, every review is a negotiation, and every context switch is expensive, then batching is a rational response to real friction.

So the phrase is often a symptom, not a character flaw. When shipping one line is cheap and safe, the urge to pile on quietly disappears. When shipping is painful, people hoard changes the way you hoard errands before a long drive.

## A lighter way to work

- **Name the extra as its own task.** The moment you think "while we're at it," write a separate ticket instead. You lose nothing. The idea is captured, and the current change stays honest.
- **Ship the small thing first.** Fix the typo, merge it, then open a fresh branch for the refactor. Two clean stories beat one tangled one.
- **Let the cost of change drop.** Faster pipelines and lighter reviews remove the pressure to bundle. Fix the friction, and the hoarding instinct fades on its own.

But is the saved trip ever worth the tangled history it leaves behind?

## The real trade

"While we're at it" trades a small, certain saving today for a diffuse, uncertain cost later. Our brains are very good at seeing the first and very bad at pricing the second. That asymmetry is exactly why the phrase keeps winning arguments it should lose.

The discipline is not to refuse the extra work. The idea might be excellent. The discipline is to give it its own name, its own change, and its own review, so that each decision can be judged on its own.

Small changes are not a lack of ambition. They are how ambition stays legible.
