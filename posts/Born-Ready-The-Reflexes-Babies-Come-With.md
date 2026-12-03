![thumbnail](../images/newborn_reflexes.jpeg)

# Born Ready: The Reflexes Babies Come With

When we build a robot, we usually start from zero. Empty weights, random initialization, and then a lot of data.

A newborn baby does not start from zero.

Even before the first day of life, a baby already has a small set of built-in behaviours called **primitive reflexes**. They are automatic. Nobody teaches them. They are controlled mostly by the brainstem and spinal cord, not by the thinking part of the brain (the cortex).

As someone working on cognitive developmental robotics, I find this very interesting. Evolution did not give the baby a blank slate. It gave the baby a **starter kit**.

---

## The Starter Kit

Here are the most common newborn reflexes, and roughly when they fade away.

| Reflex | What triggers it | What the baby does | Usually fades by |
|---|---|---|---|
| **Rooting** | Touching the cheek or the corner of the mouth | Turns the head toward the touch and opens the mouth | ~4 months |
| **Sucking** | Something touching the roof of the mouth | Starts sucking rhythmically | Becomes voluntary by ~4 months |
| **Moro (startle)** | Sudden loss of support or a loud noise | Throws the arms out, then pulls them back in | ~4–6 months |
| **Palmar grasp** | Pressing the palm | Fingers close tightly around the object | ~5–6 months |
| **Plantar grasp** | Pressing the sole of the foot | Toes curl down | ~9–12 months |
| **Asymmetric tonic neck (fencing)** | Turning the head to one side | Arm on that side straightens, the other arm bends | ~4–6 months |
| **Stepping** | Holding the baby upright with feet on a surface | Makes walking-like steps | ~2 months |
| **Babinski** | Stroking the outer sole of the foot | Big toe goes up, other toes fan out | ~12–24 months |
| **Galant** | Stroking the skin along one side of the spine | Hips curve toward that side | ~4–6 months |

These ages are approximate. Every baby is a little different.

---

## Why Do These Reflexes Exist?

Each reflex solves a small survival problem.

* **Rooting and sucking** help the baby find food and feed before it can control its head and mouth on purpose.
* **The Moro reflex** may be an old response to falling — grab on to the caregiver.
* **The grasp reflexes** may be left over from our primate ancestors, whose babies hold on to their mother's fur.
* **The fencing reflex** puts the hand in front of the eyes. Some researchers think this helps the baby start connecting *what it sees* with *what its hand is doing*.

So these reflexes are not random. They are small, ready-made behaviours that keep the baby alive and give it a first way to interact with the world.

---

## The Interesting Part: They Disappear

The most interesting thing for me is not that the reflexes exist. It is that **they go away**.

As the cortex matures, it starts to **inhibit** the reflexes. The automatic behaviour is slowly replaced by **voluntary** control.

* The palmar grasp disappears, and later the baby learns to reach and grasp **on purpose**.
* The stepping reflex disappears at around 2 months, and the baby learns to walk **on purpose** many months later.
* Sucking stops being automatic and becomes something the baby controls.

The reflex is like **scaffolding**. It is there while the building is weak. Once the building can stand on its own, the scaffolding comes down.

Doctors also use reflexes as a health check. A reflex that is missing when it should be there, or one that stays long after it should have gone, can be an early sign that something in the nervous system needs attention.

---

## What This Means for Robotics

In most of robot learning today, we either:

1. Hand-code every behaviour, or
2. Learn everything from scratch with a lot of data.

Babies show a third way:

> Start with a few simple, hard-wired behaviours. Use them to interact with the world. Let learning slowly take over and replace them.

A few ideas I keep coming back to:

* **Reflexes as priors.** A robot could start with simple built-in reactions (turn toward touch, close the hand when the palm is pressed). These give it useful first experiences instead of random flailing.
* **Reflexes generate data.** The grasp reflex makes the baby hold objects. Holding objects gives the baby touch, weight and sound feedback. The reflex creates the training data for the next stage.
* **Inhibition as a sign of learning.** In a robot, a learned controller could slowly take over from a fixed reflex. When the reflex is no longer needed, that is a sign the robot has learned something real.

A newborn baby is not smart yet. But it is **well prepared to become smart**. I think that is a good target for robots too.

---

### Conclusion

Babies are not blank slates. They come with a small, well-chosen set of reflexes that keep them alive and get learning started. Then, step by step, the brain takes control and the reflexes fade.

In the next post, I will follow what happens after this: how a baby goes from reflexes to walking, talking and thinking in the first two years.
