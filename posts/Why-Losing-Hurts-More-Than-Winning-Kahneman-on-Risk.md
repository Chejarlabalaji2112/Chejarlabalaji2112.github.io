![thumbnail](../images/risk.svg)

# Why Losing Hurts More Than Winning: Kahneman on Risk

I recently read Daniel Kahneman's *Thinking, Fast and Slow*. The book describes two ways our mind works:

* **System 1** — fast, automatic, intuitive. It answers before you even ask it to.
* **System 2** — slow, effortful, logical. It checks the work, but it is lazy and often just accepts what System 1 says.

One part of the book that stayed with me is how we deal with **risk**. We like to think we make choices by calculating the best outcome. Kahneman shows that we don't. Our choices about risk are full of predictable biases.

---

## A Simple Test

Imagine I offer you a coin toss:

* **Heads:** you win ₹1,500
* **Tails:** you lose ₹1,000

On average, this bet makes you money. A calculator would say: take it.

But most people say **no**. Losing ₹1,000 feels worse than winning ₹1,500 feels good.

This is called **loss aversion**. Kahneman and Amos Tversky found that, for most people, **a loss hurts about twice as much as an equal gain feels good**.

---

## Prospect Theory in Simple Words

Kahneman and Tversky explained this with **Prospect Theory** (part of the work that won Kahneman the Nobel Prize in Economics in 2002). Three simple ideas:

1. **We judge from a reference point.** We don't think "I will have ₹51,000." We think "I will gain ₹1,000." Gains and losses matter, not the final amount.
2. **Losses loom larger than gains.** The pain of losing is stronger than the joy of winning the same amount.
3. **Diminishing sensitivity.** The difference between ₹0 and ₹100 feels big. The difference between ₹10,000 and ₹10,100 feels like nothing.

---

## The Same Choice, Framed Differently

One famous experiment (known as the "Asian disease problem") goes like this. A disease is expected to kill 600 people. You must choose a plan.

**Version A (framed as lives saved):**
* Plan 1: 200 people **will be saved**.
* Plan 2: 1/3 chance all 600 are saved, 2/3 chance nobody is saved.

Most people choose **Plan 1** — the sure thing.

**Version B (framed as deaths):**
* Plan 1: 400 people **will die**.
* Plan 2: 1/3 chance nobody dies, 2/3 chance all 600 die.

Now most people choose **Plan 2** — the gamble.

But both versions are **exactly the same**. Only the words changed. This is the **framing effect**:

* When outcomes are framed as **gains**, we play it safe.
* When outcomes are framed as **losses**, we take risks to avoid the loss.

---

## The Fourfold Pattern

Kahneman combines all this into a simple table of how we treat risk:

| | **Gains** | **Losses** |
|---|---|---|
| **High probability** | Risk-**averse** — take the sure win, fear losing it | Risk-**seeking** — gamble to avoid a sure loss |
| **Low probability** | Risk-**seeking** — buy lottery tickets | Risk-**averse** — buy insurance |

We **overweight small chances** (lottery, rare accidents) and **underweight near-certainties**. That explains why the same person can buy both a lottery ticket and an insurance policy.

---

## Where System 1 Comes In

None of this is "stupid." It is System 1 doing its job quickly.

* For our ancestors, a loss (losing food, getting hurt) could mean death. A gain was nice but less important. **Being extra sensitive to loss was a good survival rule.**
* Vivid, rare events (a plane crash on the news) come to mind easily, so System 1 treats them as more likely than they are.

System 2 *could* calculate the expected value, but it is lazy. Most of the time it just signs off on System 1's feeling.

---

## What This Means for Robots and AI

This is where it connects to my work.

* **Robots should not copy all our biases.** A planner that rejects a good action only because it is framed as "avoiding loss" would be making a mistake.
* **But some loss aversion is useful.** For a real robot, a "loss" can be a broken object, a fall or a collision. These are much worse than a small gain in speed. So it makes sense for a robot to weigh bad outcomes more heavily. This is the idea behind **risk-sensitive** and **safe** reinforcement learning.
* **The reference point matters.** In robot learning, how we define reward (as a gain or as a penalty) changes how the robot behaves. That is framing again, inside our own reward functions.
* **LLMs can be framed too.** Ask the same question in a positive or negative frame and a language model may give different answers, much like humans do.

The goal is not to remove "fast thinking" from robots. A robot needs fast, intuitive reactions — its own System 1. The goal is to know **when** that fast reaction is biased, and to have a System 2 that can check it.

---

### Conclusion

We don't treat risk like a calculator. We feel losses more strongly than gains, we change our minds when the same choice is framed differently, and we misjudge small chances.

Kahneman's work shows that these mistakes are not random. They are **predictable**. And anything predictable can be designed for — in people, and in the robots we build.
