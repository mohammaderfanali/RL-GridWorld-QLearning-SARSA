<div align="center">
  <img src="https://cdn.freebiesupply.com/logos/large/2x/sharif-logo-png-transparent.png" width="150" height="150" alt="Sharif University Logo">
  <br><br>
  <h1 align="center">Reinforcement Learning: Q-Learning & SARSA</h1>
</div>

---

### :dart: About This Project

This repository contains the implementation for Practical Assignment  of the **Artificial Intelligence** course (Sharif University of Technology). The project, developed in a Jupyter Notebook, focuses on implementing two fundamental model-free Reinforcement Learning (RL) algorithms from scratch: **Q-Learning** and **SARSA**.

Both algorithms are tested and compared within a custom-built **GridWorld** environment.

### :robot: Core Implementations

This project is built around three main components:

1.  **:black_medium_square: GridWorld Environment**
    * A custom `GridWorld` class was implemented to serve as the environment for the agents.
    * It defines the state space (grid cells), action space (Up, Down, Left, Right), transition dynamics, and reward function (e.g., reaching terminal states).

2.  **:brain: Q-Learning (Off-Policy)**
    * Implementation of the **Q-Learning** algorithm, a classic off-policy temporal-difference (TD) method.
    * The agent learns the optimal Q-value function by greedily selecting the best next action (from $Q(s', a')$) when updating its current Q-value, regardless of the policy it's actually following (e.g., $\epsilon$-greedy).

3.  **:neural_network: SARSA (On-Policy)**
    * Implementation of the **SARSA** algorithm, a classic on-policy TD method.
    * The agent learns the Q-value function based on the *actual* action it takes under its current policy. The update rule uses the tuple $(S, A, R, S', A')$.

### :chart_with_upwards_trend: Experiments and Analysis

The notebook trains both the Q-Learning and SARSA agents within the GridWorld environment for a set number of episodes.

* **Policy:** An $\epsilon$-greedy policy is used for action selection to balance exploration and exploitation.
* **Comparison:** The total accumulated reward per episode is plotted for both algorithms.
* **Analysis:** The resulting plots are used to compare the convergence speed, stability, and final performance of on-policy (SARSA) vs. off-policy (Q-Learning) learning in this specific environment.

---

### :wrench: Tools & Technologies Used

* **Python 3**
* **Jupyter Notebook**
* **NumPy** (for numerical operations and Q-table management)
* **Matplotlib** (for plotting the reward graphs)
* **tqdm** (for progress bars during training)

---
### 👨‍💻 Author
* **Mohammadreza Monemian**
