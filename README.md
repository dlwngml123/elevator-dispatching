# Elevator Dispatching: Exhaustive Search vs. Greedy-based Dispatching

**Team B2 · DCCS309 Algorithms · Korea University · November 2026**

> **▶ Presentation video:** **[Watch on YouTube](https://www.youtube.com/watch?v=2ujhzcLB1ms)**
> **Slides:** `Algorithms_B2_Elevator Dispatching` (final presentation) · **Final data:** [`results/final_30seeds/`](results/final_30seeds/)

In a building with several elevators, the controller makes the same decision every few seconds: *a new passenger just pressed a button. Which car should take them?* This repository compares four answers to that question. All four are scored by one simulator, and we measure what each one costs in waiting time and in computation time.

**TL;DR**

- **Exhaustive search** finds the exact optimum over assignments under our fixed simulator rules, but it simulates all `3^N` assignments. At N = 10 that takes **4.44 s per input**, and each additional request triples the number of candidates.
- **EWT Greedy** is online: it only sees requests that have already arrived. At N = 10 it runs in **1.70 ms**, about **2,600× faster**, and it closes **71 %** (normal traffic) to **82 %** (peak traffic) of the waiting-time gap between Nearest-Car and the optimum.
- **Local Search** starts from the EWT answer and improves it. Across all 480 inputs it **never did worse than EWT on average waiting time**. Its *maximum* waiting time can be higher: at peak traffic with N = 50 it was 54.8 s, against 48.97 s for EWT.
- **Nearest-Car** is the textbook rule. It is the fastest, but it leaves the most waiting on the table: **+115 %** (normal) and **+279 %** (peak) above the optimum at N = 10.

---

## Table of Contents

1. [Why This Problem Matters](#1-why-this-problem-matters)
2. [Problem Definition](#2-problem-definition)
3. [Why It Is Hard](#3-why-it-is-hard)
4. [Solutions](#4-solutions)
5. [Experimental Setup](#5-experimental-setup)
6. [Results](#6-results)
7. [Trade-offs and Discussion](#7-trade-offs-and-discussion)
8. [Limitations and Future Work](#8-limitations-and-future-work)
9. [Repository Structure](#9-repository-structure)
10. [Reproducing the Results](#10-reproducing-the-results)
11. [Simulator Reference](#11-simulator-reference)
12. [References](#12-references)

---

## 1. Why This Problem Matters

Elevators are the most heavily used form of transport most people never think about.

| Figure | Source |
|---|---|
| Otis reports moving about **2.5 billion people per day**. | [Otis Worldwide, official company page](https://www.otis.com/en/company/) |
| Schindler reports that its elevators, escalators and moving walks transport **more than 2 billion people per day**. | [Schindler Group, *Annual Report 2024*, Group Review, p. 8](https://group.schindler.com/content/dam/website/group/docs/investors/2024/2024-schindler-fy-group-review-en.pdf/_jcr_content/renditions/original./2024-schindler-fy-group-review-en.pdf#page=10) |

The morning up-peak, when everyone arrives in the lobby at once, is the classic stress case for an elevator system. Waiting time has long been treated as the core service metric for elevator group control (Siikonen, 1997).

In **destination control**, passengers enter their destination floor *before* boarding, and the controller assigns them a specific car. Examples include Otis Compass 360, Schindler PORT, KONE Destination, Mitsubishi DOAS and Hyundai H.SOLUTION (official sources in [Section 12](#12-references)). Our simplified model uses destination information and makes two explicit assumptions:

- When a call arrives, both its origin and its destination are known.
- Once a car is assigned, the assignment is final in our experiment. This models a passenger being told which car to take; it is a study assumption, not a claim that every destination-control product forbids reassignment.

## 2. Problem Definition

> Given **M** elevators and a sequence of **N** requests arriving over time, assign each request to exactly one elevator so that the **average waiting time** is minimized.

| | Description |
|---|---|
| **Input** | Building (floors, number of cars `M`, start floors) and requests `(time, origin, destination)` sorted by arrival |
| **Output** | `assignment[i]`, the elevator that serves request `i` |
| **Main metric** | Average waiting time, where *wait = boarding time − request time* |
| **Secondary metrics** | Maximum waiting time (fairness) and computation time |
| **Defaults** | 20 floors · 3 cars · 2 s per floor · 5 s per stop · no capacity limit · no reassignment |

Cars follow **collective control** rules:

1. A moving car keeps its direction and serves the stops ahead of it in order.
2. A passenger boards only if the car is going their way.
3. A car turns around only when nothing is left ahead.
4. A car with no work goes idle, then starts toward new work.
5. A passenger boards only at or after their request time.

The rules above leave some edge cases undefined. The team agreed on nine additional rules, C1–C9; [Section 11](#operating-rules) lists them. **Every rule is covered by a hand-calculated unit test**, so all four algorithms are scored by the same verified referee.

## 3. Why It Is Hard

- **The search space is exponential.** With `M` cars and `N` requests there are `M^N` possible assignments, and each one has to be *simulated* to get its waiting time. Waits interact: one extra stop delays everyone already on the car.

  | N | 4 | 10 | 14 | 20 |
  |---|---:|---:|---:|---:|
  | 3^N | 81 | 59,049 | 4,782,969 | 3,486,784,401 |

- **Related allocation problems are computationally hard.** Bolat et al. (2013) discuss NP-hard car-call allocation in elevator group control. This motivates our comparison, but we do not prove that our particular simplified simulator model is NP-hard. An exponential enumeration algorithm alone is not such a proof.
- **Online decisions need a short response time.** Real-time dispatching research considers the time available for choosing a car (Sorsa, 2019). Our online methods commit when each request arrives, using only the requests received so far.

These three properties frame the whole project. An exact method gives us a reference line, and the practical question is how close a fast, online method can get to it.

## 4. Solutions

All four algorithms share one signature:

```python
def algorithm(config, elevators, requests) -> list[int]:   # assignment[i] = car id for request i
```

| Algorithm | File | Information | Decision rule | Time complexity |
|---|---|---|---|---|
| Nearest-Car | [`nearest_car.py`](algorithms/nearest_car.py) | Online | Send the closest car | `N·M` distance comparisons + one incremental simulator pass |
| EWT Greedy | [`ewt_greedy.py`](algorithms/ewt_greedy.py) | Online | Simulate every car for the new request and keep the best | `N·M` simulations; `O(N²·M)` under the simplified simulation-cost assumption below |
| Local Search | [`local_search.py`](algorithms/local_search.py) | Offline | Improve the EWT answer with single-request moves | EWT initialization + repeated single-request evaluations, at most 50 passes |
| Exhaustive | [`exhaustive.py`](algorithms/exhaustive.py) | Offline | Simulate all `M^N` assignments | `M^N` simulations |

*Online* means the algorithm sees only the requests received so far. *Offline* means it sees the full request list, including the future.

**Complexity convention (presentation slides 8–10):** Nearest-Car performs `O(N·M)` distance-comparison work while advancing one simulator incrementally to successive request times. That comparison count does not include simulator execution cost. For EWT, treating one simulation of up to `N` requests as `O(N)` gives the simplified `O(N²·M)` estimate used in the presentation. Actual tick-simulator cost also depends on the simulated time horizon and state processing.

For a fixed assignment, changing one request's car defines `N·(M−1)` neighbors. Local Search accepts improvements immediately, so its current assignment can change during a pass. That static neighborhood size is therefore not an exact count of simulations performed in a pass; the implementation evaluates at most `N·M` trial assignments per pass, in addition to initialization.

### 4.1 Nearest-Car: the traditional baseline

Nearest-Car runs as follows:

1. When a call arrives, ask the simulator where each car is. A moving car counts as being at the last floor it left.
2. Send the car with the smallest `|car floor − call floor|`. Ties go to the lower id.

**Blind spot:** distance says nothing about *direction* or *workload*. A car one floor away that is heading up to floor 20 with passengers will look ideal, even though it may take a minute to come back.

### 4.2 EWT Greedy: simulate before you decide

EWT stands for Estimated Waiting Time. When a new request arrives, the algorithm tries each car `k = 0 … M−1`. For each candidate it simulates *the requests seen so far plus this one* and keeps the car that gives the lowest **average wait over all assigned passengers**. Ties are broken by the new passenger's wait, then by car id.

Here is an example from the slides, with cars at floors 5 and 15:

| Request | Nearest-Car | EWT Greedy |
|---|---|---|
| P0: `t = 0`, floor 5 → 20 | E0 boards P0 and is busy until floor 20 | same |
| P1: `t = 1`, floor 6 → 1 | **E0**, 1 floor away → P1 waits **67 s** | **E1**, 9 floors away but free → P1 waits **18 s** |

The simulator sees what distance hides. EWT uses only information available at request time and ran quickly in our test environment. As the presentation distinguishes, [Mitsubishi DOAS](https://mitsubishielevator.com/products/elevators/machine-room-less) also uses predicted waiting and travel time to inform car allocation. The shared idea is predicted service, not an identical algorithm: the product description also considers current car occupancy and energy consumption. We have not validated our implementation for deployment in a real building.

### 4.3 Local Search: fix greedy's regrets

Local Search runs as follows:

1. Start from the complete EWT assignment.
2. For each request, try moving it to a different car and re-simulate the whole input.
3. If the total wait drops, keep the change right away (first improvement).
4. Stop after a full pass with no improvement, or after 50 passes.

EWT has to commit when a request arrives, so it cannot anticipate requests that come later. Local Search can see the whole list and go back on those commitments. In the unit-test example (N = 3, cars at floors 1, 10 and 20), moving one request from E1 to E2 lowers the average wait from **13.0 s to 9.3 s**. EWT could not have made that move, because the two requests that justify it had not arrived yet.

**Guarantee:** the search only accepts improvements, so its result is **never worse than EWT on average waiting time**. The experiment confirms this for all 480 inputs.

### 4.4 Exhaustive Search: the exact reference

Exhaustive search enumerates all `M^N` assignments, simulates each one, and keeps the lowest average wait. Ties go to the lower max wait, then to lexicographic order. There is no pruning and no early exit. The result is the *exact optimum under our operating rules*. It is a reference line, not a controller: it needs the full future and exponential time.

## 5. Experimental Setup

| Item | Setting |
|---|---|
| Building | 20 floors · 3 cars starting at floors 1, 10, 20 · 2 s per floor · 5 s per stop · no capacity limit |
| Request counts | N = 2, 4, 6, 8, 10, 20, 30, 50 |
| Arrivals | Inter-arrival time drawn uniformly from 0–10 s (integers) |
| Scenarios | **normal**: origin and destination drawn uniformly. **peak**: each request is lobby → upper floor with 80 % probability, otherwise drawn as in normal |
| Repetitions | **30 seeds per (scenario, N)**: 480 inputs and 1,920 result rows |
| Exhaustive | Exact for N ≤ 10 (59,049 candidates). Skipped for N ≥ 20 by a candidate limit set in advance, not by a timeout |
| Timing | The assignment function only, including its internal simulations. Final scoring and I/O are excluded |
| Simulator | One shared 1-second-tick simulator for every algorithm |
| Machine | Apple M3 · 16 GiB · Python 3.12.4 · matplotlib 3.10.3 · run on 2026-11-04 |
| Verification | 42 unit tests passing (27 A/B + 15 C). All 1,740 valid assignments re-scored, and all 480 inputs regenerated from their seeds and matched ([`verification.json`](results/final_30seeds/verification.json)) |

**Why N ≤ 10 for the exact method?** A pilot run on one seed measured **0.41 s** at N = 8, **4.5 s** at N = 10 and **47 s** at N = 12. Running all 60 N = 12 inputs would cost close to an hour, so we fixed the exact range at N ≤ 10 *before* the main run ([`pilot.csv`](results/final_30seeds/pilot.csv)).

## 6. Results

All numbers are means over 30 seeds. Figures show the mean ± sample SD. Source: [`results_summary.csv`](results/final_30seeds/results_summary.csv).

### 6.1 Average waiting time

| Normal traffic | Peak traffic |
|---|---|
| ![normal avg wait](results/final_30seeds/plots/normal_avg_wait.png) | ![peak avg wait](results/final_30seeds/plots/peak_avg_wait.png) |

**N = 10, the largest input in the main comparison where the optimum is known:**

| Algorithm | Normal: avg wait (s) | Normal: gap | Peak: avg wait (s) | Peak: gap |
|---|---:|---:|---:|---:|
| Nearest-Car | 24.66 ± 8.10 | 115.4 % | 28.35 ± 11.79 | 279.3 % |
| EWT Greedy | 15.44 ± 4.02 | 33.6 % | 11.74 ± 3.81 | 53.9 % |
| Local Search | 14.01 ± 3.47 | 20.4 % | 10.68 ± 3.21 | 39.1 % |
| Exhaustive | **11.74 ± 2.28** | 0 % | **8.02 ± 2.39** | 0 % |

The gap is the mean of per-input `(avg − optimum) / optimum`. Because it is a mean of ratios, it differs slightly from a ratio of the means.

**N = 50, the largest input; no optimum available:**

| Algorithm | Normal: avg wait (s) | Normal: max wait (s) | Peak: avg wait (s) | Peak: max wait (s) |
|---|---:|---:|---:|---:|
| Nearest-Car | 49.04 | 145.23 | 46.04 | 124.97 |
| EWT Greedy | 25.84 | 95.27 | 16.01 | **48.97** |
| Local Search | **22.40** | **80.93** | **14.93** | 54.83 |

What the graphs show:

1. **Compare only the algorithms run at each size.** For N = 2, 4, 6, 8 and 10, the scenario means satisfy Nearest-Car > EWT ≥ Local Search ≥ Exhaustive in average waiting time. For N = 20, 30 and 50, Exhaustive was skipped; among the three measured methods, Local Search has the lowest mean, followed by EWT and Nearest-Car. EWT and Local Search have equal scenario means at peak, N = 2. These are rankings of means over seeds, not a claim that every input has the same ordering.
2. **Nearest-Car degrades the fastest.** Its average wait roughly doubles from N = 10 to N = 50 (24.7 → 49.0 s, normal). EWT grows by about 67 % over the same range (15.4 → 25.8 s).

### 6.2 Optimality gap

| Normal traffic | Peak traffic |
|---|---|
| ![normal gap](results/final_30seeds/plots/normal_optimality_gap.png) | ![peak gap](results/final_30seeds/plots/peak_optimality_gap.png) |

The peak scenario has a larger gap for Nearest-Car than normal traffic. Each peak request has an 80 % probability of being generated from the lobby to an upper floor; the realized proportion varies by input. Distance alone can favor a nearby car even when its direction and existing stops delay pickup, as the slide 9 example illustrates. Nearest-Car's peak gap exceeds 400 % at N = 6, while EWT stays between 44 % and 68 % for N = 4–10. These results do not isolate the separate effects of lobby concentration, shared stops and unlimited capacity.

### 6.3 Computation time

| Normal traffic (log scale) | Peak traffic (log scale) |
|---|---|
| ![normal runtime](results/final_30seeds/plots/normal_runtime_sec.png) | ![peak runtime](results/final_30seeds/plots/peak_runtime_sec.png) |

| Normal traffic | N = 10 | N = 50 |
|---|---:|---:|
| Nearest-Car | 0.06 ms | 0.26 ms |
| EWT Greedy | 1.70 ms | 20.5 ms |
| Local Search | 3.66 ms | 83.1 ms |
| Exhaustive | **4,437 ms** | skipped |

Zoomed views of the small-N runtimes: [normal](results/final_30seeds/plots/normal_runtime_small.png) · [peak](results/final_30seeds/plots/peak_runtime_small.png). Max-wait plots: [normal](results/final_30seeds/plots/normal_max_wait.png) · [peak](results/final_30seeds/plots/peak_max_wait.png).

**The measurements match the complexity analysis:**

- **Exhaustive:** going from N = 8 to N = 10 multiplies the runtime by **10.7×** (0.413 → 4.437 s). The candidate count grows by 3² = 9×, and each simulation is slightly longer because it handles two more requests. Exponential growth shows up as a straight line on the log plot.
- **EWT:** going from N = 10 to N = 50 is 5× the requests and **12×** the time (1.70 → 20.5 ms). That falls between linear (5×) and quadratic (25×), which is consistent with `N·M` simulations whose cost grows with the input length.
- **Speed ratio:** at N = 10, Exhaustive takes **2,604×** (normal) and **3,210×** (peak) as long as EWT.

## 7. Trade-offs and Discussion

### 7.1 How much of the optimum does a cheap online rule recover?

Take the waiting time that Nearest-Car leaves over the optimum as 100 %. This is the room for improvement. At N = 10, the share of that room each method recovers is:

| | Room to optimum (s) | EWT recovers | Local Search recovers |
|---|---:|---:|---:|
| Normal | 24.66 − 11.74 = 12.92 | (24.66 − 15.44) / 12.92 = **71 %** | (24.66 − 14.01) / 12.92 = **82 %** |
| Peak | 28.35 − 8.02 = 20.33 | (28.35 − 11.74) / 20.33 = **82 %** | (28.35 − 10.68) / 20.33 = **87 %** |

**Interpretation within this comparison:** at N = 10, EWT's `N·M` simulations recover most of the difference between Nearest-Car and the exact assignment baseline. The two offline methods recover more, using the full request list; Exhaustive additionally evaluates every assignment. This is an observed trade-off among our four methods, not proof that further improvement requires future information or exponential time. Other online heuristics or limited-search methods could improve on EWT and would need a separate comparison.

The recovery percentages above use differences between scenario means. They are an additional analysis of the same final CSV, not the mean per-input optimality gaps reported in Section 6.1 and presentation slide 15. The industry connection on slide 18 is narrower: both our EWT and Mitsubishi DOAS use predicted waiting time to inform dispatch decisions.

### 7.2 Online vs. offline is a difference in information

Local Search and Exhaustive see the whole request list, while Nearest-Car and EWT do not. So the gap between EWT and Exhaustive is not just "greedy vs. optimal". It is partly the **value of knowing the future**. We report both groups side by side, but **offline methods are not claimed as deployable controllers**. Exhaustive answers the question "how good could any assignment be?" Local Search shows how much of that bound cheap local moves recover once the future is known.

### 7.3 Lower average wait does not guarantee a lower maximum wait

Local Search minimizes *total* wait. Moving one passenger can help several others while making that one passenger wait much longer. At peak traffic with N = 50, Local Search has a lower average wait than EWT (14.93 s vs. 16.01 s) but a **higher** maximum wait (54.83 s vs. 48.97 s). If fairness matters, the objective has to say so, for example with a max-wait penalty or a hard cap.

### 7.4 Summary

| | Wait quality at N = 10 | Measured speed | Needs future | Role in this study |
|---|---|---|---|---|
| Nearest-Car | Largest mean gap (+115–279 %) | Fastest | No | Online distance baseline |
| **EWT Greedy** | Recovers 71–82 % of the room to optimum | Milliseconds in our runs | No | Online predicted-wait baseline; real-building deployment not evaluated |
| Local Search | Recovers 82–87 % of the room to optimum | Milliseconds in our runs | Yes | Offline improvement benchmark |
| Exhaustive | Exact optimum under our fixed rules | Seconds at N = 10; candidates triple per added request | Yes | Offline exact benchmark, measured through N = 10 in the main comparison |

## 8. Limitations and Future Work

**Limitations of this study:**

- The model has 3 cars, 20 floors, integer seconds, no capacity limit and destinations known at call time. Each stop takes a fixed 5 s; extra time per boarding or alighting passenger is 0 s. Door motion and passenger-dependent transfer times are not modeled separately.
- The workloads are synthetic. The 80 % peak probability and the 0–10 s inter-arrival range are experimental assumptions, not industry statistics.
- Optimality means optimal over *assignments under fixed operating rules*. We do not optimize the car routing rules themselves.
- Each input was timed once on a laptop with other applications running. Standard deviations measure variation across seeds, not repeated-timing error.

**Directions with more time:**

1. **Hall-button mode.** Hide destinations until boarding and measure how much EWT loses.
2. **Realistic load.** Compare capacity-limited runs and extend the fixed 5 s stop model with explicit door and passenger-dependent boarding/alighting times. The simulator's capacity and extra-transfer-time options were not enabled in the final comparison.
3. **Energy objective.** Add a second goal next to waiting time; the industry is moving this way (Siikonen, 2024).
4. **Larger buildings.** Use more floors and multiple cars per shaft.
5. **Branch and Bound.** Push the exact method beyond N ≈ 10 with pruning. The assignment formulation of Ruokokoski et al. (2016) is a natural starting point.

## 9. Repository Structure

```
elevator-dispatching/
├── simulator.py              A  Shared collective-control simulator (the referee)
├── algorithms/
│   ├── round_robin.py        A  Interface example (not compared)
│   ├── nearest_car.py        B  Nearest-Car (online)
│   ├── ewt_greedy.py         B  EWT Greedy (online)
│   ├── local_search.py       B  Local Search (offline)
│   └── exhaustive.py         C  Exhaustive Search (offline, exact)
├── experiment/               C  Input generation, runner, plots, final-report rebuild
├── tests/                    B  Hand-calculated unit tests for simulator rules and algorithms
└── results/
    ├── demo.csv ...             3-seed functional check
    └── final_30seeds/           Final experiment: CSVs, 480 inputs, 10 plots, environment, verification
```

Role A wrote the simulator, role B wrote the online and local-search algorithms with their tests, and role C wrote the exhaustive search and the experiment pipeline. More detail: [`experiment/README.md`](experiment/README.md) and [`results/final_30seeds/README.md`](results/final_30seeds/README.md).

## 10. Reproducing the Results

You need Python 3.10 or later. The simulator and the algorithms use only the standard library; the plots need matplotlib.

```bash
python3 -m pip install matplotlib

# Tests (42 in total)
python3 -m unittest discover -s tests -v
python3 -m unittest experiment.test_c -v

# Full 30-seed experiment (writes to a new folder so the committed results stay intact)
python3 -m experiment.run --n 2 4 6 8 10 20 30 50 \
  --seeds $(seq 0 29) --max-assignments 59049 \
  --output results/reproduced_30seeds/results.csv
python3 -m experiment.plot results/reproduced_30seeds/results.csv \
  --output-dir results/reproduced_30seeds/plots

# Re-verify the committed final data and rebuild its 10 plots and report (no re-timing)
python3 -m experiment.report_final
```

The inputs and waiting times reproduce exactly from the seeds. Computation times depend on the machine.

## 11. Simulator Reference

The simulator takes an assignment, runs the cars second by second, and returns each passenger's wait.

```python
config    = {"num_floors": 20, "floor_time": 2, "stop_time": 5}
elevators = [{"id": 0, "floor": 1}, {"id": 1, "floor": 10}, {"id": 2, "floor": 20}]
requests  = [{"id": 0, "time": 0, "origin": 5,  "dest": 9},
             {"id": 1, "time": 3, "origin": 7,  "dest": 2},
             {"id": 2, "time": 6, "origin": 15, "dest": 18}]

from simulator import simulate, state_at, Simulator

simulate(config, elevators, requests, [0, 1, 2])
# {'wait_times': {0: 8, 1: 6, 2: 10}, 'avg_wait': 8.0, 'max_wait': 10}

simulate(config, elevators, requests, [0, 1, None])        # None = ignore that request (used by EWT)
simulate(config, elevators, requests, [0, 1, 2], trace=True)["trace"]   # event log
state_at(config, elevators, requests, [0, 1, 2], 9)        # car states just before t = 9

sim = Simulator(config, elevators, requests)               # incremental (online) mode
for i, req in enumerate(requests):
    sim.advance_to(req["time"]); states = sim.state(); sim.assign(i, 0)
sim.run()
```

Input rules:

- Floors are numbered from 1. Car and request ids run from 0 with no gaps. Times are integer seconds.
- Invalid input raises `SimulationError`. This covers origin = destination, out-of-range floors, unsorted times and mismatched ids.
- The simulation ends when every assigned passenger has boarded. Wait is defined at boarding, so later drop-offs do not change any metric.

| Option | Meaning | Default |
|---|---|---|
| `trace=True` | Also return the event log | `False` |
| `step="event"` | Skip idle seconds. Same results as `tick`; for verification only | `"tick"` |
| `config["capacity"]` | Car capacity | `None` (unlimited) |
| `config["transfer_time"]` | Extra seconds per boarding or alighting passenger | `0` |

All final measurements use `tick`. Mixing in `event` mode, which is about 10 % faster, would make the timing comparison unfair.

### Operating rules

The team agreed on these rules on 10/30, on top of the five collective-control rules in Section 2.

| # | Rule |
|---|---|
| C1 | A same-direction passenger who arrives at a floor during an ongoing stop boards at once, and the stop is not extended. |
| C2 | A passenger who arrives at an idle car's floor boards with 0 s wait, and the car still stops for 5 s. |
| C3 | Alighting and boarding on the same floor share one stop. |
| C4 | If nothing is ahead, the car turns within the same stop and also picks up opposite-direction passengers on that floor. |
| C5 | If a passenger and a car arrive in the same second, the passenger is processed first. |
| C6 | A car receives work at the request time; there is no pre-positioning. |
| C7 | The destination is known at call time and EWT may use it to estimate waits, but it becomes a stop only after boarding. |
| C8 | Decisions are made only at floors, never between floors. |
| C9 | An idle car with several tasks picks a direction by: same-floor passenger > nearest task > earliest request. |

## 12. References

**Academic**

- Bolat, B., Altun, O., & Cortés, P. (2013). A particle swarm optimization algorithm for optimal car-call allocation in elevator group control systems. *Applied Soft Computing, 13*(5), 2633–2642.
- Ruokokoski, M., Sorsa, J., Siikonen, M.-L., & Ehtamo, H. (2016). Assignment formulation for the Elevator Dispatching Problem with destination control and its performance analysis. *European Journal of Operational Research, 252*(2), 397–406.
- Siikonen, M.-L. (1997). Customer service in an elevator system during up-peak. *Transportation Research Part B, 31*(2), 127–139.
- Siikonen, M.-L. (2024). Current and future trends in vertical transportation. *European Journal of Operational Research, 319*(2), 361–372.
- Sorsa, J. (2019). Real-time algorithms for the bilevel double-deck elevator dispatching problem. *EURO Journal on Computational Optimization, 7*(1), 79–122.
- Tyni, T., & Ylinen, J. (2006). Evolutionary bi-objective optimisation in the elevator car routing problem. *European Journal of Operational Research, 169*(3), 960–977.

**Industry**

- Otis Worldwide. [Official company page](https://www.otis.com/en/company/) (company-reported figure: about 2.5 billion people moved per day). [Compass 360 destination management](https://www.otis.com/documents/d/otis-2/compass-360) (product document).
- Schindler Group (2024). [*Annual Report 2024*, Group Review](https://group.schindler.com/content/dam/website/group/docs/investors/2024/2024-schindler-fy-group-review-en.pdf/_jcr_content/renditions/original./2024-schindler-fy-group-review-en.pdf) (p. 8: more than 2 billion people per day, including elevators, escalators and moving walks). [Schindler PORT destination control](https://www.schindler.com/content/dam/website/us/docs/port/schindler-port-brochure.pdf/_jcr_content/renditions/original./schindler-port-brochure.pdf) (brochure).
- KONE. [KONE Destination](https://www.kone.com/en-us/advanced-people-flow-solutions/kone-destination.html) (official product page).
- Mitsubishi Electric. [AI-2200C control system with destination dispatch](https://mitsubishielevator.com/uploads/files/pdf/elevators/2200c_Brochure.pdf) (DOAS catalog). [Official DOAS product description](https://mitsubishielevator.com/products/elevators/machine-room-less) (predicted waiting/travel time, occupancy and energy).
- Hyundai Elevator. [H.SOLUTION catalog](https://www.hyundaielevator.co.kr/upload/catalog/H-SOLUTION%28E%29_web.pdf) (official brochure; also listed in the [official catalog downloads](https://www.hyundaielevator.com/en/customer/download/catalog)).

**AI assistance:** ChatGPT/Codex assisted with Part C implementation, documentation and presentation drafting/review. Algorithm descriptions and numerical claims are checked against the repository code, tests and committed experiment data; industry claims cite the original publications or official manufacturer documents rather than AI-generated text.
