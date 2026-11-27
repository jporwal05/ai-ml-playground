# Lesson 05 — Gradient Descent: Walking Downhill

> Measure the slope, step the other way by a small fraction of it, repeat. The computer turns the knobs by itself.

## Prerequisites
- [Lesson 02 — A model is just a function](../02-model-is-a-function/README.md): `y = m × x + b`.
- [Lesson 03 — Loss](../03-loss/README.md): MSE and the U-shaped loss curve.
- [Lesson 04 — Derivatives as direction](../04-derivatives/README.md): the slope, `rise = slope × run`, and the tangent "skateboard".

## Why we need it
Lesson 04 gave us the **slope**: which way is downhill, and how steep. But knowing the direction doesn't move anything. We need a **recipe** the computer can repeat on its own: measure the slope, take a step, and do it again until it reaches the bottom. That recipe is **gradient descent**.

## What if it didn't exist?
We'd be back in Lesson 01, turning knobs by hand and re-plotting. Or back in Lesson 03, trying every value of every knob. That works for one knob, but the number of tries **multiplies** with each knob you add (Lesson 04's table), so it's hopeless for real models.

## The problem it solves
**Nothing would learn by itself.** A slope that nobody acts on is just a number. Gradient descent is the part that actually turns the knobs, and it takes a **single path** downhill instead of visiting every spot. That's why it scales to millions of knobs.

## Analogy
**Blindfolded, walking down into a valley.**
- **Feel** the tilt under your feet (the slope).
- **Step** the other way (the direction).
- Steep ground → take a **big** step (you're far from the bottom). Gentle ground → a **small** step (you're close).
- **Repeat** until the ground feels flat.

**The learning rate is how cautious you are**, like walking down a dark staircase. Too bold, and you leap past the landing. Too timid, and it takes forever. Just right, and you get steady progress.

**Why the step follows the slope: a metal detector.** You can't see the buried coin, but the beep tells you which way it is and roughly how far. You step in proportion to the beep: loud means a big step, quiet a small one, silent means you're on it. The slope is the beep.

## Visuals

**The walk.** Each dot is one step. The steps shrink by themselves as the ground flattens:

![Walk down the bowl](../../visuals/05-walk-down-the-bowl.png)

**Why multiply by the slope?** A fixed step never lands, while a step proportional to the slope glides in:

![Fixed step vs proportional step](../../visuals/05-why-multiply-by-slope.png)

**Four learning rates, same start, same rule:**

![Four learning rates](../../visuals/05-learning-rates.png)

**The same learning rate behaves differently on different valleys.** 0.01 crawls on a gentle bowl but explodes on the steep pizza valley:

![Same learning rate, two valleys](../../visuals/05-same-lr-two-valleys.png)

**Both knobs at once.** The pizza line fits itself, but the gentle knob (b) is much slower:

![The line learns](../../visuals/05-line-learns.png)

## Step-by-step explanation

**1. The recipe, with tiny numbers.** Same bowl as Lesson 04: `loss = (3 − m)²`, bottom at m = 3. Start at **m = 1**.

**Rule:** step = −(0.1 × slope). The minus means "go the opposite way"; the 0.1 keeps the step small.

| Step | Stand at m | Slope | Step = −(0.1 × slope) | New m |
|---|---|---|---|---|
| 1 | 1.0 | −4.0 | −(0.1 × −4.0) = **+0.4** | 1.4 |
| 2 | 1.4 | −3.2 | **+0.32** | 1.72 |
| 3 | 1.72 | −2.56 | **+0.256** | 1.976 |
| 4 | 1.976 | −2.048 | **+0.2048** | 2.1808 |

- m climbs toward 3, and **nobody told it where 3 was**.
- The steps shrink by themselves (0.4 → 0.32 → 0.256 → 0.205): the slope gets gentler near the bottom.

Starting at m = 5 instead, the slope is +4, so the step is −0.4 and m moves **left**, to 4.6. It still goes toward 3.

⚠️ **Watch the two minus signs.** −(0.1 × −2.048) = −(−0.2048) = **+0.2048**. Dropping the outer minus walks you uphill. **Sanity check after every step:** m must move opposite to the slope's sign.

