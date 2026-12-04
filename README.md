<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tsungseu/tsungseu/main/assets/banner-dark.svg">
  <img alt="UAI" src="https://raw.githubusercontent.com/tsungseu/tsungseu/main/assets/banner-light.svg" width="100%">
</picture>

<h3>Data infrastructure for physical AI</h3>
<p>物理 AI 的数据基础设施，让每一次失败都进入下一轮训练</p>

</div>

<br>

<table>
<tr>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tsungseu/tsungseu/main/assets/uaibot-dark.svg">
  <img alt="UAIBot" src="https://raw.githubusercontent.com/tsungseu/tsungseu/main/assets/uaibot-light.svg" width="164">
</picture>

**Data loop for robots**<br>
机器人数据闭环

- Teleoperation, robot logs and simulation<br>遥操作、真机日志与仿真数据
- Time-aligned camera, joint and force signals<br>相机、关节与力信号时间对齐
- Failure clips flow back into training<br>失败片段回流训练

</td>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tsungseu/tsungseu/main/assets/uaidriving-dark.svg">
  <img alt="UAIDriving" src="https://raw.githubusercontent.com/tsungseu/tsungseu/main/assets/uaidriving-light.svg" width="256">
</picture>

**Data loop for autonomous driving**<br>
智能驾驶数据闭环

- Fleet logs and simulation<br>车队日志与仿真数据
- Time-aligned camera, LiDAR, radar and vehicle signals<br>相机、激光雷达、毫米波雷达与车辆信号时间对齐
- Takeover events flow back into training<br>接管场景回流训练

</td>
</tr>
</table>

## One loop · 一条闭环

`Capture` → `Align` → `Label` → `Dataset` → `Train` → `Evaluate` → `Deploy` → `Feedback` ↺

| Stage · 阶段 | Output · 交出什么 |
| --- | --- |
| Capture 采集 | Raw episodes · 原始片段 |
| Align 对齐 | Synchronized clips and gap report · 同步片段与缺失清单 |
| Label 标注 | Reviewed labels · 复核后的标注 |
| Dataset 建数据集 | Traceable dataset versions · 可追溯的数据集版本 |
| Train 训练 | Candidate models · 候选模型 |
| Evaluate 评测 | Evaluation report and release decision · 评测报告与放行结论 |
| Deploy 部署 | Runtime logs · 线上运行日志 |
| Feedback 回流 | Failures queued for review · 待复核的失败片段 |

## Get involved · 参与

Public repositories are on the way. Follow for updates.<br>
公开仓库准备中，欢迎关注获取更新。

<!-- 上线后补充：官网链接、文档链接、联系邮箱、仓库列表 -->
