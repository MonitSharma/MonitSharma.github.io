---
title: How we cut the cost of Shor’s arithmetic for RSA-2048
slug: shor-arithmetic-rsa-2048
date: 2026-11-09
status: published
series: Quantum Factoring
series_order: 5
excerpt: One quantum table lookup can serve several primes. At 2,050 logical
  qubits, our circuit uses an estimated 54.4% fewer Toffoli gates than the
  retuned serial reference.
tags:
  - quantum factoring
  - Shor's algorithm
  - resource estimation
  - quantum arithmetic
authors:
  - Monit Sharma
canonical_url: https://monitsharma.github.io/writing/shor-arithmetic-rsa-2048/
medium_url: https://medium.com/@_monitsharma/how-we-cut-the-cost-of-shors-arithmetic-for-rsa-2048-8eca041d1408
draft: false
updated: 2026-12-01
paper_url: https://arxiv.org/abs/2611.08907v2
---

![Three curves relate physical qubits to projected factoring days. Neutral-atom bars show the best balanced circuit that fits memory is slower, while the best space-efficient circuit that fits is faster.](https://cdn-images-1.medium.com/max/1024/1*stbT0v9hQr3h1I84vNqngA.png)

Projected RSA-2048 runtimes in four hardware models (paper, Fig. 4). Panel (a) shows the physical-qubit and runtime trade-offs for surface code, LDPC-cat and Pinnacle 1.0. Panel (b) compares the two neutral-atom processors with their tuned references. Hatched bars require more than the published 1,480 logical qubits of memory.

Imagine asking a database for the same row eight times, once for each column you need. You could ask for all eight columns in one query. A similar opportunity turned up in the quantum arithmetic used to factor RSA-2048. The circuit was repeatedly looking up the same address in different tables. We packed the answers together.

We applied this idea to [Craig Gidney’s 2025 construction](https://arxiv.org/abs/2505.15917) in our paper, [_Shared Lookups and Lazy Residues_](https://arxiv.org/pdf/2611.08907v2). The revised paper benchmarks 42 circuits and follows the trade-off from logical gates to physical runtime. You can explore the results in the [interactive project page](https://monitsharma.github.io/portfolio/work/shor-quantum-factoring/).

## One address, several answers

Shor’s algorithm needs to work with powers of a number modulo the integer being factored. The reference circuit makes that arithmetic manageable by working with remainders modulo many small primes. Each prime has its own table, but in one costly stage, every table is addressed by the same chunk of exponent bits.

A Toffoli gate flips a target qubit when its two controls are both 1. Toffolis are costly to implement in many error-corrected architectures, so they’re a useful unit for comparing circuits.

In this construction, the Toffoli cost of the lookup itself is driven mainly by the number of possible addresses. The lookup can return a wider answer at roughly the same Toffoli cost. We put the entries for several primes side by side in each row and split the returned word into its pieces. The wider answer still takes extra workspace and has to be moved and used.

We isolated this change in a matched comparison. With the same lookup window, register trimming, and checkpoint settings, sharing one lookup across three primes reduced the estimated Toffoli count by **30.7%**. The largest group we benchmarked shares a lookup across 37 primes.

## Keep the intermediate results and reduce once

Quantum arithmetic has a cleanup bill. Temporary registers have to be returned to zero while preserving the computation’s output and relative phases. In one stage of the reference circuit, the cleanup recomputes intermediate remainders. We keep those remainders as checkpoints instead. That uses extra qubits and lets us subtract the same values we added on the way forward.

Keeping the checkpoints also lets us postpone modular reduction. For example, 17 and 2 represent the same remainder modulo 5. If there is room for 17, the circuit can carry the larger value through the next multiplication. We call these _lazy residues_. The revised circuit feeds the final multiplication directly into the Chinese-remainder accumulator and also uses narrower logarithm registers. The paper proves that the core changes preserve the reference output and relative phases under the stated register-width conditions.

![The diagram contrasts repeated address decoding with one shared read, then maps compressed logs, checkpoints, lazy residues, the fused accumulator update and phase corrections onto the arithmetic stages.](https://cdn-images-1.medium.com/max/1024/1*gd9mN1Cv9qbEiOLOapPZ0A.png)

How the arithmetic changes (paper, Fig. 1). In the reference configuration, the initial lookup stage accounts for about 61% of the Toffoli gates and residue cleanup for another 23%.

## What happens at the same qubit budget?

Giving the reference circuit more qubits can also reduce its gate count. At each cap, we choose the cheapest single-prime setting in a 534,240-setting search. The serial reference gets the arithmetic refinements it can use and can choose its own repetition setting. We count expected Toffoli gates per factoring, including repeated and discarded runs. The repetition setting s determines the nominal number of runs.

- **1,450 logical qubits.** With two primes per lookup and _s_ = 8, the estimate is 2.9896 billion Toffolis versus 3.94 billion for the serial reference, a **24.0% reduction**.
- **1,685 logical qubits.** With eight primes per lookup and _s_ = 8, the estimate is 1.7244 billion versus 3.20 billion, a **46.2% reduction**.
- **2,050 logical qubits.** With 16 primes per lookup and _s_ = 8, the estimate is 1.3479 billion versus 2.96 billion, a **54.4% reduction**.
- **2,998 logical qubits.** With 37 primes per lookup and _s_ = 3, the estimate falls to 0.8277 billion versus 2.93 billion, a **71.8% reduction**. At this setting, wider exponent registers trade space for four nominal runs instead of nine.

Those estimates come from eight sampled benchmark evaluations of each of 42 circuits. Twelve circuits have exact overflow certificates across all auxiliary primes. For the other 30, including the 2,998-qubit design, the benchmark extrapolates an allowance from sampled primes. The lowest estimate assumes four nominal runs. One extra run would raise it from 0.8277 billion to about 1.035 billion Toffolis.

![Blue estimates fall below the retuned serial curve as the qubit budget grows, reaching about 0.83 billion gates near 3,000 logical qubits.](https://cdn-images-1.medium.com/max/1024/1*9bNBJckumx5fR8j357quKw.png)

Expected Toffoli gates at each logical-qubit cap (paper, Fig. 3). The solid grey curve is the retuned serial reference. Blue circles mark s = 8 and triangles mark other repetition settings. The shaded gap shows the savings at the same qubit cap.

## What would it take to run Shor’s algorithm on RSA-2048?

The numbers above describe the circuit: how many error-protected _logical qubits_ it needs and how many Toffoli gates it uses. A hardware estimate adds the _physical qubits_ needed to encode those logical qubits, detect errors, and supply the resources for gates. It also estimates elapsed time from the device’s speed, how much work can run in parallel, and how often the circuit has to be repeated. These studies model a future machine running the full computation. None reports an RSA-2048 factorization performed on hardware.

- **Surface codes.** Gidney and Ekerå estimated about 20 million physical qubits and eight hours in 2021. Gidney’s 2025 design estimated fewer than a million physical qubits and less than a week under the same basic hardware assumptions. The later circuit uses more Toffoli gates and fewer factories to supply them, trading time for a smaller machine. [2021 study](https://quantum-journal.org/papers/q-2021-04-15-433/) · [2025 study](https://arxiv.org/abs/2505.15917)
- **Neutral atoms.** Cain and colleagues model RSA-2048 designs with about 11,000–13,000 atoms whose runtimes stretch into decades. Their faster design projects 97 days with about 102,000 atoms by doing much more work in parallel. The models assume an error correction cycle of 1 millisecond. [Cain et al.](https://arxiv.org/html/2603.28627v1)
- **Pinnacle 1.2.** Iceberg Quantum reports 72,000 physical qubits and 3.7 days at a 0.1% physical error rate and a 1 microsecond code cycle. At a tenfold lower error rate, its model gives 48,000 qubits and just under a day. These estimates combine a compiled circuit with simulated error correction. [Pinnacle 1.2 release](https://www.iceberg-quantum.com/blog/releases/pinnacle-1-2/)
- **Superconducting cat qubits.** Pappalardo and colleagues estimate 22,593 physical cat qubits and 3.14 days for their compiled layout, under a model with strongly suppressed bit flips. A more parallel layout in the same study uses about 611,000 cat qubits to bring the estimate down to 1.25 hours. [Pappalardo et al.](https://arxiv.org/abs/2610.37839)

A qubit count makes sense alongside the runtime, error model, and layout it comes with. The cat-qubit study makes this especially clear: the same team can estimate a run in hours or days by choosing how much hardware to devote to parallel work.

The earlier stories in this series look at these hardware trade-offs in more detail. [Quantum Factoring series](https://medium.com/@_monitsharma/list/quantum-factoring-8d25eddc0b4d)

## The hardware decides how much time you save

A wide lookup saves gates when several primes share the work of decoding an address. The time savings depend on how a machine handles the wider output. In [Gidney’s surface-code model](https://arxiv.org/abs/2505.15917), our 1,450-logical-qubit design takes 2.66 days on 997,192 physical qubits, compared with 3.10 days on about 980,000 for our reconstructed reference. The fastest design uses 2,925 logical qubits and takes 16.2 hours on 3.18 million physical qubits. The 1,861-logical-qubit design uses the least spacetime, 1.84 million physical-qubit-days.

![The left plot highlights 2.66 days below one million physical qubits and a 16.2-hour point on a larger machine. The right plot highlights a minimum of 1.84 million qubit-days.](https://cdn-images-1.medium.com/max/1024/1*4bthEyhhyh8F-FW0d3KvKg.png)

Surface-code runtime and spacetime across 42 circuits (paper, Fig. 6). The 2,925-logical-qubit circuit runs fastest in the model. The 1,861-logical-qubit circuit uses the least spacetime, about 39% below the reconstructed 2025 reference.

We also see different trade-offs across hardware. In the [Pinnacle 1.0 model](https://arxiv.org/abs/2602.11457v1), the two-prime circuit takes 6.05 days versus 14.99 days for the retuned reference at a budget of 109,860 physical qubits. In the [LDPC-cat model](https://arxiv.org/abs/2610.37839), the 2,925-logical-qubit circuit takes 0.561 days on 51,703 physical qubits versus 0.642 days for the fastest published single-chip design that fits that footprint. Within [Cain et al.’s](https://arxiv.org/abs/2603.28627) 1,480-logical-qubit memory, the balanced processor takes 29.3 years versus 25.4 for its tuned reference. The space-efficient processor takes 91.7 years versus 109.5. These projections use the published timing and error models. Compiling each design for its target architecture would test the effects of routing, scheduling and retries.

## What this paper is useful for

If you’re designing a fault-tolerant machine, our circuits give you several ways to spend the same logical qubit budget. A processor with room for wide lookups can test larger groups of primes. A processor that moves small chunks of data can test smaller groups or keep checkpoints without sharing. The next step is to compile those choices for the target machine and measure how much time and workspace each needs.

If you’re building resource estimates, the open benchmark lets you rerun the comparisons, tune the reference at the same qubit budget, and price the same arithmetic on another architecture. That gives people assessing the long-term risk to RSA a better input to their estimates: a smaller logical circuit whose hardware cost can be tested explicitly.

Preprint on arXiv · [Read the revised paper (v2)](https://arxiv.org/pdf/2611.08907v2). The [earlier rsabench archive on Zenodo](https://zenodo.org/records/23991044) contains benchmark code and results.

Website · [Explore the interactive charts and hardware comparisons](https://monitsharma.github.io/portfolio/work/shor-quantum-factoring/).

Cite:

```bibtex
@misc{sharma2026sharedlookupslazyresidues,
      title={Shared Lookups and Lazy Residues: Fewer Toffoli Gates for Factoring RSA-2048},
      author={Monit Sharma and Hoong Chuin Lau},
      year={2026},
      eprint={2611.08907},
      archivePrefix={arXiv},
      primaryClass={quant-ph},
      url={https://arxiv.org/abs/2611.08907},
}
```