**2. The step is a *run*, not a rise.** The step moves the **knob** (horizontal, a run). We never compute a rise; we just recompute the loss at the new m. Three different "runs" have appeared so far:

| Run | Lesson | Purpose | Size |
|---|---|---|---|
| `h` | 04 | **measure** the slope | fixed and tiny (0.0001) |
| 0.8 | 04 | **draw** the tangent | any, just for the picture |
| step | 05 | **move** the knob | 0.1 × slope |

`h` is a test slide of your foot. The step is where you actually put your weight.

**3. Why multiply by the slope? (Deriving the rule.)** You can reach this rule yourself from Lesson 04's skateboard:

1. We want the loss to go **down**: a negative rise.
2. Near where we stand, `rise ≈ slope × run` (the tangent line; "≈" because the bowl curves away from the board).
3. Which run makes `slope × run` negative every time? One with the **opposite sign** of the slope.
4. The simplest such run is the slope itself, flipped and shrunk: **run = −0.1 × slope**.
5. Check: rise ≈ slope × (−0.1 × slope) = **−0.1 × slope × slope**. A number times itself is never negative, so the rise is **always negative**: the loss always goes down, on either side of the valley.

Numbers at m = 1 (slope −4): the board predicts a rise of −0.1 × 16 = **−1.6**. The real loss goes 4 → 2.56, a rise of **−1.44**. It's down, and close. The two differ because the bowl curves away from the board, which is why **the 0.1 must be small**: the board's prediction is only trustworthy near the spot.

```
 loss
  4 ●  m = 1
    │ \
    │   \   hypotenuse = the skateboard
rise│     \  (its TILT is the slope, −4;
−1.6│       \  it is not a length)
    │         \
    └──────────● m = 1.4
      run = +0.4
```

Note: the slope is the **tilt** of the triangle's long side (rise ÷ run = −1.6 ÷ 0.4 = −4), not its length (≈ 1.65).

**Why multiply and not something else?** Test the candidates:

| Rule for the step | Opposite sign of slope? | Bigger when steeper? | Zero at the bottom? |
|---|---|---|---|
| `+0.1` (fixed) | ❌ | ❌ | ❌ |
| `±0.3` in the slope's direction | ✅ | ❌ | ❌ jitters forever |
| `−(slope + 0.1)` | ❌ near the bottom | ✅ | ❌ |
| **`−0.1 × slope`** | ✅ | ✅ | ✅ |

Multiplying is the simplest rule that passes all three. Smarter rules exist (later lessons), and all of them refine this one.

**4. The slope is a distance meter in disguise.** For `(3 − m)²`, compare the slope with the distance to the bottom:

| m | Distance to bottom | Slope |
|---|---|---|
| 1 | 2 | −4 |
| 2 | 1 | −2 |
| 2.5 | 0.5 | −1 |
| 3 | 0 | 0 |

Slope = −2 × distance, every time. So run = −0.1 × slope = **0.2 × distance**: each step covers 20% of the remaining distance. That's why the steps shrink. On real loss curves the slope is only a *rough* guide to distance, which is another reason to keep the learning rate small.

**5. The symbol (just one): η, the learning rate.** The 0.1 is called the **learning rate**. Books write it **η** (Greek "eta"); code usually writes `lr`. You choose it; the computer doesn't learn it.

```
new m = m − η × dL/dm
         │   │    └── slope of the loss at m (Lesson 04)
         │   └─────── learning rate (0.1 above)
         └─────────── minus = go opposite the slope
```

**6. The learning rate matters.** From m = 1 on `(3 − m)²`:

| η | m after each step | Behaviour |
|---|---|---|
| 0.01 | 1 → 1.04 → 1.079 → 1.118 … | **slow**: crawls; hundreds of steps |
| 0.1 | 1 → 1.4 → 1.72 → 1.976 … | **converges**: glides in |
| 1.0 | 1 → 5 → 1 → 5 … | **oscillates**: bounces forever |
| 1.1 | 1 → 5.4 → 0.12 → 6.46 → −1.15 … | **diverges**: each jump lands farther from 3 |

