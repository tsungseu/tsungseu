<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tsungseu/tsungseu/main/assets/banner-dark.svg">
  <img alt="UAI" src="https://raw.githubusercontent.com/tsungseu/tsungseu/main/assets/banner-light.svg" width="100%">
</picture>

<h3>From Edge Experience to Continuous Learning</h3>
<p>从端侧经验到持续学习</p>
<p>Physical AI · Embodied Intelligence · Autonomous Driving · AI Infrastructure</p>

</div>

**UAI** is a unified research and engineering initiative for edge-native data and learning infrastructure in Physical AI, with two research directions: **UAIBot** (embodied intelligence) and **UAIDriving** (autonomous driving).<br>
**UAI** 是面向 Physical AI 的统一技术体系，聚焦端侧原生数据与学习基础设施，下设 **UAIBot**（具身智能）与 **UAIDriving**（智能驾驶）两大研究方向。

**Autonomy-First · Human-on-Demand · Edge-Selected Experience**<br>
自主优先 · 按需人工介入 · 端侧经验筛选

## Research Directions · 研究方向

<table>
<tr>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tsungseu/tsungseu/main/assets/uaibot-dark.svg">
  <img alt="UAIBot" src="https://raw.githubusercontent.com/tsungseu/tsungseu/main/assets/uaibot-light.svg" width="164">
</picture>

**Edge-Native Robot Learning**<br>
具身智能端侧原生学习闭环

- Autonomous experience discovery and human-on-demand intervention<br>
  自主经验发现与按需人工介入
- Experience valuation, episode construction and ZeroQC<br>
  经验价值评估、Episode 构建与质量准入
- Imitation learning, real-world RL and continuous policy evolution<br>
  模仿学习、真机强化学习与策略持续迭代

</td>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tsungseu/tsungseu/main/assets/uaidriving-dark.svg">
  <img alt="UAIDriving" src="https://raw.githubusercontent.com/tsungseu/tsungseu/main/assets/uaidriving-light.svg" width="256">
</picture>

**Edge-Native Driving Data Loop**<br>
智能驾驶端侧原生数据闭环

- Shadow-mode scenario discovery and long-tail scenario mining<br>
  影子模式场景发现与长尾场景挖掘
- Event-driven acquisition, edge quality gating and fleet-to-cloud pipelines<br>
  事件驱动采集、端侧质量准入与车云数据管道
- Data-centric training, end-to-end model evaluation and closed-loop optimization<br>
  数据驱动训练、端到端模型评测与闭环优化

</td>
</tr>
</table>

## Learning Loop · 持续学习闭环

One architecture, one learning loop.<br>
统一架构，持续学习闭环。

**E-NRLL** is a core architecture for edge-native data and learning loops within UAI. RoboHub is one of its engineering implementations.<br>
E-NRLL 是 UAI 数据与学习闭环基础设施的核心架构之一，RoboHub 是其已有工程实现载体之一。

**Quality-Gated Data · Evidence-Gated Deployment**<br>
数据质量准入 · 基于证据的模型部署准入

`Discover` → `Capture` → `ZeroQC` → `Dataset` → `Train` → `Benchmark` → `Model Gate` → `Deploy` → `Feedback` ↺

| Stage · 阶段 | Output · 核心产出 |
| --- | --- |
| Discover 经验发现 | High-value experience candidates · 高价值候选经验 |
| Capture 触发式采集 | Raw episodes and sensor streams · 原始片段与传感器数据 |
| ZeroQC 质量准入 | Synchronized, quality-gated episodes and QC reports · 时序同步、质量准入片段与质检报告 |
| Dataset 数据集构建 | Traceable, versioned training datasets · 可追溯的版本化训练数据集 |
| Train 模型训练 | Candidate models and training metrics · 候选模型与训练指标 |
| Benchmark 基准评测 | Performance, robustness and runtime metrics · 性能、鲁棒性与运行指标 |
| Model Gate 模型准入 | Evidence-based release decisions · 基于证据的模型放行决策 |
| Deploy 模型部署 | Versioned deployments and runtime telemetry · 版本化部署与运行遥测 |
| Feedback 经验回流 | Prioritized experience candidates for the next learning cycle · 面向下一轮学习的优先级候选经验 |

The loop describes the research and architecture direction; implementation and validation status vary by component.<br>
以上为研究方向与目标架构，各组件的实现与验证状态以实际工程证据为准。

## Open Source · 开源共建

Building reusable infrastructure for Physical AI, from edge experience acquisition to continuous learning.<br>
构建面向 Physical AI 的可复用基础设施，连接端侧经验获取与持续学习。

Open-source releases are in preparation. Follow for updates and collaboration.<br>
开源项目陆续筹备发布，欢迎关注与交流。

<!-- 上线后补充：官网链接、文档链接、联系邮箱、仓库列表 -->
