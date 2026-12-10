# Anomaly-Driven Reinforcement Learning in Point Maze

This project is part of Yannick Schäfer's bachelor's thesis. It asks whether
negative examples can help an anomaly detector provide a better reward signal
for an agent learning to reach a goal in Point Maze.

The repository currently contains the setup for the experiments.

## Getting started

Install [uv](https://docs.astral.sh/uv/getting-started/installation/), then run
these commands in a terminal:

```sh
git clone https://github.com/boommasterxd/bsc-implementation.git
cd bsc-implementation
uv sync --locked --extra cpu
```

For GPU setup, replace `cpu` with `xpu` for Intel Arc, `rocm` for the
AMD Radeon 8060S, or `cuda` for NVIDIA.

## Documentation

- [Point Maze](https://robotics.farama.org/envs/maze/point_maze/) describes the
  maze, observations, actions, and rewards.
- [Stable-Baselines3 PPO](https://stable-baselines3.readthedocs.io/en/v2.9.2/modules/ppo.html)
  documents the training library.
- [`pyproject.toml`](pyproject.toml) lists the project dependencies and GPU options.

## License

The project is available under the [MIT License](LICENSE).
