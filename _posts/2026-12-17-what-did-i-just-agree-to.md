---
layout: post
title: "What did I just agree to when I said “continue”?"
date: 2026-12-17
description: "A few tips on negotiating with the agent holding your project hostage."
tags: [agents, ai-engineering, tooling]
color_scheme: light
image: /assets/images/20261217/cover.jpg
---

<figure>
  <img src="/assets/images/20261217/cover.jpg" width="1280" height="640" alt="A little robot delivers a ransom note that says “SEND MORE TOKENS” and a photo of a project folder tied to an office chair.">
</figure>

Sometimes I have to go back and read my own reply to find out what I just asked an agent to do.

I’m in the middle of something when an agent working on another project needs an answer. I read the first sentence of the suggested reply, skim the rest, think “eh, it’s probably fine” and hit Enter.

I know better. I could break something or make more work for myself. But we’ve spelled out the job in `PROJECT.md` and put real constraints on the agents and their harnesses. They’re staying on task.

Probably.

Besides, if I spend the afternoon confirming it’s doing exactly what I asked, how much time did I save automating it?

The more I automate, the more I rely on [automated checks]({% post_url 2026-10-09-why-agents-skip-steps %}#while-it-runs). The first thing I see might be a diagram. “Hang on. When did we decide we needed a second database?”

## How did we get here?

I collect agent sessions across the tools I use. I paid for the tokens. I’d like to learn what I missed by delegating the work. If that helps the agents make better decisions, finishing jobs with fewer mistakes and fewer tokens could put more projects within reach on my setup.

While building my OpenCode history reader, Codex tested something I wouldn’t have thought of.

Say an agent cancels a batch resize, changes the image dimensions and runs it again. The game builds. I’m not even at the computer.

A week later, half the images are the wrong size. Did the first job keep running and overwrite the second one’s work? How would I tell from the session history?

Codex had OpenCode start a little program that waited for a signal to write a file. When Codex interrupted the session, OpenCode reported the shell’s status as `killed`. Sounds good to me.

<figure>
  <img src="/assets/images/20261217/still-running.webp" width="1152" height="384" loading="lazy" alt="The monitor says “shell: killed” while a little wind-up robot keeps writing.">
</figure>

But Codex noticed Windows was still holding on to the test directory and went looking. The shell and the program were both still running. Codex gave the signal. The program wrote the file.

Our reader flagged the discrepancy. Outside Codex’s sandbox on the same machine, the command stopped just fine. Inside, Codex found a workaround for the test.

I’m glad it caught that on its own. Until I reread the conversation, all I’d gotten out of it was “something’s acting up on Windows.”

## Keep going

The AI providers must love suggested replies. What a great way to spend tokens on something you never intended to do. Mine started with:

> Keep going with OpenCode qualification.

“Sure.” The next sentence was:

> Isolate why taskkill stalls in the sandbox and test the Job Object workaround with nested processes using a disposable profile and offline provider.

I couldn’t have told you what a Job Object was. I sent it. A couple of updates later I’m wondering what the hell WMI (Windows Management Instrumentation) has to do with reading chat histories.

<figure>
  <img src="https://c.tenor.com/rK0vIbJjb9MAAAAd/tenor.gif" width="640" height="360" loading="lazy" alt="Hal sets out to change a light bulb and winds up working on the car in Malcolm in the Middle.">
</figure>

The server was going to run on Linux. I was on Windows doing backups. I suggested trying the Linux build under WSL. It passed twice without the workaround. The actual server was still untested.

## The “f\*\*\* this” factor

I’ve described reverse engineering as the fine art of avoiding the FTF. When a problem starts looking like more work than I bargained for, I’ll take a break or grit my teeth and keep at it until it beats the crap out of me. Eventually I reconsider.

It’s harder to spot with agents. I can keep saying “continue” long after I’ve lost interest. And we *were* making progress. The more we narrowed down the Windows problem, the less I cared about solving it.

<figure>
  <img src="/assets/images/20261217/one-more.webp" width="1152" height="384" loading="lazy" alt="A monkey’s paw pulls the handle of a slot machine. The reels read Continue, Okay, Maybe.">
  <figcaption>Maybe it’ll all come together on the next one.</figcaption>
</figure>

## Assume best intent

An old boss of mine used to say that. Six months ago the models and harnesses I used were easier to sidetrack. I got used to stepping in. Now I often talk an agent out of something I’d have wanted it to do had I understood why.

<figure>
  <img src="/assets/images/20261217/negotiation.webp" width="1152" height="576" loading="lazy" alt="A developer and a robot agree to qualify OpenCode. One pictures inspecting a transcript, the other a big red stop button.">
  <figcaption>We’re both perfectly happy with “qualify OpenCode.”</figcaption>
</figure>

I used to dump everything in a recovery folder and start over. On more and more projects I can’t afford to do that even once.

## How to pull the handbrake

<figure>
  <img src="/assets/images/20261217/handbrake.webp" width="1152" height="528" loading="lazy" alt="Pulled over at a fork in the road, the developer and robot point to different spots on the same map.">
</figure>

Here’s how I work through it now:

1. **Pause the work.** “I’ve lost the thread. Hold off while we talk. I’ll tell you when to pick it back up.” Otherwise “okay, I follow” can turn into “okay, go do that.” Check anything already running separately.

2. **Ask one question.** “What’s your understanding of what we’re trying to accomplish?” Follow up until you can explain it back. “It sounds like you see stopping the programs as part of the job. What am I missing?”

3. **Give your version.** “I thought we were trying to find out what we could trust in the history.” Mention what gave you pause. “When I saw WMI I couldn’t see how that fit.” Leave it there.

4. **Compare notes.** Did you miss a requirement? Why does it matter now? If you expected to be further along, say so. “What have we learned that changes what we should do?”

5. **Work out a first step together.** Once you agree on the goal, decide what would count as progress next time you check in. For research, ruling out one explanation might be enough.

For that second database, I’d open a separate chat with access to the work and its history. “Walk me through how we ended up with two.” That investigation might be the whole next job.

You sit down with another engineer to change their mind. Five minutes later you’re saying, “Oh, *that’s* why you did it that way.”

It feels odd doing that with software. But these things were trained on conversations, and I’m always glad when an old trick works on a new system.

So the next time you catch yourself thinking, “How the hell did we get from reading chat histories to figuring out why WMI won’t talk to us?” take a beat and ask. See where that gets you.
