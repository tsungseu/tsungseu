<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tsungseu/tsungseu/main/assets/banner-dark.svg">
  <img alt="UAI" src="https://raw.githubusercontent.com/tsungseu/tsungseu/main/assets/banner-light.svg" width="100%">
</picture>

<h3>From Edge Experience to Continuous Learning</h3>

</div>

**UAI** is a research and engineering initiative building edge-native data and learning infrastructure for Physical AI. It has two research directions: **UAIBot** for embodied intelligence and **UAIDriving** for autonomous driving.

**Principles:** autonomy first · human on demand · edge-selected experience · quality-gated data · evidence-gated deployment

## Research Directions

<table>
<tr>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tsungseu/tsungseu/main/assets/uaibot-dark.svg">
  <img alt="UAIBot" src="https://raw.githubusercontent.com/tsungseu/tsungseu/main/assets/uaibot-light.svg" width="164">
</picture>

**Edge-Native Robot Learning**

- Autonomous experience discovery with on-demand human intervention
- Experience valuation, episode construction and ZeroQC quality gating
- Imitation learning, real-world reinforcement learning and continuous policy improvement

</td>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tsungseu/tsungseu/main/assets/uaidriving-dark.svg">
  <img alt="UAIDriving" src="https://raw.githubusercontent.com/tsungseu/tsungseu/main/assets/uaidriving-light.svg" width="256">
</picture>

**Edge-Native Driving Data Loop**

- Shadow-mode scenario discovery and long-tail scenario mining
- Event-driven acquisition, edge quality gating and fleet-to-cloud pipelines
- Data-centric training, end-to-end model evaluation and closed-loop optimization

</td>
</tr>
</table>

## Learning Loop

**E-NRLL** is a core UAI architecture for edge-native data and learning loops. RoboHub is one of its engineering implementations.

`Discover` → `Capture` → `ZeroQC` → `Dataset` → `Train` → `Benchmark` → `Model Gate` → `Deploy` → `Feedback` ↺

| Stage | Output |
| --- | --- |
| Discover | High-value experience candidates |
| Capture | Raw episodes and sensor streams |
| ZeroQC | Synchronized, quality-gated episodes and QC reports |
| Dataset | Traceable, versioned training datasets |
| Train | Candidate models and training metrics |
| Benchmark | Performance, robustness and runtime metrics |
| Model Gate | Evidence-based release decisions |
| Deploy | Versioned deployments and runtime telemetry |
| Feedback | Prioritized experience candidates for the next learning cycle |

*The loop describes the target architecture. Implementation and validation status varies by component.*

## Open Source

We aim to build reusable infrastructure for Physical AI, from edge experience acquisition to continuous learning. Open-source releases are in preparation.
