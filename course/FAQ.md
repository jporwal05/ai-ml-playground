# FAQ

Questions learners asked during lessons, with answers.

## Setup

**Where do I create a notebook file like `test.ipynb`?**
In the top folder of the project (next to `pyproject.toml`). In VS Code's Explorer, hover over the project name, click **New File**, and type the name. Then use **Select Kernel → Python Environments → `.venv`** so the notebook uses the project's libraries.

## Lesson 01 — What is ML?

**Does every problem need ML?**
No. If you can write the exact rule (km → miles, tax on a bill), just write it. Use ML when the pattern is easy to *see* but impossible to *write down* (handwriting, song recommendations).

**My knob values are very precise (like m = 1.029). Are they the "right" answer?**
There's no single right line when finding it by eye. Many lines fit almost equally well. To say one line is *better* than another, we need one number that measures "how wrong" a line is. That number is the **loss**, in Lesson 03.

## Lesson 02 — A model is just a function

**Why does `b` decide where the line crosses the vertical axis?**
At x = 0, the tilt part is `m × 0 = 0`, so only `b` is left: y = b. In taxi terms, a 0 km ride costs just the base fare.

**Why does `np.linspace(0, 12, 12)` give strange decimals?**
The third number is *how many points*, spread evenly from start to end. 0 to 12 in whole steps needs 13 points (12 gaps need 13 fence posts). Use `np.linspace(0, 12, 13)` or `np.arange(0, 13)`.

**The battery model predicts −20% at 15 hours. Is the model broken?**
No. It just follows its formula. A model knows nothing about the real world beyond its function and knobs. Always sanity-check predictions, especially outside the range of your data.

## Lesson 03 — Loss

**Why can't we just add up the misses?**
Positive and negative misses cancel. A flat line that's $4 too high on one pizza and $4 too low on another sums to 0, which falsely looks "perfect".

**Why square instead of just dropping the minus sign?**
Both stop the cancelling. Squaring also punishes big misses much more (a miss of 4 costs 16, not 4), so the model focuses on its worst mistakes. It also makes a smooth U-shaped loss curve, which matters for finding "downhill" in the next lessons.

**How do I find "downhill" on the loss curve without seeing the whole curve?**
Feel the tilt where you stand: if the ground slopes down to the right, increase the knob. That tilt is the slope (derivative), covered in Lesson 04.

## Lesson 04 — Derivatives as direction

**My tangent line bends and follows the curve. What's wrong?**
You're computing the height and slope at *every point* instead of *once at the spot*. Picture a rigid skateboard resting on the bowl: measure the spot's height and slope once, then walk along the board using rise = slope × run. Board height at any m = spot height + spot slope × (m − spot). At m = 1 (height 4, slope −4), the ends are (0.2, 7.2) and (1.8, 0.8). See the lesson's skateboard section.

**Why isn't the board's height the same as the curve's height away from the spot?**
The board is straight and the curve bends. At m = 1.8 the board is at 0.8, but the curve is at 1.44. They only match at the spot, which is what "touching" means.

**With h = 0.01, the slope at the bottom had the wrong sign. Why?**
"Tiny" depends on the curve. On a steep-walled valley, a 0.01 slide already climbs partway up the far wall. Shrink `h` until the answer stops changing.

**Why not just try every knob value, like in Lesson 03?**
It explodes: 101 values per knob means 101 × 101 = 10,201 tries for two knobs, and an impossible number for millions. The slope gives the direction with two loss calculations per knob.

## Lesson 05 — Gradient descent

**Why multiply the slope by 0.1? What's the significance?**
The slope tells you direction and roughly how far you are from the bottom, but it isn't a distance you can safely step. Using the slope itself as the step (×1) on `(3 − m)²` jumps from m = 1 to 5, then back to 1, forever. The 0.1 (the **learning rate**) takes only a fraction of what the slope suggests, so you never leap past the bottom.

**Why can't we just add the learning rate to m each step?**
Adding a fixed amount ignores direction (from m = 5 you'd walk uphill forever) and distance. Even with the direction fixed, a constant step of 0.3 never lands: it jitters 2.8 ↔ 3.1 around a bottom at 3, and it crawls when the bottom is far away. Multiplying by the slope gives big steps when far, small steps when close, and zero at the bottom.

**Mathematically, why multiply? How would someone come up with it?**
Start from the tangent (Lesson 04): near where you stand, rise ≈ slope × run. You want the rise (change in loss) to be negative. Choose run = −0.1 × slope; then rise ≈ −0.1 × slope × slope, and a number times itself is never negative, so the loss always goes down. Keep the 0.1 small because the tangent is only accurate near the spot.

**Is the step a rise, then? Rise = slope × run?**
No. The step is a **run**: it moves the knob (horizontal). We choose the run from the slope; we don't compute a rise. After stepping, we just recompute the loss.

**In the little triangle, isn't the slope the hypotenuse, projected onto the base?**
No. The slope isn't a length; it's the **tilt** of the hypotenuse: rise ÷ run. At m = 1 with a run of 0.4, the rise is ≈ −1.6, and −1.6 ÷ 0.4 = −4, the slope. The hypotenuse's length is ≈ 1.65.

**The slope is a slant and the step is horizontal. Why does the slant decide the run?**
The slope is used as a **clue to the distance** from the bottom, not as geometry. For `(3 − m)²` the slope is exactly −2 × (distance to the bottom), so run = −0.1 × slope = 20% of the remaining distance. On real curves the relationship is rougher, but still good enough.

**Since we have the loss function, why not try every m from 0 until the slope is 0?**
You must choose an increment (small = slow, big = imprecise), a start and a direction, and the slope is almost never exactly 0. Above all, with several knobs it becomes a grid whose size multiplies with each knob. To land within 0.001 of 3 from m = 0: walking by 0.001 takes 3,000 steps; gradient descent takes ~36.

**What is `f` in `step(f, m, lr)`? Do I define it?**
No. It's a placeholder for whichever loss function you pass in, like `slope(f, m, h)` in Lesson 04. Call `step(tiny_loss, 1, 0.1)`, with no parentheses after `tiny_loss`.

**If 20 steps give 21 values, how do I plot them?**
The list includes the start, so both axes need 21 points (steps 0 to 20). Build the step axis from the list's length so the two can never fall out of sync.

**When it diverges, shouldn't values go both above and below the start?**
The **knob** does: it zigzags across the bottom (1 → 5.4 → 0.12 → 6.46). The **loss** doesn't: it only climbs (4 → 5.76 → 8.29 → 11.94), because every landing is higher up a wall, whichever side. Watch the loss to spot divergence.

**Why did η = 0.01 crawl on the tiny bowl but explode on the pizzas?**
The step is η × slope. The pizza valley's walls are ~18× steeper (±70 vs ±4), so the same η makes ~18× bigger steps, which overshoot. A learning rate must suit the valley.
