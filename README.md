# OLSR Multipoint Relay (MPR) Selection – MATLAB Reference Implementation

**Open-source MATLAB implementation of greedy, coverage-based multipoint relay (MPR) selection for the Optimized Link State Routing (OLSR) protocol.**

This repository provides a standalone, deterministic reference implementation of the core two-hop coverage heuristic underlying MPR selection in [OLSR (RFC 3626, Section 8.3.1)](https://www.rfc-editor.org/rfc/rfc3626.html#section-8.3.1). It includes MATLAB source code, a randomised selection baseline, example network topologies, and a reproducible evaluation framework.

The implementation is intended for researchers working on **wireless ad hoc networks, mobile ad hoc networks (MANETs), wireless sensor networks (WSNs), vehicular ad hoc networks (VANETs), flying ad hoc networks (FANETs), and broadcast optimisation**. It enables the MPR selection algorithm to be studied, verified, and extended independently of full routing protocol implementations such as ns-3 and olsrd.

**Published paper:** [A Reference Implementation of a Greedy Coverage-Based Relay Selection Algorithm](https://doi.org/10.1088/2631-8695/ae6b08) — Mahdi Saleh, *Engineering Research Express*, 2026. Open access.

## Why use this implementation?

- **Reference baseline:** compare an enhanced, weighted, mobility-aware, or learning-based MPR selection scheme against a transparent greedy heuristic.
- **Correctness:** inspect strict two-hop coverage, selected relays, and uncovered nodes.
- **Reproducibility:** repeat systematic experiments using controlled random graph generation and fixed random seeds.
- **Protocol independence:** study relay-set size and computational cost without the confounding effects of routing messages, traffic, mobility, or radio models.

This is an algorithm-level implementation, not a full OLSR or OLSRv2 routing stack. It captures the core unweighted coverage heuristic on an undirected graph, rather than every protocol-specific rule in RFC 3626 (such as willingness, interface-specific selection, or optional pruning). The greedy heuristic is not guaranteed to find a globally minimum relay set.

## Quick start

The code was developed and evaluated using MATLAB R2024b. Only base MATLAB functionality is required according to the original implementation documentation.

Clone the repository:

```bash
git clone https://github.com/MSH19/MPR_Selection.git
cd MPR_Selection
```

Open MATLAB in the repository directory and run:

```matlab
demo_mpr_select
```

The script generates a connected random network, selects a node, computes its MPR set, prints coverage and relay statistics, and exports a vector PDF to `outputs/mpr_demo_topology.pdf`. To reproduce the random demo topology and selector, uncomment `rng(1)` in the demo script.

### Example: use your own network topology

```matlab
% Undirected network with seven nodes
G = graph([1 1 1 2 3 4 3 4], [2 3 4 5 6 6 7 7]);

% Select MPRs for node 1
out = mpr_select(G, 1);

disp(out.firstHop_ids)      % Expected: [2 3 4]
disp(out.secondHop_ids)     % Expected: [5 6 7]
disp(out.selected_MPRs)     % Expected: [2 3]
assert(out.coverage_ok)
```

Node 2 is mandatory because it is the only one-hop neighbour that reaches node 5. Nodes 3 and 4 each cover the remaining two-hop neighbours; the deterministic tie-break selects node 3.

To generate a random connected topology instead:

```matlab
rng(1);
N = 30;
p_extra = 0.2;
[G, info] = createConnectedNetwork(N, 1 - p_extra);
out = mpr_select(G, 1);
```

The graph generator first builds a connected spanning tree, then adds each remaining possible edge with probability `p_extra`. Its second argument is the complementary decision threshold, not the extra-edge probability itself.

## Example result

The figure illustrates MPR selection for a sample selector node (red star, node 8). Green circles denote one-hop neighbours; black squares denote strict two-hop neighbours; red rings identify the selected MPR nodes.

<p align="center">
  <img src="outputs/demo.png" width="750" alt="OLSR multipoint relay selection showing the selector, one-hop neighbours, two-hop neighbours and selected MPR nodes">
</p>

## MPR selection algorithm

For a selector node \(v\), the algorithm selects a subset of its one-hop neighbours (N1) that collectively covers all strict two-hop neighbours (N2). N2 excludes the selector itself and its direct neighbours.

The two-stage greedy heuristic proceeds as follows:

1. **Mandatory relay selection:** select any one-hop neighbour that is the sole candidate capable of reaching a particular two-hop neighbour.
2. **Greedy completion:** repeatedly choose the remaining one-hop neighbour covering the largest number of currently uncovered two-hop neighbours. Equal-coverage candidates are resolved by selecting the lowest-index node.

The algorithm stops when all strict two-hop neighbours are covered or no further progress is possible. Its coverage requirement corresponds to the core MPR concept in OLSR, while the implementation remains independent of protocol-specific mechanisms.

The same coverage formulation could be adapted to larger hop distances or weighted links; those extensions are not implemented here.

### Function interface

```matlab
out = mpr_select(G, mpr_selector);
```

- `G`: undirected MATLAB `graph` object with numerically indexed nodes.
- `mpr_selector`: index of the node selecting its MPR set.
- `out`: structure containing relay selection results and evaluation metrics.

| Output field | Meaning |
| --- | --- |
| `firstHop_ids`, `secondHop_ids` | One-hop and strict two-hop neighbourhoods |
| `selected_MPRs` | Selected relay nodes |
| `uncovered_secondHop` | Remaining uncovered two-hop nodes |
| `coverage_ok`, `coverage_ratio` | Coverage success and fraction covered |
| `n_firstHop`, `n_secondHop`, `n_mprs` | Neighbour and relay counts |
| `n_mprs_stage1`, `n_mprs_stage2` | Mandatory and greedy relay counts |
| `runtime_s` | Measured selection time, excluding neighbourhood extraction |
| `exit_flag`, `msg` | Completion status and explanatory message (0: success; 1: nothing to cover; 2: unable to complete) |

Relay reduction is calculated relative to selecting every one-hop neighbour: **1 − n_mprs / n_firstHop** (multiply by 100 for a percentage). For consistent benchmarking, the stress-test scripts calculate this directly from the counts, including cases with an empty two-hop neighbourhood; the core function returns early in such cases.

## Reproduce the published evaluation

Run the following scripts from the repository directory:

```matlab
% Greedy MPR selection stress test
mpr_stress_test

% Greedy versus randomised coverage selection
mpr_stress_test_2

% Illustrative sparse, medium and dense network figure
make_mpr_plots_1x3
```

Both stress tests use:

- 12 network sizes: 10, 20, …, 100, 150, and 200 nodes.
- 13 extra-edge probabilities: 0, 0.01, 0.02, 0.05, and 0.1 to 0.9 in steps of 0.1.
- 200 independently generated connected graphs per configuration and three randomly sampled selector nodes per graph (600 selections per configuration).
- Fixed random seed: `rng(1)`.

The scripts export summary CSV files in the repository root and figures and variability tables to `outputs/`. Both use the same figure prefix, so running one after the other replaces some previously generated outputs. Preserve separate copies of the outputs if required. Full sweeps may take time depending on the machine.

### Key results

The released [greedy versus randomised benchmark results](mpr_stress_test_results_with_random.csv) contain 156 configurations and 93,600 selector executions per method.

- The greedy implementation achieves complete two-hop coverage in all evaluated configurations.
- Relay selection requires fewer forwarders as neighbourhood redundancy increases. At an extra-edge probability of 0.4, mean relay reduction across the tested network sizes is approximately 81.9% for the greedy method versus 71.3% for the randomised baseline.
- The greedy method matches the randomised baseline on tree-only topologies and achieves higher mean relay reduction at each tested positive extra-edge probability, when averaged across network sizes.
- Mandatory relays are especially important in sparse networks; greedy completion exploits overlapping coverage in more connected networks.

These results characterise algorithm-level behaviour under static, undirected graph assumptions. Relay reduction is a proxy for potential broadcast forwarding overhead, not a measurement of packet delivery, end-to-end latency, energy consumption, or actual OLSR control traffic.

## Repository structure

| File | Purpose |
| --- | --- |
| [`mpr_select.m`](mpr_select.m) | Core greedy MPR selection implementation |
| [`mpr_select_random.m`](mpr_select_random.m) | Randomised baseline selecting only candidates that improve coverage |
| [`get_First_Second_Neighbors.m`](get_First_Second_Neighbors.m) | Extract one-hop and strict two-hop neighbour sets |
| [`getNodeMaxCoverage.m`](getNodeMaxCoverage.m) | Select the candidate with maximum additional coverage |
| [`createConnectedNetwork.m`](createConnectedNetwork.m) | Generate connected, undirected random graphs |
| [`demo_mpr_select.m`](demo_mpr_select.m) | Run a demonstration with a random topology |
| [`mpr_stress_test.m`](mpr_stress_test.m) | Evaluate the greedy heuristic |
| [`mpr_stress_test_2.m`](mpr_stress_test_2.m) | Compare greedy and randomised selection on identical graph/selector pairs |
| [`make_mpr_plots_1x3.m`](make_mpr_plots_1x3.m) | Generate the sparse/medium/dense topology illustration |
| [`plot_mpr_full_ieee.m`](plot_mpr_full_ieee.m) | Publication-quality topology plotting utility |
| [`mpr_flowchart.pdf`](mpr_flowchart.pdf) | Algorithm flowchart |
| [`mpr_stress_test_results.csv`](mpr_stress_test_results.csv) | Released greedy evaluation results |
| [`mpr_stress_test_results_with_random.csv`](mpr_stress_test_results_with_random.csv) | Released comparative benchmark results |
| [`outputs/`](outputs/) | Example output and evaluation figures |

## Research applications and limitations

Use this implementation as an inspectable algorithm-level baseline for routing research, multipoint relay selection, set-cover heuristics, and broadcast optimisation in multi-hop wireless networks.

Possible extensions include link-quality-aware and energy-aware MPR selection, mobility-aware relay selection for MANETs, VANETs and FANETs, and data-driven forwarder selection for IoT and wireless sensor networks. These are research directions rather than implemented features. The current evaluation does not model mobility, spatial radio propagation, interference, packet loss, asymmetric links, or protocol-level performance.

The published experiments used MATLAB R2024b on Windows 11 (Intel Core i7-1250U, 16 GB RAM). Measured runtimes depend on the platform and should not be treated as hardware-independent guarantees.

## Citation

If you use this software, benchmark against it, or extend the MPR selection framework in your research, please cite the peer-reviewed paper:

Mahdi Saleh, “A reference implementation of a greedy coverage-based relay selection algorithm,” *Engineering Research Express*, vol. 8, no. 10, article 105205, 2026. DOI: [10.1088/2631-8695/ae6b08](https://doi.org/10.1088/2631-8695/ae6b08).

Published 15 May 2026 by IOP Publishing. Included in the Early Career Researchers Collection 2026.

```bibtex
@article{Saleh2026MPR,
  author  = {Saleh, Mahdi},
  title   = {A reference implementation of a greedy coverage-based relay selection algorithm},
  journal = {Engineering Research Express},
  year    = {2026},
  volume  = {8},
  number  = {10},
  pages   = {105205},
  doi     = {10.1088/2631-8695/ae6b08},
  url     = {https://doi.org/10.1088/2631-8695/ae6b08}
}
```

## License and contact

The software is released under the [MIT License](LICENSE). The accompanying article is open access under CC BY 4.0.

For technical questions, suggestions, or issues with the implementation, use the [GitHub Issues](https://github.com/MSH19/MPR_Selection/issues) page.

**Author:** [Mahdi Saleh](https://github.com/MSH19) · [ORCID 0000-0002-6690-5510](https://orcid.org/0000-0002-6690-5510)
