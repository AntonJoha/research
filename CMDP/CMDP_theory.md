# CMDP Theory

## Core Concepts
- **Markov Property**: Future states depend only on current state and action, enabling efficient policy optimization.
- **Value Functions**:
  - **Q(s,a)**: Expected cumulative reward for action `a` in state `s`.
  - **V(s)**: Expected cumulative reward for starting in state `s`.

## Key Theoretical Insights
- **Primal-Dual Methods**: Optimize policy and value functions jointly.
- **Adversarial CMDPs**: Add adversarial components for robustness.
- **Semi-Infinite Constraints**: Handle infinite-state spaces with approximation techniques.

## References
- [Survey on Safe Reinforcement Learning](https://arxiv.org/pdf/2505.17342) (2025)
- [Adversarial CMDPs](https://arxiv.org/abs/2405.14372) (2024)

## Next Steps
- Explore algorithms in `algorithms.md`.
- Review case studies in `case_studies.md`.