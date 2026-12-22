<div align="center">

<img src="assets/banner.jpg" alt="FreeFall — Beyond the established." width="100%" />

<br />

# FreeFall Origin

### Beyond the established.

**Open research on lower-resource, non-backpropagation computation for machine intelligence.**

[Main repository](https://github.com/freefall-origin/freefall-origin) &nbsp;·&nbsp; [Research roadmap](https://github.com/freefall-origin/freefall-origin/blob/main/docs/ROADMAP.md) &nbsp;·&nbsp; [Results](https://github.com/freefall-origin/freefall-origin/blob/main/docs/RESULTS.md) &nbsp;·&nbsp; [Contributing](https://github.com/freefall-origin/freefall-origin/blob/main/CONTRIBUTING.md)

![Status](https://img.shields.io/badge/status-early--stage%20research-2f6fbf?style=flat-square)
![Version](https://img.shields.io/badge/prototype-v0.1.0-2f6fbf?style=flat-square)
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
      Only active inputs are gathered during prediction. On the current synthetic task, active-input forward work is about <strong>13&times; lower</strong> than a dense-equivalent layer.
    </td>
    <td width="33%" valign="top">
      <h3>Local learning</h3>
      A synaptic row updates only when its prediction error exceeds a threshold. At the tested operating point this cuts local weight writes by about <strong>4.6&times;</strong>.
    </td>
    <td width="33%" valign="top">
      <h3>Surprise-gated</h3>
      After an unannounced rule change, the gate opens transiently and adaptation recovers faster than the ungated local learner on the current benchmark.
    </td>
  </tr>
</table>

> **Scope matters.** These are measured results on one synthetic sparse-event prediction task. PG-PAN is slightly less accurate and less calibrated than dense baselines, and it is **not** a validated general AI architecture. Natural-data, deep-stack, hardware, and energy advantages remain untested.

[Read the full results and limitations →](https://github.com/freefall-origin/freefall-origin/blob/main/docs/RESULTS.md)

## How we work

| Principle | What it means in practice |
|---|---|
| **Falsifiable first** | Every mechanism gets a pre-declared success criterion, matched baselines, and a clear path to being wrong. |
| **Resource-fair** | We report accuracy next to forward work, weight writes, memory, and wall time — not accuracy alone. |
| **Honest by default** | Negative results, calibration costs, and abandoned prototypes stay in the record. |
| **Open and reproducible** | Code, seeds, raw results, and limitations are public. Independent replication is the goal, not an afterthought. |

## Roadmap

- **Now** — Harden the v0.1.0 PG-PAN prototype: compute-matched baselines, capacity and interference stress tests, deeper prior-art checks.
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
