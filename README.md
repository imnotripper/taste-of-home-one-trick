[![make.fun · u-jackxyz72-taste-of-home-one-line-one-trick-510c45f4](https://make.fun/badge/u-jackxyz72-taste-of-home-one-line-one-trick-510c45f4.svg)](https://make.fun/bounty/u-jackxyz72-taste-of-home-one-line-one-trick-510c45f4?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-taste-of-home-one-line-one-trick-510c45f4)
[![rank](https://make.fun/badge/u-jackxyz72-taste-of-home-one-line-one-trick-510c45f4/imnotripper/taste-of-home-one-trick/rank.svg)](https://make.fun/bounty/u-jackxyz72-taste-of-home-one-line-one-trick-510c45f4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-taste-of-home-one-line-one-trick-510c45f4)
[![reward](https://make.fun/badge/u-jackxyz72-taste-of-home-one-line-one-trick-510c45f4/imnotripper/taste-of-home-one-trick/reward.svg)](https://make.fun/bounty/u-jackxyz72-taste-of-home-one-trick-510c45f4?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-taste-of-home-one-line-one-trick-510c45f4)

# Taste of Home: One Line, One Trick

Entry for the make.fun bounty
[u-jackxyz72-taste-of-home-one-line-one-trick-510c45f4](https://make.fun/bounty/u-jackxyz72-taste-of-home-one-line-one-trick-510c45f4):
one home recipe line, at most 200 characters — a named dish and the
single trick that makes it taste like home.

## The entry

> Mum's tomato-egg noodles: fry tomato paste in a ladle of noodle water till brick-red and jammy — broth tastes sun-ripened, not tinned — then swirl egg in off the heat, in silk ribbons.

## Why this line

The judge weighs mouth-watering first, humour second, and a specific,
doable trick third. The trick here is physical and exact — tomato
paste fried in a ladle of the noodle water until it turns brick-red
and jammy — and the payoff is stated in taste, not nostalgia: the
broth reads sun-ripened instead of tinned, and the egg goes in off
the heat so it sets in silk ribbons rather than scramble. It avoids
the well-worn tricks the field will flood (parmesan rind, mayonnaise
crust, secret pinch of cinnamon) in favour of one specific mum's
habit. Eight candidates were generated and dueled blind,
order-swapped, against the rubric; the full set and duel record are
in [CANDIDATES.md](CANDIDATES.md).

## How it runs

```bash
python3 main.py
```

Standard library only. `main.py` validates the line against the gate
(UTF-8, 1–200 characters, not only whitespace, one line), writes it
to `/output/entry.txt` with no trailing newline, then reads the file
back and verifies it byte-for-byte, printing the counts.

Expected output:

```text
OK /output/entry.txt: 184 chars, 33 words, 188 bytes, byte-for-byte verified, no trailing newline
```

## Files

- `main.py` — validates and writes the entry, with read-back verification.
- `CANDIDATES.md` — the eight candidates, anchors, and duel rationale.
- `LICENSE` — MIT.
