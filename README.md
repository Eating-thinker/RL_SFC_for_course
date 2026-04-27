# Reinforcement Learning for SFC Deployment in LEO Satellite Networks

This repository contains an ongoing final project on **Service Function Chaining (SFC) deployment in Low Earth Orbit (LEO) satellite networks**. The project focuses on how to intelligently deploy virtual network functions under dynamic satellite topology, limited onboard resources, and service latency constraints.

## Project Status

This project is **still under development**. At the current stage, the repository mainly records the project direction, problem setting, and planned methodology. The implementation and experiments will be added in future updates.

## Problem Description

LEO satellite networks are becoming an important infrastructure for global connectivity. Compared with terrestrial networks, LEO systems provide wider coverage and lower latency, but they also introduce several new challenges:

- Satellites are constantly moving, so the network topology changes over time.
- Onboard resources such as CPU, memory, and bandwidth are limited.
- SFC deployment must satisfy multiple constraints, including latency, resource availability, and service continuity.
- The decision space grows quickly as the number of satellites and service requests increases.

In this project, the target problem is:

> How can we efficiently deploy a sequence of virtual network functions in a dynamic LEO satellite network while balancing latency, resource utilization, and feasibility constraints?

## Why SFC in LEO Networks Matters

Service Function Chaining allows network services to be constructed as an ordered sequence of virtual network functions, such as:

`Firewall -> NAT -> IDS`

In LEO satellite networks, SFC is important because future satellite systems are expected to support:

- global internet access
- satellite-based edge computing
- flexible and on-demand network services
- intelligent traffic management across dynamic environments

Efficient SFC deployment is therefore a key requirement for next-generation satellite networking.

## Planned Methodology

The project will explore a **Reinforcement Learning (RL)-based deployment framework** for SFC placement in LEO satellite networks.

### Core idea

Traditional optimization methods such as ILP or MILP can produce strong solutions, but they are often too slow for large-scale and dynamic environments. Heuristic approaches are faster, but they may not generalize well or adapt effectively to topology changes.

Since the optimal deployment policy is usually unknown in advance, RL is a promising approach because it can learn near-optimal decisions through interaction with the environment.

### Preliminary RL design

The problem is expected to be modeled as a **Markov Decision Process (MDP)**:

- `State`:
  current satellite topology, node resource availability, link bandwidth, link delay, and pending SFC demands
- `Action`:
  select a satellite node for deploying the next virtual network function in the chain
- `Reward`:
  encourage low latency and efficient resource usage, while penalizing overload and constraint violations

### Candidate algorithms

The implementation will likely start from one or more of the following methods:

- `DQN`
- `PPO`
- other Deep Reinforcement Learning variants suitable for sequential decision-making

## Expected Implementation Environment

The project is planned to be implemented in the following environment:

- `Python 3`
- `PyTorch` for deep reinforcement learning models
- `NumPy` for numerical operations
- `NetworkX` for graph and topology modeling
- `Gymnasium` or a custom simulation environment for RL interaction
- `Matplotlib` and `Pandas` for analysis and visualization
- `Jupyter Notebook` for early-stage prototyping and experiments

## Planned System Workflow

The expected workflow is:

1. Build or simulate a dynamic LEO satellite network topology.
2. Generate SFC requests with resource and latency requirements.
3. Let the RL agent observe the current network state.
4. Sequentially decide where to place each VNF.
5. Evaluate the deployment result and return a reward.
6. Train the agent to improve deployment quality over time.

## Evaluation Plan

The future implementation will likely evaluate the proposed method using:

- end-to-end latency
- SFC acceptance ratio
- resource utilization
- deployment feasibility under dynamic topology
- comparison with heuristic or random placement baselines

## Repository Structure

Current structure:

```text
.
├── final_project/
│   └── 專案開發對話紀錄SFC.pdf
└── README.md
```

The repository structure will be expanded as the implementation progresses, likely including:

```text
src/         # core implementation
env/         # simulation environment
models/      # RL models
notebooks/   # experiments and analysis
docs/        # reports, slides, and notes
```

## Future Work

The next development steps are expected to include:

- building a simplified LEO satellite network simulator
- defining the formal SFC deployment environment
- implementing RL baselines
- comparing RL against non-RL approaches
- refining the reward design and state representation

## Notes

This repository currently represents an **early-stage research and implementation plan** rather than a finished system. The goal is to gradually turn the project proposal into a reproducible prototype for experimentation and further academic work.
