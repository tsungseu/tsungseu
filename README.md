<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tsungseu/tsungseu/main/assets/banner-dark.svg">
  <img alt="UAI" src="https://raw.githubusercontent.com/tsungseu/tsungseu/main/assets/banner-light.svg" width="100%">
</picture>

<h3>From Edge Experience to Continuous Learning</h3>

</div>

Hi, I'm **Ian (Tsung) Hsu**, a senior researcher in autonomous driving and robotics. I'm building safe, scalable Physical AI through UAI.

**UAI (Unified Autonomy Infrastructure)** is a research and engineering initiative for edge-native data and learning infrastructure in Physical AI, with two research directions: **UAIBot** (embodied intelligence) and **UAIDriving** (autonomous driving).

**Shared architecture:** **UAI-EGLL** (Edge-Native General-Purpose Learning Loop) connects experience discovery, quality-gated data, learning and evidence-gated deployment.

**Principles:** autonomy first · human on demand · edge-selected experience · quality-gated data · evidence-gated deployment

## Research Directions

<table>
<tr>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tsungseu/tsungseu/main/assets/uaibot-dark.svg">
  <img alt="UAIBot" src="https://raw.githubusercontent.com/tsungseu/tsungseu/main/assets/uaibot-light.svg" width="164">
</picture>

**Edge-Native Robot Learning Loop (E-NRLL)**

- Autonomous experience discovery with on-demand human intervention
- Experience valuation, episode construction and ZeroQC quality gating
- Imitation learning, real-world reinforcement learning and continuous policy improvement

</td>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tsungseu/tsungseu/main/assets/uaidriving-dark.svg">
  <img alt="UAIDriving" src="https://raw.githubusercontent.com/tsungseu/tsungseu/main/assets/uaidriving-light.svg" width="256">
</picture>

**Edge-Native Driving Learning Loop (E-NDLL)**

- Shadow-mode scenario discovery and long-tail scenario mining
- Event-driven acquisition, edge quality gating and fleet-to-cloud pipelines
- Data-centric training, end-to-end model evaluation and closed-loop optimization

</td>
</tr>
</table>

*Implementation and validation status varies by component.*

## Open Source

**[UAI Scaling Plugins](https://github.com/tsungseu/uai-scaling-plugins)** — Agent skills and plugins for engineering and data workflows across UAIBot and UAIDriving.

- **[Loop Engineering](https://github.com/tsungseu/uai-scaling-plugins/blob/main/plugins/loop-engineering/README.md)** — Codex plugin for evidence-based planning, implementation, review and handoff.
- **[Scaling Me](https://github.com/tsungseu/uai-scaling-plugins/blob/main/skills/scaling-me/SKILL.md)** — Standalone skill and Python CLI for offline camera and LiDAR pre-annotation, verification and MCAP review.
