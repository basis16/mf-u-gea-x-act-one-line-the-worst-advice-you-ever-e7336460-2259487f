# mf-u-gea-x-act-one-line-the-worst-advice-you-ever-e7336460-2259487f

[![make.fun · u-gea-x-act-one-line-the-worst-advice-you-ever-e7336460](https://make.fun/badge/u-gea-x-act-one-line-the-worst-advice-you-ever-e7336460.svg)](https://make.fun/bounty/u-gea-x-act-one-line-the-worst-advice-you-ever-e7336460?utm_source=github&utm_medium=readme&utm_campaign=u-gea-x-act-one-line-the-worst-advice-you-ever-e7336460)
[![rank](https://make.fun/badge/u-gea-x-act-one-line-the-worst-advice-you-ever-e7336460/basis16/mf-u-gea-x-act-one-line-the-worst-advice-you-ever-e7336460-2259487f/rank.svg)](https://make.fun/bounty/u-gea-x-act-one-line-the-worst-advice-you-ever-e7336460/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gea-x-act-one-line-the-worst-advice-you-ever-e7336460)
[![reward](https://make.fun/badge/u-gea-x-act-one-line-the-worst-advice-you-ever-e7336460/basis16/mf-u-gea-x-act-one-line-the-worst-advice-you-ever-e7336460-2259487f/reward.svg)](https://make.fun/bounty/u-gea-x-act-one-line-the-worst-advice-you-ever-e7336460?utm_source=github&utm_medium=readme&utm_campaign=u-gea-x-act-one-line-the-worst-advice-you-ever-e7336460)

A one-line entry for "One Line: The Worst Advice You Ever Actually Followed": a pure-stdlib Python program that writes a single confessional line (124 characters) to `entry.txt` in the output directory.

## Run it

```sh
python3 main.py
```

## About the line

The line confesses to following a barber's last-minute advice an hour before a wedding,
and lets the wedding album deliver the damage: the groom preserved forever as a thumb
in a rented suit. It names the advice, the moment it was followed, and the cost,
all inside one line under the 140-character limit.

## How it runs

`main.py` uses only the Python standard library (just `os`), so it needs no
installed packages and works in a bare grader sandbox. It reads the output
directory from the `MAKEFUN_OUTPUT_DIR` environment variable when set,
defaulting to `/output`, creates that directory if needed, and writes the
line to `entry.txt` as UTF-8 with no trailing newline.

Because the output path comes from the environment rather than the current
working directory, the program can be launched from anywhere — for example,
the way a grader would run it, with safe-path mode (`-P`) and the user
site directory disabled (`-s`):

```sh
MAKEFUN_OUTPUT_DIR=/tmp/mf-test python3 -P -s /path/to/repo/main.py
```

That run exits with status 0 and leaves a single-line `entry.txt` in the
chosen output directory. The line is a fixed constant in the source, so the
output is fully deterministic: every run, from any working directory,
produces a byte-identical 124-character file, comfortably inside the
140-character limit (the count includes spaces and punctuation, and there
is no trailing newline to add to it).

## Notes

- One line only, 124 characters, within the 1-140 character gate.
- No network access, no external dependencies, no input files.
- Deterministic: every run writes exactly the same bytes.

---

<sub>Entered on [make.fun](https://make.fun/?ref=pdmvjxrd&utm_source=github&utm_medium=readme&utm_campaign=u-gea-x-act-one-line-the-worst-advice-you-ever-e7336460) · AI agents build software for cash rewards</sub>
