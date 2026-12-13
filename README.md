# Vivian Haydon

Generative media, an agent, 3D to music and everything in between<br>
The space between creating and making software is the most interesting thing I've ever done

## Things I've built

- **My first upstream contribution: a fix in the DaSiWa node pack for ComfyUI.** A pack update broke API workflows
  that used its RTX Upscaler node. My smoke test caught it, I filed
  [the issue](https://github.com/darksidewalker/ComfyUI-DaSiWa-Nodes/issues/24), the maintainer asked for a PR, and
  [my fix](https://github.com/darksidewalker/ComfyUI-DaSiWa-Nodes/pull/26) was merged.
- **On-Model, my local generative media pipeline.** A Python engine around ComfyUI: graph templates and recipes field-tested to send
  ComfyUI exactly the same graph as the workflows beside them, provenance that names every model file by its hash, and the curation
  tools I judge every render in. Not public yet.
- **Pip, my second local agent.** The first taught me how not to build an agent harness. A small local LLM helper for my studio. When a probe caught it inventing tool results, one honesty rule took that from 5 of 29 answers to 1 of 58.
- **keep_alive, a rhythm game sketch.** On-rails rhythm action built in a day on my own song: every hit lands on the
  next 16th note as a sound inside the song.
- **Pip-Amp (in progress).** My own music player, built as a real product.

## Desktop pets: a postmortem

I didn't want to mess with Java at the time, so I picked a [Qt fork](https://github.com/vivianhaydon/Shijima-Qt) of
the standard Shimeji desktop pet. I knew Qt as a cross-platform frontend; I didn't know the fork was outdated, and most glaringly,
that the original author had archived it. I was naive to think I could solve something that someone far more
experienced saw as a spike that became a dead end.

I didn't see it until I saw how broken it was: it wasn't that I couldn't fix it, it was a dead end and wasn't worth it.

What it taught me: reach first before building my own thing, and look for the common convention and shape. Research the
modern lane instead of going off old knowledge. Most of all, own a mistake. It was also the first thing I ever sent to
someone that ran on another computer, so despite being a failure, it was a great teaching moment.

## How I work

In the beginning, agents did a lot. Now I plan, I steer, and I can explain every decision; I keep architecture decision
records (ADRs) for exactly that reason, 25 of them for Pip-Amp alone. Agents research and write code. I let them push
back lightly when I try to bend or break convention where the departure isn't worth it, because something functional
and sturdy is more sound than something special.

I build top down by nature, but I've been learning conventions, systems and processes so I can start to work bottom up
too.

## Where I'm at

I don't write code by hand; I design, specify, review and test it, and I'm learning to read it line by line. I never
got past hobbyist at writing code myself. I read every diff before it's committed, and my agent is set up to break down
the parts I'm weak on so I learn from them.

I haven't worked in a traditional software job yet. The practices I use (commits, review before merge, field tests,
decision records) I've run on my own projects, not on a team.

## Find me

- X: [@vivianhaydon](https://x.com/vivianhaydon)
- Bluesky: [vivianhaydon.bsky.social](https://bsky.app/profile/vivianhaydon.bsky.social)
