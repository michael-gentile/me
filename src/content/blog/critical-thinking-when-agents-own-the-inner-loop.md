---
title: "Critical thinking: when agents own the inner loop"
date: 2026-11-04
tags:
  - ai
summary: "Agents can run investigate–implement–verify before you look. The scarce skill is the outer loop: hypothesis, evidence, and answerability. Notes on Addy Osmani’s framing, mapped to harness and graph."
---

Critical thinking used to mean approaching new information with curiosity and a little skepticism—hear more than one view, then decide what you believe. That definition still holds. What changed is the *forcing function*. When most of the day’s work runs through agents, nothing in the default path makes you stop and think. The gap between question and answer used to be where judgment lived. Now it is often measured in seconds, and the answers are fluent enough that a second look feels optional.

[Addy Osmani](https://x.com/addyosmani/status/2117512471930167377), writing from the Claude Code team at Anthropic, put this without asking anyone to use agents less. He is a fan of the tools. So am I. The point is narrower: if you do not build critical thinking into the day on purpose, the workflow will not supply it for you. You still have one pair of eyes, even when many sessions are running.

This note is a response to that piece—overlapping on purpose—and a map onto the layers I already care about here: [prompt, context, harness, loop, and graph](/me/blog/prompt-context-harness-loop-graph/). Agents own more of the *inner* loop. Critical thinking is how you stay answerable for the *outer* one.

## Offloading, deferral, surrender

Addy describes a spectrum that matches what I see in my own sessions.

At the top is **cognitive offloading**: you hand a task to an agent and keep ownership of the result. That is the healthy default for busy days. In the middle is **deferral**: the tool’s output becomes the next input, and the result stops being a hypothesis you might reject. At the bottom is **cognitive surrender**—a term from Steven Shaw and Gideon Nave—where the model’s words quietly become yours and checking feels unnecessary.

The slide is gradual. You read the last answer carefully, so you skim the next. You scan the skeleton of the one after that. Then someone asks about a line and you cannot explain it, even with the agent open. That is how **cognitive debt** and **comprehension debt** accumulate: the codebase looks clean, the tests are green, and the shared mental model is empty until a hard change exposes it.

It is impossible to hold a full modern codebase in your head. Rebuilding understanding on demand for a slice is fine. The failure mode is not “I asked Claude to explain this module.” It is “I shipped it and I still could not say why it is that way.”

Where being wrong is cheap—three similar hotels for a recording—delegate freely. Where someone else lives with the consequences—money, career advice for kids, what ships to users, whether a change is safe—keep the reasoning. That split is taste and ethics as much as process.

## Agents own the inner loop

In the [agent stack note](/me/blog/prompt-context-harness-loop-graph/), the *loop* is sample → maybe a tool → append → repeat until a stop condition. The *harness* is parse, gate, log, and frozen tests around a single sample. The *graph* is which of those nodes are allowed to run.

Give an agent tests, a browser, or a deploy preview, and it can change code, run verification, read the failure, and try again before you have looked at anything. Boris Cherny’s line—give Claude a way to verify its work—is the same idea. Generation got cheap. Being sure you are right is the bottleneck.

That is also where surrender sneaks into verification. “Is there evidence for this conclusion?” collapses into “Did the check turn green?” Agents write tests as easily as features. A test that shares the feature’s mistaken assumption will pass. A green check proves one property. It is easy to imagine it covers everything.

When a check goes green, ask what it proved. Then ask what it did not. Define “verified” before you start, because afterward you will rationalize whatever happened. Prefer a tangible finish line: a failing test that now passes, a screenshot, a log, a trace—not “it looks done.” When a session finishes, look at the command and its output before you read the summary. Summaries are where surrender hides.

The harness and graph posts on this site are about *machines* that refuse `send_email` or guest rent. Critical thinking is the human twin: refusing to treat a green CI run, or a confident agent report, as the whole story. Tools that gate dangerous actions do not replace the person who has to defend the change.

## Questions that slow the surrender

Addy’s updated checklist is worth keeping close. I restated it in language I would actually say to myself:

1. **Did I form a hypothesis before I asked?** Even a bad guess. Once a fluent answer arrives, other possibilities get hard to imagine. If you have nothing, ask for a blind-spot pass: give the model what you know and have it find what you do not.
2. **Am I asking it to help me think, or to think instead of me?** Both are allowed. Confusion is the failure.
3. **What would have to be true for this to be wrong?** Then go check that, not the model’s self-rated confidence.
4. **Have I heard a real counterargument?** Ask another model—or the same one in a hostile role—to argue the other side when the question is open.
5. **Would I bet on this in front of the person who has to maintain it?** That is the bar for answerability on code and on documents.

Active reading is the same habit applied to long agent plans: look for missing context and defaults; stress the design (“what if traffic is 10×?”); treat the agent as a whetstone, not a replacement. Passive reading of fluent prose feels like understanding the way watching a polished conference demo feels like knowing how to build the demo. It is not.

For a big diff, read it as if an intern wrote it. Ask what decisions the agent made for you: defaults, scope cuts, which requirement won when two conflicted. Ask it to list assumptions. Quiz yourself on a few lines. Some teams only merge after they pass a quiz the agent appends to the report. That sounds theatrical until you fail the quiz once.

## Intent, volume, and the orchestration tax

Quality still depends on the front of the task. A vague request used to get challenged by a colleague. An agent often fills the gaps and returns something that looks finished while the idea is still fuzzy. Addy calls that **intent debt**. Nobody else can pay it down for you. A prompt is a reflection of how clearly you understand the problem. Write the brief in your own words—audience, out of scope, definition of done—before you ask for help. If a second round of corrections is not landing, rewrite the prompt instead of tweaking adjectives.

Be careful what you feed the next session. Passing only summaries from agent to agent is how the third session never sees the original document.

Then be honest about volume. The **orchestration tax** is the gap between what agents generate and what you would put your name on. If finished work piles up faster than careful review, another parallel session does not help. Tighten automated checks so less needs you, or slow down. When you produce more than you can stand behind, you are no longer reviewing. You are hoping.

I have written about [tool calling](/me/blog/the-model-does-not-get-send-email/) and [untrusted webpages](/me/blog/the-webpage-is-untrusted-input/) as process problems: the model proposes, your code disposes. Critical thinking is the same pattern one layer up. The agent proposes a design and a green suite. You dispose—approve, reject, or redirect—and you own the verdict.

## What better models will not take off your plate

It is fair to ask: if models keep improving at catching what I would catch, why keep the skill?

Detection can and should move into agents. Accountability cannot. Someone is still responsible for what ships. How much to trust an agent on a given task is itself a judgment call, and calibration requires reviewing work as the failure modes change. Anthropic’s research on its own engineers has named the trap: supervising Claude can require the coding skills that overuse might atrophy.

What a better model will not settle for you: what you are building, why it is worth it, who it hits, and what you are willing to sacrifice. An agent can help you work those through. The answers remain yours.

You may offload the work and much of the auditing. You may not offload the accountability.

## Practices that keep you in the game

You do not need every ritual every day. Plug in what fits.

Once a week, write a bit of code—or do one real task—without an agent, something that would hurt if you forgot how. Once a month, write down what you have stopped doing and decide which of those you are willing to lose. If a phrase or idea sits above your comprehension, learn it instead of pasting a one-line gloss. Schedule real review as a line item; pretending it is free is how teams skip it.

Skills you stop exercising go away faster than you expect. Keep the ones you are not willing to surrender.

## What to bring into the next session

Be intentional. An agent can quiz you, interview you, and show evidence—only if you ask.

Be honest about where you sit on the spectrum. If you cannot explain the answer even with the agent’s help, you have surrendered it.

Have a hypothesis before you ask. A green check means one thing; name what it checked and what it missed. Read what ran and what returned before you read the summary. Notice which decisions the agent made for you. Craft the prompt as if it were a claim about the problem. Set a bar: if you would not put your name on it, it does not go out.

Before the next non-trivial ask, write down what you think will happen. After the agent finishes, write down one thing it did not check. See whether that changes how you read the output.

Think independently. Ask better questions. Take responsibility for the outcome. Agents can own the inner loop. The outer loop—decide, verify, approve, redirect, own the consequences—is still yours.

## Sources

- [Critical thinking when agents do the work](https://x.com/addyosmani/status/2117512471930167377) (Addy Osmani)
- Related: [Agent stack: prompt, context, harness, loop, graph](/me/blog/prompt-context-harness-loop-graph/), [Tool calling: the model does not get send_email](/me/blog/the-model-does-not-get-send-email/)
