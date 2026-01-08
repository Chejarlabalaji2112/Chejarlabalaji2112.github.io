
# Are Vision Language Action models actually helpings?

### Quick intro to VLA's
(Assuming you are aware of llms and vlms.)

we can think of VLA's as two parts one is perception module and another one is action module. 
* VLM is used as a backbone which is responsible for vision and language commands. 
* The action module or head handles the robot actuators.

After perception, VLMs pass what it percieved from the world to the action head and the action head produces joint level commands if the control algorithm used requires joint level commands.

---
Let me begin with two simple situations from everyday life.

**Case 1:**
Do we place heavy objects on top of light objects?
No. Heavy objects go at the bottom for stability. Otherwise, things may fall.

**Case 2:**
Do we hold eggs the same way we hold vegetables?
Again, no. Eggs are brittle, so we handle them gently. Too much force will break them.

What is striking is that **both educated and uneducated people behave the same way** in these situations. An educated person may explain this using terms like *force* or *gravity*. An uneducated person may simply say, *“It will fall”* or *“It will break.”*

Both possess something more fundamental: **causal knowledge**.

They understand—through experience—that heavy objects press more, fragile objects break easily, and improper handling leads to consequences.

---

### The Robot That Packed a Toolbox
![Robot packing tools souce physical intelligence](../images/toolpack.jpg)

Recently, I watched a video where a robot packed a toolbox by watching an egocentric video of a human expert. The human placed heavy tools at the bottom and lighter tools on top. The robot replicated the behavior perfectly.

This is achieved because of Vision Language Action (VLA) models.

pi,smolvla, nvidia groot, etc are VLA's. 



At first glance, this looks like intelligence.

But the real question is:

**Does the robot understand *why* heavy objects go at the bottom, or is it merely copying a pattern?**

If we ask the robot afterward, it may explain stability, balance, or gravity. But this explanation is **post hoc**—generated after the action. It did not *cause* the action.

The action itself was driven by imitation, not by an internal causal model of the world.

This distinction is critical.

---

### Humans Act From Causal Intuition, Not Explanations

Humans don’t store equations in their heads. They store *interventions*.

* “If I apply too much force, it will break.”
* “If I place this on top, it might fall.”
* “If I lean too much, I’ll lose balance.”

This knowledge is acquired through interaction, failure, and correction—not verbal instruction.

You might think that Reinforcement Learning (RL) is the best option.


A child learns to walk and falls many times. From falling, the child learns balance. Later, when learning to ride a bicycle, this knowledge is reused. The child does not start from a clean slate.


Learning is **layered**.

Walking → balance
Balance → cycling
Cycling → carrying weight
Carrying weight → arranging objects

Each skill builds on earlier causal understanding.

RL makes the model learn but learning on top of previous knowledge is not solved yet. for that catestrophic forgetting/ life-long learning has to be solved.

If RL can really solve this, then we should be seeing generalized robots directly on the field rather demos in social media.

The problem is not hardware. Hardware is mostly solved for the Robotics. It is the software that needs to solved. 

---

### Why Most AI Systems Fall Short

Most reinforcement learning systems start almost from scratch for each task. A model that learns to ride a bicycle does not automatically reuse that knowledge when learning to carry a box or pack a toolbox.

The knowledge is:

* Task-specific
* Non-transferable
* Correlation-based

Memorizing instructions does not make a human able to ride a bicycle. Similarly, imitating behavior does not mean a machine understands the world it operates in.

Reinforcement learning optimizes actions. It does not, by default, build **reusable causal structure**.

---

### The Missing Ingredient: World Models

What modern AI systems lack is not more data or better imitation. What they lack is **general, reusable causal knowledge** about:

* Time
* Space
* Physical interaction
* Force and resistance
* Fragility and stability
* Cause and effect


If a system cannot reuse what it learned about falling when learning to ride a bicycle, it does not understand balance. If it cannot generalize gentle handling beyond eggs to other fragile objects, it does not understand fragility.


---

### Conclusion

Currently, The learnt knowledge is in weights of the neural networks (sub-symbolic). I think perception should be sub-symbolic and knowledge should be purely symbolic.

---

