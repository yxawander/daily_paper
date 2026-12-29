# Daily Paper | 2026-12-30

本期主题：授权与行为约束、评估覆盖及上下文隐私。5 篇新收录，其中 EMNLP 2026 主会 2 篇、Findings 1 篇、12月前沿预印本 2 篇。阅读版本以对应 arXiv PDF 为准，正式发表记录单独核验。

优先阅读：**AgentGuard**（从工具凭据到任务级授权），随后读 **SafeAudit**（如何验证基准代表性），与前期 StepGuard 形成模型、系统、评估三层比较。

| 论文 | 方向 | 发表状态 / 阅读版本日期 | 精读笔记 | PDF | 来源 |
|---|---|---|---|---|---|
| AgentGuard | 任务级授权与运行时控制 | arXiv preprint / 2026-12-22 | [笔记](notes/01-AgentGuard.md) | [PDF](pdfs/01-AgentGuard.pdf) | [来源](https://arxiv.org/abs/2612.36688v1) |
| A2X-Semantic-Guard | 多智能体消息安全 | arXiv preprint / 2026-12-14 | [笔记](notes/02-A2X-Semantic-Guard.md) | [PDF](pdfs/02-A2X-Semantic-Guard.pdf) | [来源](https://arxiv.org/abs/2612.23324v1) |
| SafeAudit | 基准覆盖审计 | EMNLP 2026 main / 2026-08-15 | [笔记](notes/03-SafeAudit.md) | [PDF](pdfs/03-SafeAudit.pdf) | [来源](https://aclanthology.org/2026.emnlp-main.73/) |
| AgenTRIM | 工具权限与最小授权 | Findings of EMNLP 2026 / 2026-08-30 | [笔记](notes/04-AgenTRIM.md) | [PDF](pdfs/04-AgenTRIM.pdf) | [来源](https://aclanthology.org/2026.findings-emnlp.1102/) |
| AgentCIBench | 跨应用上下文隐私 | EMNLP 2026 main / 2026-09-10 | [笔记](notes/05-AgentCIBench.md) | [PDF](pdfs/05-AgentCIBench.pdf) | [来源](https://aclanthology.org/2026.emnlp-main.55/) |

## 选录理由与作者

### AgentGuard
- **标题：** AGENTGUARD: Authenticated Delegation and Just-in-Time Policy Synthesis for Securing LLM Agents
- **作者：** Radouane Bouchekir; Damir Safin; Dian Balta
- **选录理由：** 与传统委托逻辑相结合；六模型评估及明确的安全边界
- **原始版本：** [arXiv:2612.36688v1](https://arxiv.org/abs/2612.36688v1)；[原始下载](https://arxiv.org/pdf/2612.36688v1)。

### A2X-Semantic-Guard
- **标题：** Guarding Agentic Conversations: Safety based Guard Models and Multi-Label Benchmark for Realtime Agent-to-Agent Traffic
- **作者：** Ray Joseph; Pranav Narayanan Venkit; Vaibhav Vats; Onkar Thorat; Yixin Mao; Silvio Savarese; Shafiq Joty; Chien-Sheng Wu
- **选录理由：** 逐跳多标签评估与独立策略分支；明确报告误报及标注局限
- **原始版本：** [arXiv:2612.23324v1](https://arxiv.org/abs/2612.23324v1)；[原始下载](https://arxiv.org/pdf/2612.23324v1)。

### SafeAudit
- **标题：** Who Tests the Testers? Systematic Enumeration and Coverage Audit of LLM Agent Tool Call Safety
- **作者：** Xuan Chen; Lu Yan; Ruqi Zhang; Xiangyu Zhang
- **选录理由：** 三套基准与12环境；从工作流和安全约束评估覆盖缺口
- **原始版本：** [arXiv:2603.18245v2](https://arxiv.org/abs/2603.18245v2)；[原始下载](https://arxiv.org/pdf/2603.18245v2)。

### AgenTRIM
- **标题：** AgenTRIM: Tool Risk Mitigation for Agentic AI
- **作者：** Roy Betser; Amit Giloni; Shamik Bose; Sindhu Padakandla; Chiara Picardi; Lidor Erez; Roman Vainshtein
- **选录理由：** 实际工具验证与在线分步过滤；完整效用与消融评估
- **原始版本：** [arXiv:2601.12449v2](https://arxiv.org/abs/2601.12449v2)；[原始下载](https://arxiv.org/pdf/2601.12449v2)。

### AgentCIBench
- **标题：** Capable but Careless: Do Computer-Use Agents Follow Contextual Integrity?
- **作者：** Anmol Goel; Iryna Gurevych
- **选录理由：** 15模型、117场景及UI端到端验证；分离拒绝与披露
- **原始版本：** [arXiv:2606.23189v2](https://arxiv.org/abs/2606.23189v2)；[原始下载](https://arxiv.org/pdf/2606.23189v2)。

## 使用说明

笔记依据附带 PDF 版本，实验数字和图表号可对照原文；正式出版版本如有差别，以对应版本为准。公式采用标准 Markdown 数学语法。
