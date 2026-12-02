# HighOrderConsensus-DelayMargin

MATLAB scripts that design the coupling gains of a high-order consensus protocol so that it
reaches a **prescribed delay margin**: the agents, each modelled as a chain of M integrators,
still reach agreement over a directed graph when the information they exchange arrives with
any delay up to a chosen value.

This is the code for the paper:

> P. Trindade, P. Batista, R. Cunha, "Delay-margin design in consensus for high-order
> integrator agents", *Automatica*, vol. 174, 112173, 2025.
> [doi:10.1016/j.automatica.2025.112173](https://doi.org/10.1016/j.automatica.2025.112173)

## Requirements

- MATLAB R2021a or later (the plots use `Name=Value` arguments).
- Optimization Toolbox (`fsolve`).
- Signal Processing Toolbox (`phase`).

## Quick start

Run any of the three examples from the repository root:

```matlab
Example_Algorithm1
Example_Algorithm2
Example_Algorithm3
```

Each script sets up the same problem (6 agents on a directed graph, order M = 11, prescribed
delay margin of 0.1 s), designs the gains with one of the paper's algorithms, simulates the
delayed consensus dynamics with a delay just below the margin, and plots the agents' states
converging.

The simulation runs for 600 s with a 0.5 ms step, so it takes a while and uses around 1 GB of
memory. Shorten `T` in the script for a quick check.

## The three algorithms

All three follow the same steps: choose the open-loop zeros, find the smallest gain that
stabilises the protocol, compute the gain crossover frequencies and the delay margin they give,
then scale the gain and zeros to reach the prescribed margin. The final gains are the
coefficients of the polynomial `g`. They differ in what is assumed about the graph:

| Script | Algorithm | What it needs |
|---|---|---|
| `Example_Algorithm1.m` | Algorithm 1 | The Laplacian's eigenvalues. Zeros can be placed freely (the example spreads them over a range of natural frequencies) |
| `Example_Algorithm2.m` | Algorithm 2 | The Laplacian's eigenvalues. Zeros are placed on an arc set by a damping parameter, which simplifies finding the phase crossover frequencies |
| `Example_Algorithm3.m` | Algorithm 3 | Only bounds on the eigenvalues (smallest and largest modulus, largest phase). The example computes the bounds from `eig()` and loosens them on purpose, to show the method |

To use them on your own problem, change the problem data at the top of a script: the
prescribed margin `bar_tau_d`, the order `M` and the Laplacian `L`.

## Citation

If you use this code, please cite the paper:

```bibtex
@article{trindade2025delaymargin,
  author  = {Trindade, Pedro and Batista, Pedro and Cunha, Rita},
  title   = {Delay-margin design in consensus for high-order integrator agents},
  journal = {Automatica},
  volume  = {174},
  pages   = {112173},
  year    = {2025},
  doi     = {10.1016/j.automatica.2025.112173}
}
```

## License

BSD 3-Clause. See [LICENSE](LICENSE).
