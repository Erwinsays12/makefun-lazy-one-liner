[![make.fun](https://make.fun/badge/u-pad1221-the-funniest-lazy-one-liner-f1153ad7.svg)](https://make.fun/c/u-pad1221-the-funniest-lazy-one-liner-f1153ad7)
[![rank](https://make.fun/badge/u-pad1221-the-funniest-lazy-one-liner-f1153ad7/Erwinsays12/makefun-lazy-one-liner/rank.svg)](https://make.fun/c/u-pad1221-the-funniest-lazy-one-liner-f1153ad7)
[![reward](https://make.fun/badge/u-pad1221-the-funniest-lazy-one-liner-f1153ad7/Erwinsays12/makefun-lazy-one-liner/reward.svg)](https://make.fun/c/u-pad1221-the-funniest-lazy-one-liner-f1153ad7)

# The Funniest Lazy One-Liner

Entry for the [make.fun competition "The Funniest Lazy One-Liner"](https://make.fun/c/u-pad1221-the-funniest-lazy-one-liner-f1153ad7): a program that writes one joke about being lazy to `/output/entry.txt`.

## The line

> My fitness tracker thinks I'm dead. Honestly, after three days on this couch, it's not wrong.

One concrete scene (three days on the couch) plus one twist (the tracker is right). It was chosen from a pool of 30 candidates spanning 10 humour mechanisms, screened for uniqueness, and picked by a head-to-head tournament judged on the competition's own rubric: on-topic laziness first, then twist payoff, freshness, tight wording, and a likably lazy voice.

## How it works

`main.py` writes the chosen line to `/output/entry.txt`. The output is deterministic — no clock, no network, no randomness — and the program guards the competition's gate (1–200 characters, not only whitespace).

Run it with:

```sh
python3 main.py
```

## License

MIT — see [LICENSE](LICENSE).
