<div align="center">

<img src="assets/banner.jpg" alt="FreeFall — Beyond the established." width="100%" />

<br />

# FreeFall Origin

### Beyond the established.

**Open research on lower-resource, non-backpropagation computation for machine intelligence.**

[Main repository](https://github.com/freefall-origin/freefall-origin) &nbsp;·&nbsp; [Research roadmap](https://github.com/freefall-origin/freefall-origin/blob/main/docs/ROADMAP.md) &nbsp;·&nbsp; [Results](https://github.com/freefall-origin/freefall-origin/blob/main/docs/RESULTS.md) &nbsp;·&nbsp; [Contributing](https://github.com/freefall-origin/freefall-origin/blob/main/CONTRIBUTING.md)

![Status](https://img.shields.io/badge/status-early--stage%20research-2f6fbf?style=flat-square)
![Version](https://img.shields.io/badge/prototype-v0.4.0-2f6fbf?style=flat-square)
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
      Only active inputs are gathered during prediction. Counted active-input forward work is about <strong>13&times; lower</strong> than a dense-equivalent layer at the base setting, but fairness tests found no wall-clock win and compute-matched dense baselines underfit for the same reason.
    </td>
    <td width="33%" valign="top">
      <h3>Local learning</h3>
      A synaptic row updates only when its prediction error exceeds a threshold. Relative to <em>ungated local learning</em>, this cuts local edge writes by <strong>1.6&ndash;6.7&times;</strong> depending on load and shift. It is not a demonstrated write win over tuned dense Adam.
    </td>
    <td width="33%" valign="top">
      <h3>Surprise-gated</h3>
      After unannounced rule changes, the gate opens transiently and speeds recovery: <strong>1,000 vs 1,450&ndash;1,500</strong> steps for the ungated local learner on synthetic switch tests (E2/E5).
    </td>
  </tr>
</table>

> **Scope matters &mdash; and so do negative results.** This prototype did not establish an accuracy or efficiency advantage. On a synthetic sparse-event task, a tuned one-pass dense Adam baseline matches or beats PG-PAN, is better calibrated, and runs ~12&ndash;16&times; faster in CPU wall time (E4). Stress tests (E5) show the gate's write/recovery effect survives switches and drift only relative to ungated local learning, shrinks under load, and fails a non-additive XOR control. On a natural eventized handwritten-digit task (E6), tuned dense linear and MLP-64 baselines match or beat PG-PAN with no decisive wall-time penalty; dense MLP-64 is significantly better on F1, exact pattern accuracy, and BCE. PG-PAN is **not** a demonstrated efficient alternative to backpropagation or a scaling architecture. The program has opened **Cycle 3** under a stricter target: at matched or greater capability, &le;20% of a tuned baseline on every measured resource axis (see the [Cycle 3 plan](https://github.com/freefall-origin/freefall-origin/blob/main/docs/CYCLE3_PLAN.md)).

[Read the full results and limitations →](https://github.com/freefall-origin/freefall-origin/blob/main/docs/RESULTS.md)

## How we work

| Principle | What it means in practice |
|---|---|
| **Falsifiable first** | Every mechanism gets a pre-declared success criterion, matched baselines, and a clear path to being wrong. |
| **Resource-fair** | We report accuracy next to forward work, weight writes, memory, and wall time — not accuracy alone. |
| **Honest by default** | Negative results, calibration costs, and abandoned prototypes stay in the record. |
| **Open and reproducible** | Code, seeds, raw results, and limitations are public. Independent replication is the goal, not an afterthought. |

## Roadmap

- **Now** — Cycle 3 Stage 0 (gate, harness, R0 calibration) and Stage 1 are complete. H05 RVSEE and H07 PREC were killed under pre-registered rules. **H08 RHEM** (fixed phase-interference sparse memory, no training scenes) is the first narrow Stage 1 survivor: held-out F1/PA **1.000** vs codebook-aware dense MLP-64 **0.9749** on fresh seeds 711–715, with 0.0009 s training, 68 MB peak RSS, 12,288 model bytes and 1.636 µs/sample. It still fails the strict 80% gate on inference/model-size axes (0.454 / 0.407), energy is unmeasured, and the task is a synthetic toy with HRR/VSA/phase-coding prior art — not a general AI claim. See the [H08 protocol](https://github.com/freefall-origin/freefall-origin/blob/main/docs/STAGE1_PROTOCOL_H08.md) and [Stage 1 results](https://github.com/freefall-origin/freefall-origin/blob/main/docs/STAGE1_RESULTS.md).
- **Next** — Run the registered RHEM-F Stage 2 screen (3 scaling sizes, 4 noise levels, 1 varied-timing condition; fresh held-out seeds 721–725) against tuned dense codebook-aware baselines, with pre-declared parity and resource rules. The [Stage 2 protocol](https://github.com/freefall-origin/freefall-origin/blob/main/docs/STAGE2_PROTOCOL_H08.md) is registered before the held-out run; no result yet.
- **Exploratory enabler (started early at user direction)** — FFL (FreeFall Language) v0.1 under `lang/`: a typed straight-line kernel language with `phase_kernel`, `field_recall`, and `wta_logits` first-class, a static resource manifest, and Python/NumPy codegen. Dev-validated bit-identical to RHEM-F on one seed (5/5 tests), no native backend, no speedup/resource claim; recorded as a protocol deviation, not a Stage 2 pass. See [Stage 3 plan](https://github.com/freefall-origin/freefall-origin/blob/main/docs/STAGE3_LANGUAGE_PLAN.md).
- **Later** — Language/compiler/hardware co-design performance claims only if a surviving mechanism or profiling justifies it and measured gains are shown separately from the architecture; no frontier/strong-AI claim before broad capability parity, real hardware/energy/cost measurement, and independent replication.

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
