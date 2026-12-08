---
title: Scaling design judgment with AI
summary: "A voice and tone system for both UI and AI responses, turned into tools teams can use on their own: a copy assistant, a content review flow, and a writing skill inside the product's own agent. Teams get consistent copy without waiting on a designer."
year: 2025–2026
role: Design systems, AI tooling, content design
team: Design, product, and engineering across the product
tools: Surveys, style guides, AI agents
order: 4
tone: sand
---

## The problem

There were far more teams shipping product than there were designers to review their work. Every screen, error, and AI response involved small judgment calls about how the product should sound and behave, and reviewing them one by one wasn't going to scale.

The question wasn't how to review faster. It was how to put that judgment in the hands of the teams doing the work, so they didn't have to wait on me.

## The foundation: a voice and tone system

You can't hand off judgment you haven't written down. AWS Quick needed to sound like itself, not like a standard AWS console, and it had two very different kinds of words to get right: the copy in the interface, and the responses the AI writes on the fly.

I ran a personality survey with leadership and users to find the voice instead of inventing it. The results were clear: serious over playful, professional over friendly. That shaped a principle I kept coming back to. For an AI product, personality doesn't come from adding adjectives or enthusiasm. It comes from being smarter and more helpful.

From that I wrote a voice and tone guide for the interface, and a separate one for the AI's own responses, with examples for each surface.

<div class="figs">
  <figure><div class="frame"><img src="{{ '/assets/img/portfolio/Quick_Brand_Survey_Results.png' | relative_url }}" alt="Summary of the brand personality survey results"></div><figcaption>Placeholder caption: what the personality survey told us.</figcaption></figure>
  <figure><div class="frame"><img src="{{ '/assets/img/portfolio/Quick_Brand_Tone_Examples.png' | relative_url }}" alt="Before and after copy examples in the new voice"></div><figcaption>Placeholder caption: before and after examples.</figcaption></figure>
</div>

## Turning it into tools

A guide only helps if people use it at the moment they're making a decision. So I turned it into tools that sit where the work happens.

**A copy assistant.** An AI agent built on the voice guidance that writes ready-to-ship copy from a design screenshot, a text file, or a plain description. Teams use it on their own, and other teams started using it as the reference for their own AI agents' tone.

<div class="figs figs--wide">
  <figure><div class="frame"><img src="{{ '/assets/img/portfolio/Quick_UX_Agent_Output_Example.png' | relative_url }}" alt="The copy assistant generating copy for a design"></div><figcaption>Placeholder caption: the copy assistant at work.</figcaption></figure>
</div>

**A content review flow.** A step that runs before the copy assistant and checks a design against the guidance first, so problems with naming, structure, or what a screen is asking of someone get caught before anyone polishes the words.

**A writing skill inside the product's own agent.** The same judgment, built into the assistant that customers and teams already use, so it can write in the product's voice without a separate tool.

The review flow and the writing skill are both early. They're in use and being piloted, and I'm still learning where they help and where a person still needs to make the call.

## Outcome

Placeholder: a sentence or two on consistency across the product, turnaround, and what you've learned from the pilots so far.
