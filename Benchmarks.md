`LogitNash` solves 6-player 5-action games in roughly 60 ms on average across the 22-distribution slate (100 runtime samples per class). GAMUT takes roughly 0.13 seconds on average to generate one such game.

## Optimized for large games

Solves dense three-player random games with 50 actions in less than a second on average on a Thinkpad Gen2.
> "But in general games of that size are probably not feasible" (Turocy, gambit/issues/261).

Fischer and Gupte (2023) solve up to five-player 10-action random games with KNITRO in a reported time of 208.8 s. We solve normally distributed random games of the same size in 0.4 s to a Nash gap of one in a million.

Gemp et al. (2022) develop ADIDAS to approximate the solution of a 4-player, 66-action Blotto game to $L_{adi}$
below 0.066 in ≈ 3 minutes. We solve the same in 30.8 seconds to a maximal unilateral deviation of 4.3×10⁷.

## Direct comparison against Gambit on GAMUT

*LogitNash.jl* implements the same quantal response continuation as the current SOTA `gambit-logit`, but tries to improve on the speed and stability. A representative slate of 22 distributions from GAMUT is shown below.

<img width="864" height="576" alt="Screenshot 2026-10-05 at 00-37-26 gambitv17beta1_vs_gamut sep12 pdf" src="https://github.com/user-attachments/assets/41068c4c-1779-4d07-bd0f-5aadb64eeaff" />

 - The runtimes required to reach $\lambda = 10^6$ of 100 samples from the six-player five-action each GAMUT distribution running on a single thread of *AMD EPYC 7543*. The label within each distribution shows the ratio of median runtimes.
 - Compared against the latest Gambit version 17.0.0-beta.1, which can be faster than v16 on some game classes.
 - You cannot be more fair than to run a comparison based on the rules of the competitor. This benchmark was specified by Turocy (2005, Section 5 Table 3) and Nudelman et al. (2004, Experimental Results: Fig. 3 and 4). Everything is run with default settings unless stated otherwise.

Note that this is not a direct port of `gambit-logit`. The path following algorithm, as well as the profile encoding is different. Compare the path tracing behavior on the game of Bach or Stravinsky:

<img width="793" height="376" alt="Screenshot 2026-10-05 at 00-48-40 stability pdf" src="https://github.com/user-attachments/assets/4422ff83-b961-4085-831a-92780d0ffb75" />

## Precision
Our new re-parametrization also makes it possible to reach more precise equilibria

<img width="793" height="258" alt="Screenshot 2026-10-05 at 01-36-24 eps fails pdf" src="https://github.com/user-attachments/assets/a1928c83-6836-4682-a008-a1866cf2c0f1" />


- Estimated ratio of unsuccessful solves depending on the desired maximum deviation incentive for 6 player 5 action *RandomGames* over 100 samples. Since Gambit always reports finding a Nash equilibrium even in case of failures, and we see no numerical reason why `gambit-logit` could not reach high precisions using its parametrization after extremely long solves, the plot instead estimates the success ratio using as the number of solves that did not complete within 100 seconds.}


## Comparison on two-player games

In my experience, *gambit-logit* is the fastest and most repeatable solver out there, and is still under active development (last commit was a few days ago). BaB methods unfortunately do not scale well on this problem and have extremely multimodal runtimes leading to frequent timeouts for moderately-sized games. It is also still the go-to comparison e.g. Ganzfried (2025), Fischer and Gupte (2023), and even the approximate solver Gemp et al. (2022) to name but a very few.

Compare the logit algorithms vs. the bilinear feasibility model of Fischer and Gupte (2023) on two-player games as the number of actions increases

<img width="793" height="800" alt="Screenshot 2026-10-05 at 00-48-35 time gap fail pdf" src="https://github.com/user-attachments/assets/93ed9bd0-e807-4b88-87a8-e5572e65cf6d" />

- Experiments executed on AMD Ryzen 7 PRO 5850U using Gurobi~13 and Gambit 16 (latest).

## Comparison against Cerny at al. (2026)

