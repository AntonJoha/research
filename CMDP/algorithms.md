# Algorithms for CMDPs

## 1. Deep Deterministic Policy Gradient (DDPG)
- **Actor-Critic Framework**: Separate deterministic policy and value function networks.
- **Target Networks**: Stabilize training by decoupling target updates.
- **Use Case**: Robotics, continuous state-action spaces.

## 2. Proximal Policy Optimization (PPO)
- **Clipped Objective**: Prevents large policy updates.
- **Use Case**: High-dimensional environments (e.g., games).

## 3. Soft Actor-Critic (SAC)
- **Entropy Regularization**: Encourages exploration.
- **Use Case**: Multi-agent systems, complex environments.

## Implementation Tips
- **Hyperparameters**: Batch size, learning rate, exploration noise.
- **Code Snippets**: PyTorch-based implementations available.

## References
- [DDPG Paper](https://arxiv.org/abs/1509.02971)
- [PPO Paper](https://arxiv.org/abs/1707.06457)
- [SAC Paper](https://arxiv.org/abs/1801.01270)

## Next Steps
- Add case studies to `case_studies.md`.
- Explore theoretical extensions.