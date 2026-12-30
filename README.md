# renderer

Renders the compositions in `job/`: two short vertical reels calling for testers of [Edgepad](https://github.com/akshit-bansal11/edgepad). This repository only renders; the master copy of the scenes and scripts is kept elsewhere and copied into `job/`.

## What is in `job/`

| File | Job |
| --- | --- |
| `scenes.js`, `index.html` | every beat of both reels; a still is the same function as a film frame |
| `scripts/a.json`, `b.json` | the spoken lines, and the voice the film uses |
| `ui/`, `brand/`, `NOTICE` | Edgepad's UI renderer and the Lato font, with their licences |
| `voice.py`, `music.py` | the narration and an original music bed |
| `stills.py`, `compose.py` | stills and contact sheets; the composition for one shape |

## Running

Actions, `render`, Run workflow. Nothing runs on push.

- `preview`: stills, contact sheets and voice samples, in one job.
- `render`: one reel (`a` or `b`) at 9:16, 3:4 and 16:9, 30 fps. **Not yet run, so untested.**

## The daily limit

`limits.json` allows 60 Actions minutes in any 24 hours. Before any other job, `scripts/guard.py` adds up the real time of every job of every run here in the last 24 hours (failed, cancelled and re-run attempts included), adds the worst case of the run asked for (the sum of its jobs' `timeout-minutes`: preview 12, render 48), and stops the run if that is over 60. It also refuses when it cannot read the API. Runs are queued one at a time. Its arithmetic is checked first (`python scripts/guard.py --self-test`).

Two limits of this: a deleted run is no longer counted, and anyone able to edit the workflow or `limits.json` can lift the limit.
