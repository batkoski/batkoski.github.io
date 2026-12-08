---
title: Launch flows, built in code
summary: "A reusable pattern for partner and promo launches: landing page, sign-up, connecting a service, and activation, including what happens when someone isn't eligible. The first one went from design to merged code in about two days. It's since carried launches for telcos, a bank, a conference free trial, and an ad platform campaign, each faster than the last."
year: 2026
role: Product design, user journeys, front-end build
team: PMs, a design lead, engineering reviewers
tools: Figma, HTML/CSS, code review
order: 1
tone: clay
---

## The problem

Launch offers don't wait for a sprint. A partner deal, a conference promo, a limited-time trial: each one shows up with a date attached and a lot of small decisions nobody has made yet. Who's eligible? What do they see once the offer is active? What happens if they aren't eligible, or sign-up fails halfway through?

The usual path was design, then a handoff to engineering. Engineering was already stretched, so the handoff was where things stalled. And every launch started from scratch, even though most of them needed the same pieces.

## How I approached it

I started by mapping every path a person could take before drawing anything, including the unhappy ones:

- someone arrives from a partner's link and reads the offer
- they sign up and connect a service
- they see a clear confirmation that the offer is active
- they turn out not to be eligible
- something goes wrong partway through, and they need a way forward
- they show up after the offer ended

The ineligible path mattered most. The easy version is an error page. The better version is a fallback: if someone doesn't qualify for the offer, they land in a standard trial instead of hitting a dead end. They came to try the product, so the flow should still let them try it.

I also asked what was actually new. The existing landing page template already worked, so redesigning it would have been a nicer version of something that worked, not something that helped the launch. I put the design effort into the offer and every state around it.

## What I made

Placeholder: one or two lines on the Figma file and how the screens were tagged as new, updated, or unchanged against the existing page.

<div class="figs">
  <figure><div class="frame"><div class="ph" data-tone="clay"><span>Image placeholder</span></div></div><figcaption>Placeholder: landing page on desktop and phone.</figcaption></figure>
  <figure><div class="frame"><div class="ph" data-tone="sand"><span>Image placeholder</span></div></div><figcaption>Placeholder: activation, not-eligible fallback, and offer-ended states.</figcaption></figure>
</div>

Then I built it. The page, its strings, the responsive rules for tablets and small phones, and a launch flag so it could ship dark and turn on when the offer did. Engineers reviewed the code like any other change, and I worked through their comments the same way.

<div class="figs figs--wide">
  <figure><div class="frame"><div class="ph" data-tone="stone"><span>Image placeholder</span></div></div><figcaption>Placeholder: the full flow, from first visit to an active offer.</figcaption></figure>
</div>

## From one-off to system

The first launch took about two days from design to merged code, without an engineer doing the build. Because I'd built it as a pattern instead of a single page, the next one was mostly a content swap, and the one after that went from request to a working flow in an afternoon.

Since then it's carried launches for a telco partner in Mexico, a bank in Australia, a telco partner in Malaysia, a conference free-trial launch, and an ad platform's email campaign. Each one went faster than the last.

Along the way I proposed one reusable tagline for generic promos, so we weren't rewriting the same promise for every launch. The things that change from launch to launch, like the partner and the offer, are the only things that get new design work.

## What I'd do differently

On the first launch, I fully built one direction before getting a design lead's read on it, and it got replaced by a lighter option. Now I get a direction check on the Figma options first, then build.
