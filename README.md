# today-nature-statistics

```yaml
skill: nature-statistics
repo: https://github.com/AlibabaDamo888/today-nature-statistics
for: Today (todayai.cn) local skill
category: academic
what: "审稿级统计审查：实验单元、重复、不确定度、检验选择、图注里的统计写法，逐条挑错并给改法。"
use_when:
  - "稿件统计部分自查"
  - "审稿人质疑统计时准备答复"
  - "检查图注的 n、误差线含义"
not_for:
  - "需要真正计算新分析（找统计工具）"
  - "算样本量（用统计功效工具）"
triggers:
  - "统计审查"
  - "这个检验对不对"
  - "图注里统计怎么写"
skill_path: ~/.today/skills/user/nature-statistics/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-nature-statistics.git ~/.today/skills/user/nature-statistics
commands:
  - "读 references/upstream-skill.md 的完整流程（Yuan1z0825/nature-skills）"
input: "统计方法段 + 图注 + 实验设计说明"
output: "问题清单 + 改写文本"
runtime: "纯提示词（写作/审稿类）；含脚本的子技能只带文档，见 README 实测"
upstream: https://github.com/Yuan1z0825/nature-skills
upstream_stars: "58,491"
upstream_license: Apache-2.0
license: Apache-2.0
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills)（2026-12-28：58,491 ★ · Apache-2.0）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-nature-statistics.git ~/.today/skills/user/nature-statistics
```

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词为主；上游包内 scripts/tests 未搬（只在 references 留原文），本版不运行脚本。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills)

## 许可证

Apache-2.0，见 `LICENSE`。
