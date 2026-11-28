# principles-of-expression

`principles-of-expression` 是一个面向 AI Agent 的表达原则 Skill，用于改进人机语言交流、协作分析、图示表达和技术文档写作。

它的目标不是让 AI “说得更多”，而是让 AI **说得更可靠、更容易理解、更方便纠偏，并能沉淀为完整文档**。

## 核心原则

1. **推理可靠性**：事实不捏造，假设有来源，结论有证据，修正要公开。
2. **媒介适配**：对话是控制面，重简洁、分层和快速纠偏；文档是记录面，重完整和可追溯。
3. **图形表达**：对话中用 Mermaid 快速对齐逻辑；正式文档中用 SVG/PNG/GIF 保证一致性，并保留图源。
4. **文档结构**：采用总分总结构，避免流水账；附件承接长表格、日志和引用，正文保持独立可读。

## 适用场景

- 复杂问题解释、协作分析、方案比较和决策讨论。
- 技术文档、报告、经验总结、README 的写作或评审。
- 使用 Mermaid、SVG、PNG、GIF 改善结构和流程表达。
- 需要防止事实、推断、假设和建议混淆的长对话。

不适合一句话问答、简单状态汇报，或不需要表达组织的直接执行任务。

## 仓库结构

```text
principles-of-expression/
├── SKILL.md                         # Skill 入口与核心行为规则
├── references/
│   ├── document-structure.md        # 总分总文档结构与类型适配
│   └── visual-expression.md         # Mermaid/SVG/PNG/GIF 视觉表达规范
└── evals/
    └── evals.json                   # 代表性行为评估用例
```

## 安装或使用

本仓库是单技能仓库，仓库根目录就是一个 Skill 目录。使用时建议将目录名保持为 `principles-of-expression`，因为目录名通常需要与 `SKILL.md` 中的 `name` 一致。

在目标 Agent 的技能目录中克隆：

```bash
cd <your-agent-skills-dir>
git clone https://github.com/Auyv/ai.skill.principles-of-expression.git principles-of-expression
```

如果你的 Agent 平台不是自动扫描该目录，请按平台文档将 `principles-of-expression` 注册或复制到对应技能加载位置。

## 使用方式

安装后，可以通过类似表达触发：

```text
请按 principles-of-expression 的原则整理这段分析。
```

```text
帮我把这次排查过程写成完整技术报告，注意总分总结构。
```

```text
先用对话简洁讨论，不要急着写文档；复杂分支可以用 Mermaid 表示。
```

## 内容说明

- `SKILL.md`：每次触发时应加载的核心原则、工作方式、质量检查和边界。
- `references/document-structure.md`：编写或评审完整文档时读取。
- `references/visual-expression.md`：使用或评审 Mermaid、SVG、PNG、GIF 时读取。
- `evals/evals.json`：用于评估技能是否能正确处理不确定性、对话密度、图示和文档结构。

## 总结

这个 Skill 适合希望 AI 在协作中做到以下目标的团队或个人：

- 不把猜测包装成事实；
- 不用长篇输出淹没对话；
- 能用图示表达复杂关系；
- 能把讨论结果沉淀为结构完整、可追溯的文档。

## License

本项目基于 [MIT License](LICENSE) 开源。
