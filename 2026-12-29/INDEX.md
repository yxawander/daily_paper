# Daily Paper｜2026-12-29

今天是第一期，重点是「运行时防御、系统边界与持久状态」，覆盖单 Agent 和多 Agent。筛选原则为直接研究 LLM Agent 安全边界、论文方法或论证有可评价的证据、发表状态可核实、研究内容与原始 64 篇论文库不重复。优先最近正式发表佳作；不把较早的 arXiv 日期或预印本等同于今日新发。

| 优先级 | 论文 | 最新已核实状态 | 主要价值 | 精读 |
|---|---|---|---|---|
| 1 | AdapTax | 2026-12-15 v1，作者报告 AAAI-27 接收，正式 proceedings 尚未核实 | 提示防护的离线经验归纳与安全–效用 | [笔记](notes/01-AdapTax.md) · [PDF](pdfs/01-AdapTax.pdf) |
| 2 | Agent Security is a Systems Problem | NeurIPS 2026 Position Paper Track Oral；arXiv v3 2026-11-04 | 可信计算基、完全中介、信息流与三个开放问题 | [笔记](notes/02-Agent-Security-is-a-Systems-Problem.md) · [PDF](pdfs/02-Agent-Security-is-a-Systems-Problem.pdf) |
| 3 | StepGuard | EMNLP 2026 主会，2026-10 | 前缀对照数据集及 Balance-GRPO，行动前守卫 | [笔记](notes/03-StepGuard.md) · [PDF](pdfs/03-StepGuard.pdf) |
| 4 | INFA-Guard | EMNLP 2026 主会，2026-10 | 多 Agent 的风险传播、受影响节点恢复及拓扑约束 | [笔记](notes/04-INFA-Guard.md) · [PDF](pdfs/04-INFA-Guard.pdf) |
| 5 | Your Agent, Their Asset | EMNLP 2026 主会，2026-10 | OpenClaw 持久状态的现实安全测量及成长–安全权衡 | [笔记](notes/05-Your-Agent-Their-Asset.md) · [PDF](pdfs/05-Your-Agent-Their-Asset.pdf) |

## 怎么读

1. 先读 #2，掌握“模型可错，系统必须保护”的问题视角。它是立场论文，案例为定性证据，不冒充算法实验。
2. 对照 #3 与 #1：一个学习预执行守卫，一个试图将离线经验变成固定提示。两者都强调 ASR 之外的正常任务效用；两者都不等价于确定性的执行权限。
3. 读 #5 的 Table 4/5，理解持久状态保护中的误拒和正常更新冲突。再读 #4，学习将单 Agent 安全问题扩展到跨代理协作的基本困难。
4. 想尝试科研 Idea：先做可审计的授权判据与正常任务/风险任务的成对测试，验证真正的边界和效用，再看是否值得发展模型型守卫。每篇笔记第 8 节的想法为待验证草案，不宣称有论文级创新。

## 关键对比

- AdapTax（表1）：在作者构造/验证划分下自适应测试 ASR 6.2%、UA75.9%，平均 NRP71.3%，相对无防御24.4%、73.5%、55.6%。没有覆盖任意强度的对抗测试。
- Systems Problem（表1）：11个真实事故的机制归类，提出三个开放问题，无模型实验 ASR。
- StepGuard（表6）：AgentDojo ASR25.1%→1.2%、Utility89.7%→90.7%；AgentDyn ASR21.2%→9.3%、Utility73.3%→66.7%，其优势是权衡而非所有指标均胜。
- INFA（表1）：GPT-4o-mini 随机拓扑工具风险场景，第三轮节点 ASR67.5%→2.1%、任务 MDSR98.3%；不能等价为真实环境端到端工具安全保证。
- OpenClaw（表5）：状态写入保护对异常修改有效（87%→5%），但正常更新被同样阻断约93%，提出治理难题。

这些指标均来自各自论文的定义与版本，基准、任务、分母不齐，不要跨论文直接排名。

## 证据与去重

本期已与 yxawander/Paper 的 README 和文献总表.csv 进行标题及 canonical arXiv ID/Anthology DOI 匹配核查，未发现重复；此前 daily_paper 不存在。论文均由 arXiv 原始 PDF 下载，三个正式 ACL 论文的出版 PDF 端点当时返回503，故收录对应 arXiv 作者版且明确记录版本和正式出版 DOI。每个 PDF 均保留原样；[manifest.csv](manifest.csv) 含来源、校验和、日期、作者、许可信息及笔记路径，后续以 canonical_key 及 aliases 去重（arXiv 不含版本号的 ID 和正式 DOI 指向同一论文）。