<img width="864" height="576" alt="Screenshot 2026-10-05 at 00-30-37 cerny partial 1790627183_vs_logitnash local eps1e9 pdf" src="https://github.com/user-attachments/assets/51868504-f51a-4803-b21a-09136d853ada" />
<img width="864" height="432" alt="Screenshot 2026-10-05 at 00-30-30 cerny partial 1790627183_vseps_logitnash local eps1e9 pdf" src="https://github.com/user-attachments/assets/6b9db20f-84f2-425c-b6c6-7aab1153ac0a" />

 - Comparison of the runtimes and final gaps of the solution between the early-terminated branch and bound method of Cerny et al. and our implementation. We plot the runtimes required to solve each one of 50 samples from the six-player five-action each GAMUT distribution running on AMD Ryzen 7 PRO 5850U using KNITRO 16 and Gurobi 13. The label within each distribution shows the ratio of median runtimes. Only the sum of solver runtimes without modeling overhead are reported for the sBaB-e method. Rather than trying to control for the final Nash equilibrium gap (maximal deviation incentive) of the solution of the NLP, which tends to be coupled to the rest of the programs constraints and hence changes the solution process, we matched the actual median gap instead.

## Current Bottleneck

The current bottleneck is the poor cache utilization pattern of the inner loops of the derivatives implementation (The derivatives account for almost 60% of the runtime for 6-player 5-action games). While my 5850U CPU does not support enough performance counters to confirm this, thanks to MetaCentrum, we were able to run the our benchmarks on a variety of CPUs. We would expect the improved cache architecture of Zen 5 to improve the runtime, while Zen 4 should remain roughly equivalent to Zen 3. The times for Blotto are listed below. We set the stopping condition to a maximum relative incentive of `1e-6` resulting in the following runtimes (one sample each, f32 encoded utilities, LogitNash.jl v0.2.7, the Xeon is listed by mistake :stuck_out_tongue: ):

```
 8.6 seconds AMD EPYC 9555
13.1 seconds AMD EPYC 9554
13.4 seconds AMD Ryzen 7 PRO 5850U
33.3 seconds Intel Xeon CPU E5-2650 v4 @ 2.20GHz
```

 > Computational resources were provided by the e-INFRA CZ project (ID:90254), supported by the Ministry of Education, Youth and Sports of the Czech Republic.


## References
 - Ganzfried, S. (2025). Fast Complete Algorithm for Multiplayer Nash Equilibrium. In: Sinha, A., Fu, J., Zhu, Q., Zhang, T. (eds) Decision and Game Theory for Security. GameSec 2024. Lecture Notes in Computer Science, vol 14908. Springer, Cham. https://doi.org/10.1007/978-3-031-74835-6_6
 - Miriam Fischer and Akshay Gupte. Multilinear Formulations for Computing a Nash Equilibrium of Multi-Player Games. In 21st International Symposium on Experimental Algorithms (SEA 2023). Leibniz International Proceedings in Informatics (LIPIcs), Volume 265, pp. 12:1-12:14, Schloss Dagstuhl – Leibniz-Zentrum für Informatik (2023) https://doi.org/10.4230/LIPIcs.SEA.2023.12
 - Ian Gemp, Rahul Savani, Marc Lanctot, Yoram Bachrach, Thomas Anthony, Richard Everett, Andrea Tacchetti, Tom Eccles, and János Kramár. 2022. Sample-based Approximation of Nash in Large Many-Player Games via Gradient Descent. In Proceedings of the 21st International Conference on Autonomous Agents and Multiagent Systems (AAMAS '22). International Foundation for Autonomous Agents and Multiagent Systems, Richland, SC, 507–515.
 - Černý, J., Das Gupta, S., & Kroer, C. (2026). Spatial Branch-and-Bound for Computing Multiplayer Nash Equilibrium. Proceedings of the AAAI Conference on Artificial Intelligence, 40(20), 16752–16760. https://doi.org/10.1609/aaai.v40i20.38718

If you know of any other relevant comparisons, I would like to hear from you!