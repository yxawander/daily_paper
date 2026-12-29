# Daily Paper

智能体安全方向的每日论文与精读笔记。

- 每天北京时间 00:00 更新，精选近期高质量论文，不重复收录。
- 重点：提示注入、记忆安全、工具与权限、多智能体、隐私、运行时防御和安全评估。
- 每篇论文配有完整的九部分[精读笔记模板](prompt.md)，包括研究动机、关键方法、实验分析、批判性评价与科研启发。

## 目录

| 日期 | 篇数 | 入口 |
|---|---:|---|
| 2026-12-29 | 5 | [首期论文与精读](2026-12-29/INDEX.md) |
| 2026-12-30 | 5 | [当期论文与精读](2026-12-30/INDEX.md) |

## 公式预览与写法

用 Obsidian 的阅读视图或实时预览查看笔记，也可以在 GitHub 上打开对应的 Markdown 文件。若仍看到 `$`、`_` 或 `^` 等源码，请切换到预览视图，并确认阅读器已启用数学公式渲染。

- 行内公式用一对 `$` 包裹，例如 `$R_i^{(k)}$` 显示为 $R_i^{(k)}$。多字符上下标用花括号分组。
- 独立公式的首尾各用一行 `$$`，公式块前后各留一行空白。反引号和代码块只用于展示源码。

以 [INFA-Guard 第 3 节](2026-12-29/notes/04-INFA-Guard.md) 的受影响节点集合为例，下面两处应分别显示源码和排版后的公式。

```markdown
$$
I_k = \left\{ i \in V \setminus V_{\mathrm{atk}}
\;\middle|\; J(R_i^{(0)}) = 1,\; J(R_i^{(k)}) = 0 \right\}
$$
```

$$
I_k = \left\{ i \in V \setminus V_{\mathrm{atk}}
\;\middle|\; J(R_i^{(0)}) = 1,\; J(R_i^{(k)}) = 0 \right\}
$$

## 文件结构

```text
daily_paper/
├── README.md
├── prompt.md
├── manifest.jsonl
├── .gitignore
└── YYYY-MM-DD/
    ├── INDEX.md
    ├── notes/
    └── pdfs/
```

历史论文标识与来源见 [manifest.jsonl](manifest.jsonl)。
