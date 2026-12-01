---
title: From one point addition to a Shor estimate for secp256k1
slug: from-one-point-addition-to-a-shor-estimate-for-secp256k1
date: 2026-11-30
status: published
series: Circuit Design
series_order: 3
excerpt: What 14 ECDSA.fail circuits reveal about the qubit and gate costs of
  Shor’s algorithm
tags:
  - Shor's algorithm
  - resource estimation
  - quantum arithmetic
authors:
  - Monit Sharma
canonical_url: https://monitsharma.github.io/writing/from-one-point-addition-to-a-shor-estimate-for-secp256k1/
medium_url: https://medium.com/@_monitsharma/from-one-point-addition-to-a-shor-estimate-for-secp256k1-dea80fc7b6a9
github_url: https://github.com/MonitSharma/elliptic_curve_dsa
draft: false
---

![A teal elliptic curve with copper points flows into parallel quantum circuit lines on ivory paper.](https://cdn-images-1.medium.com/max/1024/1*GDt_epVCVz-ZqazCzRdFWQ.png)

Editorial illustration of elliptic-curve point addition and quantum circuit gates. Created with ImageGen.

A fast point addition earns its place in Shor’s algorithm only if it still works when a quantum register chooses the point being added. ECDSA.fail gives the circuit that point as ordinary classical data. Going from one setting to the other is an interface change, and ignoring it can make a resource estimate look better than it is.

We built **shor-convert** to measure the difference. Across 14 leaderboard circuits whose lifts used no extra working qubits, the modeled trade-off ranged from **226.7 million Toffolis at 809 logical qubits** to **32.9 million at 1,481 qubits**. A useful middle point uses **1,186 qubits and 52.1 million Toffolis per kept run**, compared with 89.8 million at 1,191 qubits for Babbush et al.’s low-qubit design under our common accounting. A kept run is a run that the model treats as surviving the point-addition failures we count. Recovery of the key is a separate outcome. [Explore the full-run estimates](https://monitsharma.github.io/portfolio/work/ecdsa/#frontier).

![Two panels show modeled Toffolis per kept run versus logical qubits. The frontier ranges from 226.7 million Toffolis at 809 qubits to 32.9 million at 1,481. The close-up compares 52.1 million at 1,186 qubits with the Babbush estimate of 89.8 million at 1,191.](https://cdn-images-1.medium.com/max/1024/1*hPGXk6lPlaJqSyVBUa8hng.png)

Figure 1. (a) Modeled full-Shor costs across converted circuits and window sizes, on a logarithmic gate axis. (b) Close-up of the matched-budget region. The staircase gives the lowest cost within each qubit budget. The Babbush and Schrottenloher reference points use the study’s assembly convention.

## What the leaderboard measures

In ECDSA, a private key is a number and the public key is the curve point obtained by multiplying a fixed generator by that number. Shor’s algorithm can recover the hidden number through interference. For the resource count, the expensive part is the arithmetic that repeatedly adds curve points. The benchmark isolates one such addition so that many different circuit designs can be checked under the same scorer. [Read the ECDSA.fail paper](https://arxiv.org/abs/2609.09582).

Two axes matter. **Logical qubits** describe the protected quantum workspace at its busiest moment. A **Toffoli** flips one bit when two controls are both set. It is a useful accounting unit because it is expensive to realize fault-tolerantly in many architectures. The challenge ranks the product of peak width and mean executed Toffolis. The lowest-width, lowest-gate and lowest-product entries can all be different.

My October low-gate entry recorded **746,089 mean executed Toffolis at 1,464 qubits**. In its last optimization pass, idle wires held intermediate Boolean products long enough to reuse them, then returned to zero. A separate entry earned a lower product score at 1,234 qubits. Both are historical challenge results. The November snapshot already had different leaders on all three objectives. [See the entries and their verification](https://monitsharma.github.io/portfolio/work/ecdsa/#leaderboard).

![Two panels show the November point-addition leaderboard. The full view marks the width leader at 630 qubits. The close-up separates the 700,479-Toffoli gate leader, the product leader, and my October results.](https://cdn-images-1.medium.com/max/1024/1*s2mr7SKpWFVwY-WwhETyCw.png)

Figure 2. ECDSA.fail results for one classical-offset point addition, based on 4,095 officially scored submissions as of 28 November 2026. (a) Full leaderboard on a logarithmic gate axis. (b) Low-gate region on a linear axis. Diamonds mark my two October entries.

## Making the added point quantum-selected

Shor’s algorithm groups exponent bits into windows. A window can be in a superposition of addresses, so the accumulated point must remain coherent with the table entry each address selects. We audited the original operation streams to see where the classical addend entered the computation. Across the tested kernels it fed single-qubit operations and CNOTs, with zero Toffolis directly conditioned on the addend.

That made it possible to load the required bits in groups and hold them in workspace the arithmetic left idle. In my 1,464-qubit kernel the lift added roughly **13 mean Toffolis per addition before pricing the lookups**. That is the marginal cost of replacing the addend-dependent controls. The full-run estimate also pays for table reads and for the window register. A narrower exploratory kernel needed hundreds of extra working qubits for the lift, so it fell outside the displayed frontier.

## Why window size changes the result

A wider window handles more exponent bits per addition, but each extra address bit doubles the number of entries in a full lookup. On my circuit, a 10-bit window needs 51 additions after the initial lookup. A 13-bit window needs 39. At 17 bits the count falls to 31, but table reads make the total substantially higher. Under our lookup model, 13 bits gives **31.7 million mean Toffolis per run**, before the adjustment for failures. Readers can change the window and circuit on the project page. [Try the interactive window sweep](https://monitsharma.github.io/portfolio/work/ecdsa/#assembly).

![Two line charts show how window size affects cost. Point additions fall from 51 to 31 as the window widens from 10 to 17 bits, while table lookup costs rise. The combined mean cost is lowest at 13 bits and 31.7 million Toffolis.](https://cdn-images-1.medium.com/max/1024/1*WIC6UTECSLjA7zxFmodpbA.png)

Figure 3. (a) Mean Toffolis per modeled run by component, including the initial lookup. (b) Point additions after the initial lookup. The lowest estimated mean cost is 31.7 million Toffolis at 13 bits, before adjusting for kernel failures.

## What the verification establishes

We reproduced the official scorer metrics from public source. Two anchor streams also matched their published hashes byte for byte. For the paired census, we ran a parent and its lifted version on the same **131,072 fresh shots** per kernel. We counted wrong points, relative-phase errors and workspace left in the wrong state. Some parent circuits passed their scored packets and still showed rare dirty workspace on fresh inputs. Those outcomes go into the failure rate.

The headline model takes the static worst-case Toffoli count for one run and divides by the modeled probability of surviving all additions. It uses a one-sided 95% upper estimate of the per-addition failure rate, assumes independent failures across additions, and uses the censused layout’s rate when pricing other window sizes for that kernel. Toy curves tested the assembly and key recovery at small sizes. The secp256k1 verification covered the arithmetic kernels, while the complete logical costs came from the assembly model. Hardware timings add further assumptions about error correction, gate scheduling and table access. [See the verification and hardware notes](https://monitsharma.github.io/portfolio/work/ecdsa/#verification).

## How this fits with other Shor estimates

Long et al. already demonstrated a coherent windowed variant of one ECDSA.fail kernel. Guang et al. independently used a leaderboard kernel in a multi-run construction. Our contribution is a reusable conversion and measurement workflow across a range of widths. For comparison, Initio Intelligence reports 28.05 million Toffolis per run at 1,457 qubits and 35.54 million per certified recovery under its standard decoder. Its recovery denominator differs from our modeled keep rate. Luo et al. show another part of the trade-off with an 835-qubit estimate that spends far more gates. The 1.55–2.30× range from our matched-budget comparison applies to the Babbush and Schrottenloher designs under our common model. [Long et al.](https://arxiv.org/html/2609.09582v2) · [Guang et al.](https://arxiv.org/abs/2611.31585) · [Initio Intelligence](https://initiointelligence.com/papers/shor-secp256k1-frontier.pdf) · [Luo et al.](https://arxiv.org/abs/2607.13816) · [Babbush et al.](https://arxiv.org/abs/2603.28846) · [Schrottenloher](https://arxiv.org/abs/2606.02235).

## What carried over from our RSA work

We found in _Shared Lookups and Lazy Residues_ that several pieces of RSA-2048 arithmetic asked different tables the same question. Sharing the lookup saved work, and retaining intermediate values made cleanup cheaper. Here, table reads were a small share of the cost near the best window on my kernel, and the same techniques offered little leverage. What carried over was the way we measured progress: compare at the same qubit budget, count the cost of cleanup, and make the assumptions about repeated runs visible. [RSA-2048 Shor project site](https://monitsharma.github.io/portfolio/work/shor-quantum-factoring/?view=runtime) · [RSA paper](https://arxiv.org/abs/2611.08907) · [Companion Medium article](https://medium.com/@_monitsharma/how-we-cut-the-cost-of-shors-arithmetic-for-rsa-2048-8eca041d1408).

The cheap additions come from the ECDSA.fail community. Our secp256k1 manuscript, _From Point Addition to Full Attack_, documents the conversion, resource model and checks. The manuscript and converter are still in preparation for public release. The interactive site already has the challenge history, author credits, window sweep and full-run comparison. [ECDSA project site](https://monitsharma.github.io/portfolio/work/ecdsa/) · [Point-addition research and challenge code](https://github.com/MonitSharma/elliptic_curve_dsa).
