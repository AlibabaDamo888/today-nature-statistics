---
name: nature-statistics
description: "审稿级统计审查：实验单元、重复、不确定度、检验选择、图注里的统计写法，逐条挑错并给改法。用户说「统计审查」时用。"
metadata:
  version: "today.1"
  today:
    category: academic
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# nature-statistics（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：稿件统计部分自查
- **用**：审稿人质疑统计时准备答复
- **用**：检查图注的 n、误差线含义
- **不用**：需要真正计算新分析（找统计工具）
- **不用**：算样本量（用统计功效工具）

## 怎么做

1. 逐条看：实验单元=重复吗？n 是多少？
2. 检验与设计配不配；多重比较有没有校正。
3. 给改写后的统计写法与图注（含误差线含义、检验名、p 值格式）。

## 规则

- 未看到原始数据时，只评写法不当，不评结论对错。
