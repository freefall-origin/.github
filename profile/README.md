<div align="center">

<img src="assets/banner.jpg" alt="FreeFall — Beyond the established." width="100%" />

<br />

# FreeFall Origin

### Beyond the established.

**Open research on lower-resource, non-backpropagation computation for machine intelligence.**

[Main repository](https://github.com/freefall-origin/freefall-origin) &nbsp;·&nbsp; [Research roadmap](https://github.com/freefall-origin/freefall-origin/blob/main/docs/ROADMAP.md) &nbsp;·&nbsp; [Results](https://github.com/freefall-origin/freefall-origin/blob/main/docs/RESULTS.md) &nbsp;·&nbsp; [Contributing](https://github.com/freefall-origin/freefall-origin/blob/main/CONTRIBUTING.md)

![Status](https://img.shields.io/badge/status-early--stage%20research-2f6fbf?style=flat-square)
![Version](https://img.shields.io/badge/prototype-v0.2.0-2f6fbf?style=flat-square)
![License](https://img.shields.io/badge/code-Apache--2.0-1f3864?style=flat-square)
![Docs](https://img.shields.io/badge/docs-CC--BY--4.0-1f3864?style=flat-square)

</div>

---

## Why FreeFall Origin

Most frontier capability today comes from scaling dense backpropagation. It works — but it concentrates enormous amounts of compute, energy, and data in a single recipe.

FreeFall Origin asks a different question:

> **Can useful intelligence emerge from simpler, local, event-driven computational principles that cost far less to run and train?**

We do not claim to have answered that question. We are building a disciplined, open research program to find out — one falsifiable experiment at a time.

## What we are testing

Our first prototype is **PG-PAN** — a precision-gated predictive associative network.

It explores whether a single prediction-error gate can control both sparse computation and local synaptic plasticity in an associative memory, without backpropagation, optimizer state, or replay.

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>Event-sparse</h3>
      Only active inputs are gathered during prediction. In the prototype, counted active-input forward work is about <strong>13&times; lower</strong> than a dense-equivalent layer &mdash; though a fairness test found no wall-clock win at this scale.
    </td>
    <td width="33%" valign="top">
      <h3>Local learning</h3>
      A synaptic row updates only when its prediction error exceeds a threshold. Relative to <em>ungated local learning</em>, this cuts local edge writes by about <strong>4.6&times;</strong>. It is not a demonstrated write win over minibatch Adam.
    </td>
    <td width="33%" valign="top">
      <h3>Surprise-gated</h3>
      After an unannounced rule change, the gate opens transiently and recovery reaches the criterion in <strong>1,000 vs 1,500</strong> steps for the ungated local learner on the current benchmark.
    </td>
  </tr>
</table>

> **Scope matters &mdash; and so do negative results.** On one synthetic sparse-event prediction task, a development-tuned one-pass dense Adam baseline matches or slightly beats PG-PAN, is better calibrated, and runs ~12&ndash;16&times; faster in measured CPU wall time (E4 fairness test, n=5 held-out seeds). PG-PAN is **not** a demonstrated efficient alternative to backpropagation. What survives is a mechanism observation: one-pass local learning reaches the same accuracy plateau without backprop, the residual gate reduces local writes relative to ungated local learning, and it reopens after a rule switch. Natural-data, deep-stack, hardware, and energy results remain untested.

[Read the full results and limitations →](https://github.com/freefall-origin/freefall-origin/blob/main/docs/RESULTS.md)

## How we work

| Principle | What it means in practice |
|---|---|
| **Falsifiable first** | Every mechanism gets a pre-declared success criterion, matched baselines, and a clear path to being wrong. |
| **Resource-fair** | We report accuracy next to forward work, weight writes, memory, and wall time — not accuracy alone. |
| **Honest by default** | Negative results, calibration costs, and abandoned prototypes stay in the record. |
| **Open and reproducible** | Code, seeds, raw results, and limitations are public. Independent replication is the goal, not an afterthought. |

## Roadmap

- **Now** — Publish the v0.2.0 fairness result (tuned one-pass dense baselines erase PG-PAN's apparent efficiency advantage) and run capacity/overlap, multi-switch, and natural eventized stress tests with fair baselines.
- **Next** — Test the mechanism on natural sparse-event data and a two-layer local-learning stack. Publish the result either way.
- **Later** — Explore stronger alternative primitives — relational vector symbols, predictive reservoirs, compositional event schemas — and hardware-aware sparse implementations.

[See the 90-day roadmap →](https://github.com/freefall-origin/freefall-origin/blob/main/docs/ROADMAP.md)

## Contribute

FreeFall Origin is early-stage and open to collaborators who value evidence over hype.

- **Replicate** an experiment and report the environment and result.
- **Falsify** a claim — the most useful contribution is finding where an idea breaks.
- **Add a baseline** or propose a sharper benchmark.
- **Challenge the theory** or help turn a conjecture into a testable derivation.

Start with the [main repository](https://github.com/freefall-origin/freefall-origin), open an issue, or read [CONTRIBUTING.md](https://github.com/freefall-origin/freefall-origin/blob/main/CONTRIBUTING.md).

<div align="center">

<br />

**Open Research. Fundamental Innovation. Reproducible Intelligence.**

<sub>FreeFall Origin · <a href="https://github.com/freefall-origin">github.com/freefall-origin</a></sub>

</div>
