<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Reinforcement Learning (RL)](#reinforcement-learning-rl)
  - [The Problem with SFT](#the-problem-with-sft)
  - [The Core Idea](#the-core-idea)
  - [A Concrete Example: CartPole](#a-concrete-example-cartpole)
  - [The Key Terms](#the-key-terms)
  - [How It Connects to What You Already Know](#how-it-connects-to-what-you-already-know)
  - [The Credit Assignment Problem](#the-credit-assignment-problem)
  - [Exploration vs. Exploitation](#exploration-vs-exploitation)
  - [Why RL Is Hard to Train](#why-rl-is-hard-to-train)
  - [What RL Does NOT Do](#what-rl-does-not-do)
  - [The Illusion of Agent Desire](#the-illusion-of-agent-desire)
  - [Quick Reference](#quick-reference)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Reinforcement Learning (RL)

> **File 9 of 15** · [← Back: Supervised Fine Tuning](SupervisedFineTuning.md) 
> · [Next: Reinforcement Learning from Human Feedback →](RLHF.md)

## The Problem with SFT

SFT teaches the model to **imitate** good responses. But imitation has a
ceiling: the model can only be as good as the examples it was shown. For any
given prompt, the dataset contains one (or a few) "ideal" responses. The model
learns to produce something that *looks like* those examples, but it has no
signal for "this response is better than that one" beyond what's in the dataset.

Reinforcement learning (RL) adds a **preference signal**: not "here's the
perfect answer," but "that answer scored a 7 out of 10." Over many iterations,
the model learns to produce higher-scoring responses, even ones it was never
explicitly shown.

## The Core Idea

In supervised learning (pretraining, SFT), the model is shown an input and the
**correct answer**, then nudged to match it.

In reinforcement learning, **nobody tells you the correct answer.** Instead:

```text
1. The agent takes an action (generates a response)
2. The environment gives back a reward (a number: positive = good, negative = bad)
3. The agent adjusts its behavior to get more reward over time
```

That's the entire loop. No labels. No "here's the right output." Just: "that
worked" or "that didn't."

## A Concrete Example: CartPole

A pole is balanced on a cart. The cart can move left or right. The pole's angle
is the **state**.

```text
Episode:
  State:  Pole tilted 5° right, cart moving left
  Action: Push cart right
  Reward: +1 (pole is still upright)
  New state: Pole tilted 3° right (better!)

  State:  Pole tilted 3° right, cart moving right
  Action: Push cart right
  Reward: +1 (still upright)
  New state: Pole tilted 1° right (even better!)

  ...

  State:  Pole tilted 90° (fell over)
  Reward: 0
  Episode ends.
```

The agent's goal: keep the pole upright as long as possible (maximize total
reward). It starts by flailing randomly. Over thousands of episodes, it
discovers: "when the pole tilts right, push the cart right." It was never *told*
that rule. It found it through trial and error.

## The Key Terms

| Term            | Meaning                                                          | LLM analogy                                  |
|-----------------|------------------------------------------------------------------|----------------------------------------------|
| **Agent**       | The thing making decisions                                       | The LLM                                      |
| **State**       | The current situation the agent observes                         | The prompt + conversation history            |
| **Action**      | What the agent does                                              | Generating a response                        |
| **Reward**      | A number scoring how good the action was                         | A score from a reward model or human         |
| **Policy**      | The agent's strategy: "given this state, what action do I take?" | The model's weights (they define the policy) |
| **Episode**     | One complete run from start to finish                            | One prompt → one response → one score        |
| **Environment** | The thing that responds to actions with rewards                  | The reward model or evaluation function      |

## How It Connects to What You Already Know

If the agent's "brain" is a [neural network](NeuralNetwork.md) (and in modern 
RL, it always is), then the weight updates work the **same way** as in 
pre-training:

```text
1. FORWARD PASS: feed the state through the network → get an action
2. REWARD: the environment scores the action → one number
3. LOSS: derived from the reward ("how much worse was this than I could have done?")
4. BACKPROP: compute gradient for every weight
5. UPDATE (AdamW): nudge the weights
6. REPEAT
```

The only difference from supervised learning is **where the loss comes from**:

|              | Supervised (pretraining, SFT)  | Reinforcement                                        |
|--------------|--------------------------------|------------------------------------------------------|
| **Feedback** | "The correct answer is *this*" | "That action scored 7 points"                        |
| **Timing**   | Immediate (per token)          | Often delayed (reward comes after the full response) |
| **Data**     | Fixed dataset                  | Generated by the agent's own actions                 |
| **Goal**     | Minimize error vs. labels      | Maximize total reward over time                      |

## The Credit Assignment Problem

In a 40-move chess game, which move was responsible for winning? In an LLM
response of 500 tokens, which 20 tokens made the response good (or bad)?

This is the **credit assignment problem**: the reward arrives at the *end* of a
sequence, but you need to figure out which individual actions (token
predictions) were responsible. RL algorithms solve this by distributing the
final reward back across the steps that led to it, with later steps typically
getting more credit (they had more information available).

This is what makes RL genuinely harder than supervised learning. In SFT, every
token has a clear target. In RL, the "target" is a single number at the end, and
you have to figure out how to apportion it.

## Exploration vs. Exploitation

At any moment the agent faces a choice:

- **Exploit:** do what I already know works (pick the highest-probability
  action)
- **Explore:** try something new that *might* work better (pick a random action)

Too much exploitation → stuck in a local optimum (the model keeps producing the
same "safe" response). Too much exploration → never cashes in (the model
produces random garbage).

A common rule: "with probability ε (epsilon), do something random; otherwise do
your best-known move." That ε usually shrinks over time as the agent gets more
confident. In LLM alignment, this shows up as **temperature** during sampling:
higher temperature = more exploration, lower temperature = more exploitation.

## Why RL Is Hard to Train

RL training is notoriously unstable compared to supervised learning. The
reasons:

1. **The data is non-stationary.** The agent's own actions generate the training
   data. As the agent improves, the distribution of states it encounters
   changes, so the "dataset" is constantly shifting under you.

2. **The reward is noisy and sparse.** You might not get a meaningful reward
   signal for many steps. A single high reward at the end has to be distributed
   back across all prior actions.

3. **Small changes cascade.** A tiny weight update changes the policy, which
   changes which states the agent visits, which changes what rewards it gets,
   which changes the next weight update. This feedback loop can cause
   oscillation or divergence if the learning rate is too high.

4. **You need multiple models in memory.** Standard RL for LLMs 
   ([PPO](ProximalPolicyOptimization.md)) requires the policy model, a reference
   model, a reward model, and a value/critic model: four models in GPU memory 
   simultaneously.

These difficulties are exactly what DPO (file 10) was designed to eliminate.

## What RL Does NOT Do

A common misconception: the model doesn't "want" anything. There's no internal
desire, no goal representation, no "I prefer X." The reward signal is **imposed
from outside** (by a human label, a reward model, or a verifier). Gradient
descent shapes the weights so that high-reward outputs become more probable.
After enough updates, the weights *encode* a preference, but it's a statistical
pattern, not an internal want.

## The Illusion of Agent Desire  

The Agent doesn't "want" anything. That's the key insight. **There is no
desire, no goal, no preference stored in the weights.** "Wanting" is a metaphor
we project onto the process.

Here's what's actually happening mechanically:

1. **The "preference" lives outside the network.** A human labels "response A is
   better than response B," or a reward model (itself trained on human labels)
   outputs a score. That signal is *imposed from outside*.

2. **Gradient descent does the rest.** When the model produces a low-reward
   response, the loss is high, and the weights get nudged to make that output
   *less* probable. When it produces a high-reward response, the weights get
   nudged to make it *more* probable. No "wanting" — just arithmetic.

3. **After millions of updates, the "preference" is baked into the weights as a
   statistical pattern.** The network has learned: "inputs like *this* should
   produce outputs like *that* because those outputs historically correlated
   with high reward." There's no internal representation of "I prefer X."
   There's just a set of numbers that, when you run a forward pass, happen to
   produce X more often.

The analogy: a river doesn't "want" to flow downhill. Gravity just makes it so.
The weights are the river's shape; the reward signal is gravity; gradient
descent is the water carving the channel. After enough "water flows through,"
the channel *looks like* it's "aimed" at the lowest point, but it's just the
accumulated result of millions of tiny downhill nudges.

So when people say "the model learned to prefer helpful responses," they mean:
**the weights have been shaped by gradient descent so that helpful responses are
the highest-probability outputs for a given prompt.** The "preference" is an
emergent property of the weight values, not an internal desire.

## Quick Reference

| Term                  | What it is                                                    |
|-----------------------|---------------------------------------------------------------|
| **Agent**             | The decision-maker (the LLM)                                  |
| **State**             | The current situation (the prompt)                            |
| **Action**            | What the agent does (generates a response)                    |
| **Reward**            | A number scoring the action (from a reward model or verifier) |
| **Policy**            | The agent's strategy (the model's weights)                    |
| **Episode**           | One complete prompt → response → score cycle                  |
| **Credit assignment** | Figuring out which actions caused the final reward            |
| **Exploration**       | Trying new actions to discover better strategies              |
| **Exploitation**      | Sticking with known-good actions                              |
| **Non-stationarity**  | The training data changes as the agent improves               |
| **Why RL is hard**    | Noisy rewards, feedback loops, multiple models in memory      |

> **Next up:** [Reinforcement Learning from Human Feedback →](./RLHF.md)  
> How RL is specifically applied to LLMs using human preferences as the reward
> signal.
