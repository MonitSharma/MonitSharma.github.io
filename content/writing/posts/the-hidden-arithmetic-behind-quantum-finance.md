---
title: The Hidden Arithmetic Behind Quantum Finance
slug: the-hidden-arithmetic-behind-quantum-finance
date: 2026-11-04
status: published
series: Circuit Design
series_order: 2
excerpt: How compact state and language-model-assisted design reduced the
  arithmetic behind two complex financial contracts.
tags:
  - quantum finance
  - quantum arithmetic
  - circuit optimization
authors:
  - Monit Sharma
canonical_url: https://monitsharma.github.io/writing/the-hidden-arithmetic-behind-quantum-finance/
medium_url: https://medium.com/@_monitsharma/the-hidden-arithmetic-behind-quantum-finance-dcd6f4c5aa47
draft: false
updated: 2026-12-01
paper_url: https://arxiv.org/abs/2611.04431v2
---

![Two flow diagrams. The autocallable updates three running index sums, forms temporary weighted combinations and updates call and knock-in records. TARF updates one running index sum, looks up date-specific payments and tracks accrual and termination.](https://cdn-images-1.medium.com/max/1024/1*l0cRTEMHCHaxLTclkUFOwg.png)

How the circuits carry state between dates. The autocallable updates three index sums and tests its barriers. TARF uses one running index to look up payments and update accrual. Figure 1 of the revised paper.

A financial contract can fit on a few pages and still be surprisingly expensive to calculate. Its payment might depend on three assets, a barrier crossed months ago, and whether the contract should have ended early. Today’s price alone does not tell you what the investor receives.

Now imagine evaluating those rules across a large collection of possible futures. That is the work hiding inside many derivative-pricing problems. The final answer is an average; producing each term in that average can be the difficult part.

In the revised paper, our lowest-cost circuits reduce the product of Toffoli-equivalent gates and peak live logical qubits by **4.17× for the autocallable** and **5.52× for the target accrual redemption forward (TARF)**. Those gains are relative to references that already avoid computing prices with coherent exponentials. The cheapest circuits can also be more sensitive to paths that land close to a contract threshold. [Explore the interactive plots and circuit comparisons on the project page.](https://monitsharma.github.io/portfolio/work/quantum-derivative-pricing/)

The idea connecting these results is quite practical: reconsider what the circuit needs to remember. Before getting to the circuits, though, it helps to understand the contracts they are trying to calculate.

## A contract that can end before maturity

An autocallable is a structured contract that can terminate automatically on a scheduled observation date if its underlying assets meet a specified condition. The payment depends on the contract’s rules, and the possibility of an early exit changes the paths we need to track.

Our benchmark is a three-asset, worst-of autocallable. “Worst-of” means that the weakest-performing asset matters. Imagine each asset starts at a relative price of 100. At a call date, all three must be at least 110 for the early-payment condition to be met. Prices of 112, 115 and 111 meet it; prices of 112, 115 and 109 do not.

There is also a downside barrier at 70. If any asset falls below it at a monitoring date, that event can activate a terminal loss if the contract survives without being called and the worst asset finishes below its starting level. A later recovery does not erase the earlier barrier event.

So the computation has to remember more than the latest prices. It needs to know whether a call has occurred and whether the downside barrier has been breached. Our benchmark has **20 monitoring dates and five scheduled call dates**. These are fixed research rules, not a calibrated market product.

## A contract with a running target

A target accrual redemption forward, or TARF, has a different kind of memory. It makes a sequence of payments and keeps a running total. Once that total reaches a target, the contract ends. A separate knockout condition can end it earlier.

In our 26-date benchmark, the underlying starts at 20 and the accrual target is 5. Prices between 20 and the knockout level of 30 generate positive payments; prices from 15 up to 20 generate none; below 15, the payment is negative, with twice the exposure to the difference from 20. Reaching 30 knocks the contract out before that date’s payment.

The target clips the last payment. If 3 has already accrued and the next eligible payment would be 4, the contract pays only 2 and stops at 5. Negative payments, meanwhile, reduce the running total. They are not silently replaced with zero.

This gives us a second path-dependent problem. The same current asset price can lead to different remaining payments depending on what has already accrued and whether the contract is still alive.

## Why a quantum algorithm still has to do the bookkeeping

To price either contract under a chosen model, we average its discounted payments over possible market paths. Classical Monte Carlo does this by sampling paths, evaluating the payments and averaging them.

Quantum amplitude estimation offers a better dependence on the desired precision in the ideal query model: it can use quadratically fewer calls to a payoff calculation than Monte Carlo. But every call needs an actual implementation of the contract rules. [Chakrabarti et al.](https://quantum-journal.org/papers/q-2021-06-01-463/) studied the resources required for quantum pricing with autocallable and TARF benchmarks, providing the setting we build on.

Those calls have an extra constraint. In ordinary software, we can overwrite temporary values. A coherent quantum circuit must clear its workspace correctly so that leftover information does not interfere with the larger computation. Updating a price, testing a barrier, and undoing temporary calculations can all cost gates and qubits.

Our question is about that work: can we make the reversible payoff arithmetic cheaper while understanding the approximation errors it introduces?

## Keep the running total, reconstruct the detail

Think about tracking your spending. If the next question only needs your total, you probably keep a running sum. You do not rebuild it from every receipt each time. You retain extra details when another rule needs them.

The market model in our benchmarks offers a similar opportunity. Each random shock is selected by a five-bit integer index. The shock grid is equally spaced, the model coefficients are fixed, and the observation dates are uniformly spaced. Together, these choices mean that current log-returns can be reconstructed from cumulative sums of the indices.

For the autocallable, the factor-sum design keeps **three exact 10-bit market-state counters**, alongside the contract’s history. It reconstructs weighted quantities temporarily when a barrier decision or terminal payoff needs them. For TARF, one index sum, accrual tracking and date-dependent lookup tables avoid much of the repeated price reconstruction.

The contract memory stays. A sum describing the current market state cannot tell us whether an earlier barrier was crossed or how much has already been paid. What changes is the amount of wide arithmetic state carried between dates.

At the end, the arithmetic produces a payoff angle: a number that a later quantum rotation can use to encode the payment. We study the arithmetic after the market inputs have been loaded and before that rotation and the estimation algorithm.

<span id="the-language-model-proposes-the-circuit-has-to-pass-the-checks"></span>

## How circuit designs earn their scores

Our design process follows the evaluator-guided approach of [Gu et al.](https://arxiv.org/abs/2610.22367) Language-model agents proposed circuit programs, then evaluation tools gave them feedback to guide revisions. Claude Opus 5.5 was used for the original searches. A later optimization stage used Gemini 4 Neon and could build on the earlier circuits, proofs and selected stress inputs.

The useful output is a program we can inspect and measure. Separate tools recount its resources and check its behavior. The authors set the tasks and rules and interpret the results. A convincing explanation from the model does not establish that the circuit is correct.

Early runs included human hints and full-repository access, some early exact model identifiers are unavailable, and the six retained TARF programs share one design lineage. The results measure the circuits we obtained. Comparing the reliability of design methods would require repeated trials under matched conditions.

## Reading the resource plots

The plots put Toffoli-equivalent gates on the horizontal axis and peak live logical qubits on the vertical axis. Moving left means fewer gates. Moving down means fewer qubits. The gate axis is logarithmic, so equal horizontal distances represent equal ratios.

We combine the two resources into **TQ = Toffoli-equivalent gate count × peak live logical qubits**. The dashed curves join designs with the same product. We check financial accuracy separately.

![Three plots of Toffoli gates versus peak live qubits. The lowest gate–qubit products are 4.17 times lower for the original autocallable, 5.52 times lower for TARF and 4.29 times lower for the second autocallable setting, each against its compact reference.](https://cdn-images-1.medium.com/max/1024/1*b_sWrV-l0uQDIPuuZ4kCiA.png)

Figure 2 of the revised paper. R divides the reference’s gate–qubit product by the circuit’s product. The three panels use the log-return, payment-lookup and transferred log-return references, respectively. Hollow circles show candidates that received screening only.

For the **autocallable**, the log-return reference uses 16,810 Toffoli-equivalent gates and 556 logical qubits. The factor-sum circuit uses 7,551 gates and 518 qubits for a **2.39×** lower product. The hardened design reaches **2.87×** with 6,888 gates and 472 qubits. The lowest-product design reaches **4.17×** with 5,075 gates and 442 qubits.

For **TARF**, the payment-lookup reference uses 28,428 gates and 384 qubits. The windowed circuit uses 8,381 gates and 269 qubits for a **4.84×** lower product. The cap-hardened design reaches **4.98×** with 7,921 gates and 277 qubits. The lowest-product design reaches **5.52×** with 7,553 gates and 262 qubits.

The comparison starts from compact references. The autocallable reference compares log returns directly, following [Wang and Kan](https://doi.org/10.22331/q-2024-10-23-1504). The TARF reference uses payment lookups. Against our reconstructions of the price-space arithmetic in Chakrabarti et al., the improvements are 1,250× to 2,180× for the autocallable and 966× to 1,100× for TARF. Avoiding coherent exponentials accounts for most of that larger gap.

The counts cover the logical arithmetic that writes the payoff angle. A complete pricing system also needs market-distribution loading, payoff rotation, amplitude estimation and physical error correction.

<span id="an-hhl-improvement-with-a-visible-tradeoff"></span>

## Fewer gates and qubits for the HHL angle

We also used a separate arithmetic calibration from HHL, the [Harrow–Hassidim–Lloyd algorithm for linear systems](https://arxiv.org/abs/0811.3171). Here the task is to calculate a rotation angle from an encoded input. It is a compact way to test numerical circuit design outside the two financial contracts.

The published point in [Gu et al.](https://arxiv.org/abs/2610.22367) uses 1,348 Toffoli gates and 115 qubits. Our Booth-polynomial circuit uses 1,057 gates and 126 qubits, a 14.1% lower product with a tradeoff in qubits. The **lowest-product signed-Booth circuit uses 987 gates and 113 qubits**. Its product is 111,531, about **28% lower** than the published point, with two fewer qubits.

![Two HHL resource plots with a zoom around 1,000 Toffoli gates. The minimum-product signed-Booth circuit uses 987 Toffolis and 113 qubits, compared with 1,348 Toffolis and 115 qubits for the published point.](https://cdn-images-1.medium.com/max/1024/1*k7VHm4_g6Mo8fJRGG3sAPA.png)

Figure 5 of the revised paper. The lower panel zooms in on the Booth-polynomial circuit, five signed-Booth variants and the published point from Gu et al. Rings mark the two signed-Booth variants with exact logical proofs.

Five signed-Booth variants trade small changes in gate count against qubit count. All five passed the exhaustive numerical angle check over 2,031,616 inputs at a tolerance of 10⁻⁷ radians. The 987-gate and 972-gate variants also have exact logical proofs, as does the Booth-polynomial circuit.

The logical proofs establish the circuits’ integer action. The separate numerical comparison checks how closely those integer outputs approximate the target angle. The resource counts cover the rotation-angle calculation within HHL.

<span id="a-million-successful-tests-can-still-miss-the-interesting-cases"></span>

## What happens near a threshold?

A reversible circuit can execute its integer rules exactly and still give a different payment when rounding moves a path across a threshold. We check the circuit’s integer action, compare its angle with the financial reference and test difficult cases around the contract thresholds.

For both the factor-sum and hardened autocallable circuits, computational certificates establish the coherent integer action for every encoded path, incoming output-accumulator value and measurement record. That includes preserving the input, restoring the workspace and cancelling unwanted phases.

The **hardened autocallable** checks every asset at every monitoring date and removes terminal overflow. It exceeds the 10⁻⁵-radian tolerance on **6 of 900** selected threshold paths, compared with **241 of 900** for factor-sum and **520 of 900** for the lowest-product design. In separate million-path task-reference holdouts, the three designs had zero, zero and four violations, respectively. The factor-sum circuit also had zero in a separate million-path comparison against an independent high-precision reference.

For **TARF**, the cap-hardened design had **0 violations in 400** selected paths near the accrual cap, compared with 47 for the windowed design and 33 for the lowest-product design. The corresponding million-path task holdouts found four, zero and two violations. The windowed design also had zero in its separate independent-reference study. Paths below the retained price-index window can still cause wrong payments, and TARF has no all-input coherent-action proof.

For the two proved autocallable designs, a numerical lattice calculation estimates the chance of exceeding the angle tolerance under the benchmark’s discrete loading law at **6.248 × 10⁻⁸** for factor-sum and **3.56 × 10⁻⁸** for the hardened version. The corresponding signed pricing biases are −2.625 × 10⁻⁶ and +1.01 × 10⁻⁵ contract units. The calculation bounds omitted probability mass. The probabilities and biases are numerical estimates without certified enclosures.

The selected paths are diagnostic cases chosen to probe thresholds. Their counts describe those tests. The later designs could see the selected inputs during development, and their million-path samples were drawn at a recorded seed.

<span id="the-result-that-did-not-travel"></span>

## What changes when the market parameters change?

We changed the autocallable’s volatilities and correlation and kept the contract rules fixed. A generic adaptation of the factor-sum design used 5.58 times the gate–qubit product of the transferred log-return reference.

Refitting the arithmetic to the second setting recovered the saving. The shift-add design reached 1.35×, and the barrier-centred circuit reached **4.29×** with 4,944 gates and 441 qubits. That cheapest circuit exceeded tolerance on 55 of 66 selected extreme paths, versus 26 for the transferred reference. This is evidence for a second setting with its own fitted circuit.

## What I hope this makes easier to see

Quantum finance is often introduced through the number of samples an algorithm can save. This work looks inside one of those calls, where representations, temporary values and contract memory determine how expensive the arithmetic becomes.

A language model helped us explore those choices. Resource recounts, logical verification and financial-error analysis made the resulting circuits assessable. The next step is to connect components like these to complete pricing implementations and understand how the tradeoffs change as the problems grow.

For me, the useful design lesson is the running total: keep the information the next step needs, reconstruct the detail when required, and be precise about what gets forgotten. That is a good question to ask of a quantum circuit — and a productive place to involve a language model.

[Read the revised paper on arXiv](https://arxiv.org/abs/2611.04431v2) or [download the code and computational records on Zenodo](https://doi.org/10.5281/zenodo.24556531).

Citation

```bibtex
@misc{sharma2026reducingarithmeticcostquantum,
  title={Reducing the arithmetic cost of quantum derivative pricing with language-model circuit design},
  author={Monit Sharma and Hoong Chuin Lau},
  year={2026},
  eprint={2611.04431},
  archivePrefix={arXiv},
  primaryClass={quant-ph},
  url={https://arxiv.org/abs/2611.04431}
}
```
