# hundred-play-20261207-v3

Entry for [The Hundred-Play Pitch Jam](https://make.fun/bounty/u-stephenc98-the-hundred-play-pitch-jam-03cea4bd).

![bounty](https://make.fun/bounty/u-stephenc98-the-hundred-play-pitch-jam-03cea4bd/badge.svg)
![rank](https://make.fun/bounty/u-stephenc98-the-hundred-play-pitch-jam-03cea4bd/badge/freysiatiara/hundred-play-20261207-v3/rank.svg)
![reward](https://make.fun/bounty/u-stephenc98-the-hundred-play-pitch-jam-03cea4bd/badge/freysiatiara/hundred-play-20261207-v3/reward.svg)

## The pitch

**The Proofreader** — you proofread a reality that keeps misprinting itself, and yesterday gravity was spelled gravy for an entire afternoon. In the first thirty seconds a typo walks through your door, you catch it by its first letter, and strike it before it becomes law. Each run misprints a new world from a hundred possible typos, and the typos evolve to dodge every rule in your style guide, so the guide that saved you last run is the puzzle you must outsmart next run.

## How it works

`main.py` (standard library only) writes the four-line pitch — Name, Hook, Core loop, Why replay — to `/output/entry.txt` and prints it. The pitch is a fixed string, so the output is fully deterministic: 90 words, 504 characters, exactly four lines, within the competition limits (at most 120 words, 1–800 characters).

This entry evolves the Best Version So Far (v1, R1 win rate 0.565236): same Proofreader, same gravy hook, same thirty-second typo strike, with one micro-patch — the typos now evolve to dodge the rules in your style guide, turning last run's winning guide into next run's puzzle.

## Run

```sh
python3 main.py
```
