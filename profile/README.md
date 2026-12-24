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

- **Now** — Cycle 3 Stage 0 (gate, harness, R0 calibration) and Stage 1 are complete; Stage 2 H08 RHEM-F has also run on fresh held-out seeds 721–725 (8 pre-registered conditions) and **H08 was killed**. Parity passed 7/8 conditions (clean scaling S0/S1/S2 and T=8 irregular timing at F1 1.000; bit-flip noise 0.9991/0.9949 vs 0.9771/0.9380) but failed `noise_erase75_S0` (F1 0.6349 vs best dense baseline 0.6635), and the strict 80% gate failed in all 8 (inference wall ratios 0.461–0.867, model bytes 0.237–0.528, quantized inference CPU, energy unmeasured). H05 RVSEE and H07 PREC were killed earlier under pre-registered rules. H08's Stage 1 signal remains a narrow synthetic mechanism result with HRR/VSA/phase-coding prior art — not a general AI claim. See the [H08 protocol](https://github.com/freefall-origin/freefall-origin/blob/main/docs/STAGE1_PROTOCOL_H08.md), [Stage 1 results](https://github.com/freefall-origin/freefall-origin/blob/main/docs/STAGE1_RESULTS.md), [Stage 2 protocol](https://github.com/freefall-origin/freefall-origin/blob/main/docs/STAGE2_PROTOCOL_H08.md), and [Stage 2 results](https://github.com/freefall-origin/freefall-origin/blob/main/docs/STAGE2_RESULTS.md). Cycle 4 **H13 GCPC** Stage 1 ran on fresh held-out seeds 731–735 and was **killed at Stage 1B** (`killed_stage1_resource_failed`): it passed all Stage 1A capability/anti-memorization/ablation/novelty gates on the synthetic RuleWorld task (1.000 execution accuracy on all 7 splits vs best dense 0.056–0.951; 1.000 valid novel generation on both splits vs best dense 0.074) but failed `unseen_pairs` mean inference wall (ratio 1.246 > 1.10 vs dense_mlp, driven by one host-timing outlier; four seeds 1.13–1.16 µs vs 2.3–2.8 µs). Strict 80% gate failed all 9 splits; energy unmeasured. See the [H13 protocol](https://github.com/freefall-origin/freefall-origin/blob/main/docs/STAGE1_PROTOCOL_H13.md) and [H13 results](https://github.com/freefall-origin/freefall-origin/blob/main/docs/STAGE1_RESULTS_H13.md). H13 is a narrow synthetic screen only — no frontier, 80%, novelty, or creativity claim.
- **Next** — No scaling of RHEM on this evidence. FFL v0.1 is retained as exploratory Python/NumPy tooling only; the pre-declared condition for Stage 3 performance work (Stage 2 survival plus a broad resource result) is not met. H13 GCPC is killed at Stage 1B under its pre-registered protocol (no Stage 2/scaling/language/backend work). Cycle 5 **H14 LCC** ran on synthetic CausalWorld (fresh held-out seeds 741–745) and was also **killed at Stage 1B** (`killed_stage1_resource_failed`): it passed all Stage 1A capability/anti-memorization/renaming/ablation/generation gates (LCC 1.000 `dist_acc` on all 8 splits vs best dense 0.489 on seen and ≤0.001 on non-seen; generation validity 0.966/0.967) but failed the resource survival rule on 7/8 splits because robust inference wall was 1.41–2.11× `dense_mlp` (limit 1.10×; microsecond-scale timings), despite training wall ~0.006×, ~11× lower peak RSS, 176-byte model, and 0 logical MACs. Strict 80% gate failed all 8 splits; energy unmeasured. See the [H14 protocol](https://github.com/freefall-origin/freefall-origin/blob/main/docs/STAGE1_PROTOCOL_H14.md) and [H14 results](https://github.com/freefall-origin/freefall-origin/blob/main/docs/STAGE1_RESULTS_H14.md). No Stage 2 follows; no frontier, 80%, novelty, or creativity claim. Cycle 6 returned to the conventional backprop-trained approach: the Fast & Compact Learning Lab (FCLL) Stage 0 core testbed is implemented and sanity-run on dev seeds 60–62 only ([plan](https://github.com/freefall-origin/freefall-origin/blob/main/docs/CYCLE6_PLAN.md), [Stage 0 results](https://github.com/freefall-origin/freefall-origin/blob/main/docs/STAGE0_RESULTS_FCLL.md)): greeting sanity solved by both dense MLP and tiny Transformer (not evidence); rule induction partially learned by Transformer (eval 0.359, held-out rule 0.214) vs MLP near chance; compositional commands reach 0.81–0.89 seen/renamed but 0.156 unseen depth for both. Stage 0 used fixed configs and energy `null`. Stage 1 is now complete: the pre-registered depth-coverage diagnostic (`fcll-stage1-diagnostic-v1`, registration commit `a9b4fd1`) ran once on fresh held-out seeds 761–765 ([protocol](https://github.com/freefall-origin/freefall-origin/blob/main/docs/STAGE1_PROTOCOL_FCLL.md), [results](https://github.com/freefall-origin/freefall-origin/blob/main/docs/STAGE1_RESULTS_FCLL.md)): both models are `coverage_not_supported` — at fixed 480 examples/30 epochs, covering depths 3–4 raised near-depth exact accuracy only 0.128→0.263 (`tiny_transformer`, paired +0.134) and 0.116→0.266 (`dense_mlp`, +0.150), below the pre-registered 0.20 gain threshold, with cover near <0.80 and depth-5 extrapolation 0.131/0.125 <0.50; cover lowered seen/train exact accuracy. No threshold was changed; no Stage 2 modification, H15 hypothesis, capability, fast-learning, or parameter-efficiency claim follows; H14/H13/H08/H05/H07 remain killed. Any future candidate must be pre-registered and must show matched capability plus the ≤20% resource target with measured energy before any frontier claim. Cycle 6 Stage 2 is now complete as well: the pre-registered data-vs-steps scaling diagnostic (`fcll-stage2-scaling-v1`, registration commit `2ffeb36`) ran once on fresh held-out seeds 771-775 in the Colab CPU runtime (50 isolated children, 836.8 s, energy null) ([protocol](https://github.com/freefall-origin/freefall-origin/blob/main/docs/STAGE2_PROTOCOL_FCLL.md), [results](https://github.com/freefall-origin/freefall-origin/blob/main/docs/STAGE2_RESULTS_FCLL.md)). All four non-base arms were `not_supported` for both fixed models: `data15` (7,200 examples x 8 epochs, 1,800 steps) raised near-depth exact accuracy only 0.216->0.366 (`tiny_transformer`, +0.150) and 0.244->0.297 (`dense_mlp`, +0.053), below the 0.20 gain threshold, with near <0.80 and depth-5 extrapolation 0.212/0.203 <0.50; 4x steps on 480 examples (`steps4`) gave +0.028/+0.009 near while Transformer train exact hit 0.987 with worse held-out loss. No threshold was changed, no rerun was made, and no Stage 2 mechanism modification, H15 hypothesis, capability, fast-learning, or parameter-efficiency claim follows; energy remains `null`.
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
