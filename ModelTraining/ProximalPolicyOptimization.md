# Proximal Policy Optimization

Proximal Policy Optimization (PPO) is the specific reinforcement learning
algorithm used in the Reinforcement Learning from Human Feedback (RLHF) step. 
It's how the model actually gets "rewarded" for writing things humans prefer.

## The Setup

In Reinforcement Learning (RL) terms, the LLM is the **policy** (the thing
making decisions). Each "action" is generating a token. The "reward" comes from
a **reward model**, a separate small [neural network](NeuralNetwork.md) trained 
on human preference data ("response A is better than response B").

## The Core Problem PPO Solves

Naive RL says: "if this response got a high reward, push the weights to make it
more likely." But if you push *too hard* in one update, the model can collapse. 
It starts outputting reward-hacking nonsense: repetitive, degenerate text that
scores high on the reward model but is useless to humans.

PPO's fix is simple: **clip how much the policy can change per update.**

```
ratio = (new probability of this token) / (old probability of this token)

If ratio > 1.1  →  clip it to 1.1   (don't make tokens >10% more likely)
If ratio < 0.9  →  clip it to 0.9   (don't make tokens >10% less likely)
```

That's the "proximal" in the name. Each update stays *proximate* (close) to 
the previous policy.

## Why It's Expensive

PPO requires **four models** in GPU memory simultaneously:

| Model                              | Role                                                                     |
|------------------------------------|--------------------------------------------------------------------------|
| Policy (the LLM being trained)     | Generates responses                                                      |
| Reference (frozen copy of the LLM) | Measures how far the policy has drifted ([KL penalty](KL-Divergence.md)) |
| Reward model                       | Scores generated responses                                               |
| Value/critic model                 | Estimates "how good is this state?" to reduce variance                   |

That's why DPO  became popular — it gets similar
alignment results using only the policy and reference model, skipping the reward
model and critic entirely.

## In One Sentence

PPO = "use a reward model to guide weight updates, but clip each update so the
model can't drift too far from where it was."
