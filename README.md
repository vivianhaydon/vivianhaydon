# Vivian Haydon

Generative media, an agent, 3D to music and everything in between<br>
The space between creating and making software is the most interesting thing I've ever done

## Things I've built

- **My first upstream contribution: a fix in the DaSiWa node pack for ComfyUI.** A pack update broke API workflows
  that used its RTX Upscaler node. My smoke test caught it, I filed
  [the issue](https://github.com/darksidewalker/ComfyUI-DaSiWa-Nodes/issues/24), the maintainer asked for a PR, and
  [my fix](https://github.com/darksidewalker/ComfyUI-DaSiWa-Nodes/pull/26) was merged.
- **Lily (`lily-live2d`), a Live2D character pack and build tools for LangCore Live2D Studio.** One full-body image split into 38 layers with no hand cutting, plus an expression script and pack builder (`tools/`, AGPL-3.0) that compute pivots and apply face-tracking fixes for any character split with the Studio's splitter. [Repo](https://github.com/vivianhaydon/lily-live2d) and [live browser demo](https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=vivianhaydon/lily-live2d).
- **On-Model, my local generative media pipeline.** A Python engine around ComfyUI: graph templates and recipes field-tested to send
  ComfyUI exactly the same graph as the workflows beside them, a record of which models made each render, and the curation tools I judge them in. Not public yet.
- **Pip, my second local agent.** The first taught me how not to build an agent harness. A small local LLM helper for my studio. When a probe caught it inventing tool results, one honesty rule took that from 5 of 29 answers to 1 of 58.
- **keep_alive, a rhythm game sketch.** Built in a day around one of my own songs.
- **Pip-Amp (in progress).** My own music player, built as a real product.

## How I work

In the beginning, agents did a lot. Now I plan, I steer, and I can explain every decision; I keep architecture decision records (ADRs) for exactly that reason. Agents research and write code. I let them push
back lightly when I try to bend or break convention where the departure isn't worth it, because something functional
and sturdy is more sound than something special.

I build top down by nature, but I've been learning conventions, systems and processes so I can start to work bottom up
too.

## Where I'm at

I don't write code by hand; I design, specify, review and test it, and I'm learning to read it line by line. I never
got past hobbyist at writing code myself. I read every diff before it's committed, and my agent is set up to break down
the parts I'm weak on so I learn from them.

I haven't worked on a software team yet, and I'd love to: learning by doing alongside others, toward a common goal, is the next step I want to push myself into.

## Find me

- X: [@vivianhaydon](https://x.com/vivianhaydon)
- Bluesky: [vivianhaydon.bsky.social](https://bsky.app/profile/vivianhaydon.bsky.social)