When it diverges, **m zigzags** (alternating sides of the bottom), but **the loss only climbs**: 4 → 5.76 → 8.29 → 11.94 → 17.2. The loss measures height, and every landing is higher up a wall. So **watch the loss**, not the knob.

**Reading a loss log:**

| Loss pattern | Diagnosis | Fix |
|---|---|---|
| Drops fast, then flattens | converging ✅ | nothing |
| Drops, but very slowly | η too small (crawling) | raise η |
| Grows, faster and faster | η too big (diverging) | lower η |
| Bounces between the same values | η at the edge (oscillating) | lower η a bit |

**7. "Small" depends on the valley.** On the 5 pizzas (b fixed at 1.089), the walls are about ±70 instead of ±4, ~18× steeper. Since the step is η × slope, the same η makes ~18× bigger steps. From m = 0.7 with η = 0.01:

| Step | m | Distance from bottom (1.0325) | Slope | Step | New m |
|---|---|---|---|---|---|
| 1 | 0.7 | 0.33 (left) | ≈ −72 | +0.72 | 1.42 |
| 2 | 1.42 | 0.39 (right) | ≈ +83 | −0.83 | 0.58 |
| 3 | 0.58 | 0.45 (left) | … | … | … |

Every jump lands farther away: it diverges (to m ≈ −554 after 50 steps). With **η = 0.001**, the first step is only +0.072, and it converges to **m ≈ 1.0325, loss ≈ 0.0762**: the bottom we found by grid search in Lessons 03 and 04, now found automatically. **There's no universally "right" learning rate; it must suit the valley.**

**8. Many knobs.** Each knob has its own slope (Lesson 04). Each step:
1. Measure **every** knob's slope at the **current** spot (hold the others still).
2. **Then** move every knob.

Measure first, move second, like reading both slopes from one photo of where you stand. If you move m before measuring b's slope, you're measuring from a spot you're no longer on.

From m = 0.7, b = 1.089, with η = 0.005:

| | m-slope | b-slope | New m | New b |
|---|---|---|---|---|
| Step 1 | ≈ −71.8 | ≈ −6.58 | 0.7 + 0.359 = **1.059** | 1.089 + 0.033 = **1.122** |

After 10,000 steps: **m ≈ 1.074, b ≈ 0.636, loss ≈ 0.0606**, Lesson 03's best line.

But **b is slow**: at step 1,000, m has covered 94% of its way and b only 49%. b's valley is gentle (slope −6.6 vs −72), and both knobs share **one** η, which must be small enough for m's steep valley. So b crawls. Later lessons fix this by rescaling inputs and by giving each knob its own step size.

**9. Why not just walk through every m from 0?**

| Method (starting at m = 0) | Steps to land within 0.001 of 3 |
|---|---|
| Walk by 0.1 | 30, but can only land on multiples of 0.1 |
| Walk by 0.001 | 3,000 |
| Gradient descent (η = 0.1) | ~36 |

Walking also needs a start and a direction guess, and with more knobs it becomes a grid that **multiplies**: 100 values per knob means 100¹⁰ spots for 10 knobs. Gradient descent only adds one more slope per knob. A grid search knocks on every door in the city; gradient descent pours water on the street and follows where it flows.

## Hands-on exercise
Open [`exercise.ipynb`](exercise.ipynb) and fill in every `TODO`:

1. Write `step(f, m, lr)` and check it against the table: 1.4, 1.72, 1.976, 2.1808.
2. Write `gradient_descent(f, start, lr, steps)`, returning every m visited.
3. Plot the path as dots on the bowl, and the loss vs step.
4. Try η = 0.01, 0.1, 1.0, 1.1 and describe each in one word.
5. ⭐ Let the pizza line find m by itself (η = 0.01, then 0.001).
6. **Bonus:** turn both knobs, m and b, at once.

**Hints**
- `f` in `step(f, m, lr)` is an empty slot for any loss function. Pass `tiny_loss` or `pizza_loss` in, **without** parentheses, exactly like `slope(f, m, h)` in Lesson 04.
- `steps` steps give `steps + 1` values: the start, plus one per step (fence posts and gaps).
- For the bonus, each slope needs a function of **one** knob that uses the **current** value of the other.

