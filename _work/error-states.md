---
title: Designing for when things go wrong
summary: A framework for error, limit, loading, and empty states, so the most frustrating moments in a product still tell people what happened and what to do next. Applied across both the individual and enterprise experiences.
year: 2026
role: Interaction design, edge cases, front-end fixes
team: PMs and engineers across desktop and web
tools: Source code, AI coding tools, Figma
order: 3
tone: stone
---

## The problem

Most design work focuses on the path where everything goes right. The moments where something fails, a limit is hit, or there's nothing to show yet usually get designed last, by whoever happens to be closing the ticket. In a product that spans desktop and web, that adds up to dozens of slightly different ways of saying “something went wrong,” and most of them don't say what to do about it.

These are the moments when people are most frustrated, so they deserve the most care, not the least. And fixing them one at a time wasn't working: a single ticket could take weeks to get picked up.

## How I approached it

Start with an inventory, not a style rule. I got the PMs and engineers on each surface to list every failure and edge case they owned, and pulled the actual states out of the source code with an AI coding tool instead of hunting through screens.

Every one of these states needs the same three things to design well: what the person was doing, what went wrong, and where they are when it happens. Once those are clear, the pattern is simple. Say what happened in plain words, say why if it helps, and end on something they can do.

## What I made

Placeholder: one line on the inventory and the framework doc.

<div class="figs">
  <figure><div class="frame"><div class="ph" data-tone="stone"><span>Image placeholder</span></div></div><figcaption>Placeholder: a limit message that says which limit you hit.</figcaption></figure>
  <figure><div class="frame"><div class="ph" data-tone="clay"><span>Image placeholder</span></div></div><figcaption>Placeholder: empty states that point somewhere.</figcaption></figure>
</div>

Some examples of what came out of it:

- **Usage limits** that tell you which limit you actually hit, instead of one generic “quota exceeded”
- **Long-running responses** that pause at a time limit with a clear choice to continue or retry, instead of just stopping
- **Loading states** with about 200 messages, so the wait while the app starts up says something useful
- **Empty states** that are different for “you haven't made one yet,” “nothing matched your search,” and “you haven't saved anything,” because those are three different situations

Later I did a full pass on empty states across both the individual and enterprise experiences. The two have different people and different starting points: someone trying the product on their own, and someone whose admin set it up for them. An empty screen should point each of them to the next step that makes sense for where they are.

For one settings area, I skipped the ticket and changed the source code myself: simplified the layout, turned a confusing toggle into a clear button, and added a warning that shows up before you run into a usage limit instead of after.

<div class="figs figs--wide">
  <figure><div class="frame"><div class="ph" data-tone="moss"><span>Image placeholder</span></div></div><figcaption>Placeholder: the settings redesign, before and after.</figcaption></figure>
</div>

## Outcome

Placeholder: how teams use the framework now, and anything measurable (for example, fewer one-off reviews).
