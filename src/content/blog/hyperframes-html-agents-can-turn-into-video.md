---
title: "HyperFrames: HTML that agents can turn into video"
date: 2026-11-20
tags:
  - ai
  - web
summary: "Models already write HTML and GSAP well. HyperFrames turns that into seekable MP4s with a paused timeline, so a site intro can stay an editable project folder instead of a one-shot clip."
video: "/videos/me-launch.mp4"
videoLabel: "10-second kinetic launch for michael-gentile.github.io/me"
---

Most agent-made video still asks the model to think in frame numbers inside a React film stack. Models can do that work, but they are already fluent in HTML, CSS, and a paused GSAP timeline, and that gap is where [HyperFrames](https://hyperframes.heygen.com/introduction) (HeyGen, Apache 2.0) places its bet. You get a normal project folder of compositions that render to MP4 by seeking the timeline frame by frame, so a slow machine does not drop frames and a re-render matches the previous one. [Watch the launch](/me/videos/me-launch.mp4) for this site, or use the player above the first heading.

I built that clip while writing this note: about ten seconds at 1920×1080, large kinetic type on the site’s paper and teal from `global.css`, no captured UI under the copy. Voice is Kokoro `af_nova` at 1.5× with a local MusicGen bed under it at volume `0.12` (about −18 dB). The source sits in `hyperframes/site-intro/` next to the rest of the repo. The same idea as the [static discovery](/me/blog/helping-agents-discover-a-static-site/) post shows up here as motion: if agents author the piece as pages you can open and edit, the result stays reviewable instead of collapsing into a black-box export.

## A launch as a project folder

The brief ended up as a short pitch rather than a tour of the live site: “Are you bored? You've come to the right place. This isn't your regular blog. Just a nerd learning new things! Check out what Mike's been tinkering with.” Each line is a scene host with Newsreader at display size, an accent word in `#0F766E`, and a hard cut or colour flood into the next beat so the voice can stay the clock. Skills and `npx hyperframes check` sit around that HTML the way a harness sits around a tool call: the model proposes markup and tweens; the check refuses motion that will not seek.

Earlier passes tried homepage and blog screenshots behind the titles. They read as a faded plate with a caption stuck on top, which is the opposite of what a ten-second launch needs when the words are the product. Stripping the plates left brand tokens and type, which is closer to how I would ship a sting for this host.

## What the contract actually enforces

HyperFrames is less interesting as “HTML to video” than as a determinism contract the CLI can lint. Timed elements carry `class="clip"` with `data-start` and `data-duration`. Each composition builds one paused GSAP timeline and registers it on `window.__timelines[<id>]` after its tweens. Wall clocks, unseeded `Math.random()`, `repeat: -1`, and calling `play()` on media are out of bounds because the renderer only seeks. Opacity and transforms belong on children inside a clip, never on the timed wrapper itself. Asset paths stay under `assets/` with no leading slash. When something breaks those rules, `npx hyperframes check --json` returns a finding with a `Fix:` line instead of a mysterious bad MP4.

That is the same shape as the harness notes elsewhere on this site: the model proposes, your tools dispose. [Critical thinking when agents own the inner loop](/me/blog/critical-thinking-when-agents-own-the-inner-loop/) still owns whether the story is worth shipping and whether the mix sounds right; the check only proves the timeline is seekable.

## Remotion is still the right tool for some teams

HyperFrames’ own [side-by-side](https://hyperframes.heygen.com/guides/hyperframes-vs-remotion) is useful on purpose: same brief, fewer files and no project-sized `node_modules` on the HyperFrames side; Remotion still wins when the team already lives in React, needs Lambda maturity, or already owns a component library for film. I would not migrate a working Remotion pipeline for branding reasons alone. I would reach for HyperFrames when the request is closer to “agent, make a launch from this URL” and the people who finish the cut are happy editing HTML or using the HyperFrames desktop app.

HeyGen’s catalog music, Voice Turbo, and avatars are optional next to free local render. This film stayed on the offline path: Kokoro for VO and MusicGen-small for the bed. Signing in unlocks the catalog when you want it; the composition does not depend on that account.

## What I would wire next

In this repo I would keep `hyperframes/site-intro/` beside the post, treat `public/videos/me-launch.mp4` as the Pages-served deliverable (frontmatter `video` mounts the player on the post page), run `npx hyperframes preview` before any delivery render, and treat `check --json` like a unit test for motion. PR→video and chart paths in the docs are the next interesting extensions on the same contract with a different source.

The contract is still easy to break if you paste live-playback demos into a seekable project. Local MusicGen is slower and rougher than a catalog bed. Quality still tracks the agent plus review, which is the same outer-loop problem as any other harnessed session.

## Sources

- [HyperFrames introduction](https://hyperframes.heygen.com/introduction)
- [HyperFrames vs Remotion](https://hyperframes.heygen.com/guides/hyperframes-vs-remotion)
- Related: [Static sites: helping agents discover yours](/me/blog/helping-agents-discover-a-static-site/), [Critical thinking: when agents own the inner loop](/me/blog/critical-thinking-when-agents-own-the-inner-loop/)