**When you're done, compare:**
- Reference solution: [`solution/notebook.ipynb`](solution/notebook.ipynb).
- One learner's build, for comparison: [`notebook.ipynb`](notebook.ipynb).

## Common mistakes
- **Dropping the outer minus.** −(0.1 × −2.048) is **+**0.2048. Check that m moved opposite to the slope's sign. If the loss went up, a minus probably got lost.
- **Using the starting m as the loop counter.** `range(start, …)` ties the step count to where you stand: it runs the wrong number of times, and crashes for a start like 0.7. The loop should just repeat `steps` times.
- **Off-by-one between steps and values.** 20 steps → 21 values → the x-axis needs 21 step numbers (0 to 20). Build it from the list's length instead of typing a number.
- **Plotting a grid instead of the path.** Evenly spaced dots mean you plotted `linspace` values, not the m values gradient descent visited.
- **Swapped axes.** In `plot(x, y)` the first argument is horizontal. "Loss vs step" means step on x, loss on y.
- **Arguments in the wrong order.** `gradient_descent(pizza_loss, 0.01, 0.7, 50)` silently uses 0.7 as the learning rate. Writing `start=0.7, lr=0.01` by name makes the mistake impossible.
- **Functions that use leftover variables.** A function that uses `m` or `start` it wasn't given will quietly grab a stale value from an earlier notebook cell. Use only the function's own inputs, and test with **Restart → Run All**.
- **Moving one knob before measuring the other's slope.** Measure all slopes at the current spot, then move all knobs.
- **"The slope is increasing" near the bottom.** −4 → −3.2 → −2.56 gets closer to 0: the **steepness shrinks**. Say "the slope gets closer to 0".
- **Judging "slow to settle" by raw values.** Compare how much of the way each knob has covered, not the numbers themselves.

## Quiz
1. **You're at m = 2, the slope is +6, and η = 0.1. What's the new m?**
   <details><summary>Answer</summary>Step = −0.1 × 6 = −0.6, so m = 2 − 0.6 = <b>1.4</b>. The slope is positive, so m goes down.</details>
2. **The loss goes 5.0 → 9.1 → 18.7 → 40.2. What's wrong, and what would you change?**
   <details><summary>Answer</summary>It's <b>diverging</b>: each step overshoots the bottom and lands higher up the other wall. Lower the learning rate. (Also check that a minus sign wasn't lost.)</details>
3. **The loss goes 4.0 → 3.99 → 3.98 → 3.97 … for 1,000 steps. What's wrong?**
   <details><summary>Answer</summary>Nothing breaks, but it's <b>crawling</b>: η is too small. Raise it.</details>
4. **Why do the steps shrink near the bottom, even though η never changes?**
   <details><summary>Answer</summary>The step is η × slope, and the slope's size shrinks as the ground flattens near the bottom.</details>
5. **η = 0.01 worked on one problem and exploded on another. Why is there no single "right" learning rate?**
   <details><summary>Answer</summary>Different valleys have different steepness. The step is η × slope, so the same η makes small steps on a gentle valley and huge, overshooting steps on a steep one.</details>

## How it connects
- **From Lesson 04:** the slope tells you which way is downhill. Gradient descent acts on it, over and over.
- **To Lesson 06:** we package everything (model, MSE loss, slopes, gradient descent) into **linear regression from scratch**, and compute the slopes exactly instead of with a tiny `h`.
- **To the final model:** a neural network is trained with this same loop. The list of all its knobs' slopes is called the **gradient**, hence "gradient descent". Computing that gradient efficiently for millions of knobs is **backpropagation** (Lesson 14). Smarter step rules (momentum, Adam) and input scaling, which fix the slow-knob problem from the bonus, are refinements of this one rule.

## Glossary terms introduced
- **Gradient descent**
- **Learning rate (η, `lr`)**
- **Step**
- **Converge / diverge / oscillate**
- **Gradient**
- **Simultaneous update**

See [course/GLOSSARY.md](../../course/GLOSSARY.md).
