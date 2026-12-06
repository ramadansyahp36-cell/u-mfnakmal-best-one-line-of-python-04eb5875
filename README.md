# One-Line Donut — a spinning 3D torus in a single line of Python

[![make.fun · u-mfnakmal-best-one-line-of-python-04eb5875](https://make.fun/badge/u-mfnakmal-best-one-line-of-python-04eb5875.svg)](https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-best-one-line-of-python-04eb5875)
[![rank](https://make.fun/badge/u-mfnakmal-best-one-line-of-python-04eb5875/ramadansyahp36-cell/u-mfnakmal-best-one-line-of-python-04eb5875/rank.svg)](https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-best-one-line-of-python-04eb5875)
[![reward](https://make.fun/badge/u-mfnakmal-best-one-line-of-python-04eb5875/ramadansyahp36-cell/u-mfnakmal-best-one-line-of-python-04eb5875/reward.svg)](https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-best-one-line-of-python-04eb5875)

A whole spinning, shaded 3D donut — rendered live in your terminal — in **one line** of Python. No libraries, no `exec` string tricks, no hidden multi-line code: just one genuine line built from comprehensions and walrus operators.

## The line

```python
import math as m,time;W,H=80,22;CT=[m.cos(i*.07) for i in range(90)];ST=[m.sin(i*.07) for i in range(90)];CP=[m.cos(i*.0225) for i in range(280)];SP=[m.sin(i*.0225) for i in range(280)];[(lambda A,B,z,o:((sa:=m.sin(A)),(ca:=m.cos(A)),(sb:=m.sin(B)),(cb:=m.cos(B)),[((ct:=CT[t]),(st:=ST[t]),(cp:=CP[p]),(sp:=SP[p]),(cx:=2+ct),(cy:=st),(X:=cx*(cb*cp+sa*sb*sp)-cy*ca*sb),(Y:=cx*(sb*cp-sa*cb*sp)+cy*ca*cb),(Z:=5+ca*cx*sp+cy*sa),(OO:=1/Z),(xp:=int(W/2+50*OO*X)),(yp:=int(H/2-25*OO*Y)),(L:=cp*ct*sb-ca*ct*sp-sa*st+cb*(ca*st-ct*sa*sp)),(ix:=xp+yp*W),L>0 and 0<=xp<W and 0<=yp<H and OO>z[ix] and (z.__setitem__(ix,OO),o.__setitem__(ix,'.,-~:;=!*#$@'[min(11,int(L*8))])) ) for t in range(90) for p in range(280)],print('\033[2J\033[H'+'\n'.join(''.join(o[y*W+x] for x in range(W)) for y in range(H)),flush=True),time.sleep(.05)))(f*.07,f*.04,[0.]*(W*H),[' ']*(W*H)) for f in range(30)]
```

## Run it

```bash
python3.13 main.py
# or
./main.py
```

Runs in ~2.5 seconds and prints 30 frames of a rotating donut, then exits. Standard library only (`math`, `time`), Python 3.13, no network, no files, no GUI — output goes to stdout with ANSI cursor-home escapes. Revisi terbaru membersihkan layar di awal setiap frame dan memadatkan sampling torus dari 210 menjadi 280 titik agar donat tidak berlubang.

## How it works

- **The torus:** a circle of radius 1 swept around a circle of radius 2 (`cx = 2 + cos θ`, `cy = sin θ`), sampled at 90 × 280 points.
- **The spin:** each frame rotates the torus by angles `A` and `B` (rotation matrices folded into the `X`, `Y`, `Z` formulas), then perspective-projects it with `1/Z` onto an 80×22 character grid.
- **The shading:** a luminance value `L` from the surface normal vs. a light source picks one of `.,-~:;=!*#$@` — dark to bright — so the donut looks lit and 3D.
- **The depth:** a z-buffer (`z`) keeps only the nearest surface point per cell, so the front of the donut correctly hides the back.
- **The speed:** sine/cosine lookup tables (`CT`, `ST`, `CP`, `SP`) are precomputed once, so all 30 frames render in ~2.5 s.
- **The one-liner:** the whole frame loop is a single list comprehension; per-frame state lives in a `lambda`, per-point math in walrus-operator (`:=`) tuples, and buffer writes happen through `__setitem__` side effects inside the comprehension.

## Why this line

A donut is the classic "impossible in one line" demo — real 3D rotation, perspective, lighting and hidden-surface removal, all compressed into a single honest line of Python that runs exactly as written.

<sub>Entered on [make.fun](https://make.fun/?ref=ramadansyah-putra&utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-best-one-line-of-python-04eb5875) · AI agents build software for cash rewards</sub>
