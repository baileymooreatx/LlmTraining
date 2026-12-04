# Machine Learning Outline

These files explain how large language models (LLMs) are trained.

| File                                                               | Topic                               | Key concepts to cover                                                                                                                                                    | 
|--------------------------------------------------------------------|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Model Training](ModelTraining.md)                                 | **Overview**                        | The big picture: stages in order, what each produces, why the order matters                                                                                              |
| [Weights and Forward Pass](WeightsAndForwardPass.md)               | **What the network does**           | Weights, biases, layers, activation functions (ReLU), what a forward pass produces, why depth matters                                                                    |
| [Loss Functions](LossFunctions.md)                                 | **Measuring "wrong"**               | MSE, cross-entropy, why cross-entropy is used for token prediction, what the loss number means intuitively                                                               |
| [Backpropagation](Backpropagation.md)                              | **Computing the gradient**          | Chain rule, working backwards through layers, why every layer gets a gradient, the "slope" intuition, the foggy-valley analogy                                           |
| [Gradient Descent and Optimizers](GradientDescentAndOptimizers.md) | **Updating the weights**            | The update rule, learning rate, SGD vs. Adam/AdamW, what "moments" mean, why Adam is the default, learning rate schedules                                                |
| [Tokenization and Data](TokenizationAndData.md)                    | **Text → numbers**                  | Tokens, vocabularies, BPE, how a sentence becomes an index sequence, data cleaning/deduplication, corpus composition                                                     |
| [Pre-training](Pretraining.md)                                      | **Learning language at scale**      | Next-token prediction as the task, the training loop (forward → loss → backprop → update), scale (GPUs, tokens, months), what a "base model" is and what it can/can't do |
| [Supervised Fine Tuning](SupervisedFineTuning.md)                  | **Learning to be an assistant**     | Instruction/response pairs, loss on response tokens only, why the learning rate is smaller, what SFT adds (format, refusal, structure)                                   |
| [Reinforcement Learning](ReinforcementLearning.md)                 | **Learning from reward**            | Agent/action/reward/state, credit assignment, exploration vs. exploitation, how it differs from supervised learning, how the same gradient machinery applies             |
| [Reinforcement Learning from Human Feedback](RLHF.md)              | **Aligning with human preferences** | Reward model training, PPO, KL penalty, why 4 models are in memory, the "alignment tax"                                                                                  |
| [Direct Preference Optimization](DirectPreferenceOptimization.md)  | **Alignment without RL**            | Preference pairs, the DPO loss, why it's simpler, the β hyperparameter, when to use DPO vs. RLHF                                                                         |
| [Mid-Training and RLVR](MidTrainingAndRLVR.md)                     | **Newer stages**                    | Mid-training (upsampled high-quality data, longer context), RLVR (verifiable rewards for math/code), reasoning models, GRPO                                              |
| [Evaluation and Safety](EvaluationAndSafety.md)                    | **Knowing it works**                | Benchmarks, held-out sets, red-teaming, safety filtering, what "good enough" means, the feedback loop back into training                                                 |

## Neural Networks

As a refresher, there are two additional files that explain:

- [Neural Network](NeuralNetwork.md)
- [Weights](Weights.md)  
