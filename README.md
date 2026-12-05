# research-visual-analytics

<!-- techdou-show:begin -->

[English](README.en.md)

![Research Visual Analytics 项目配图](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

按研究问题设计和审查科研可视分析工作区，把分析任务落到数据、编码、视图和交互上。用它检查多视图联动、模型诊断和人工干预的结果能否追溯到证据。

从研究问题出发，依次核对任务、数据抽象、编码、视图、交互、证据与评估。重点检查跨视图是否对应同一样本、分母和缺失数据是否交代清楚、计算结果是否过期，以及因果表述是否有依据。常规视图只要支持研究问题，就可以通过审查。

## 触发场景

- 设计或审查多面板、联动视图和模型诊断工作区。
- 检查自定义编码能表达什么、怎么读、哪些对比成立。
- 设计或调试联动，明确样本映射、操作、不变量和状态测试。
- 核对统计总体、分母、缺失项及不确定性的呈现。
- 检查人员干预或模型调整的权限、计算过程和结果来源。
- 审查共享状态、派生视图和代码可测试性。

加载 [SKILL.md](SKILL.md) 后，可直接交给 Agent 一项具体任务。

## 目录结构

```
SKILL.md                  # 入口：任务路由表 + 工作流 + integrity gates
references/               # 按任务加载的方法论文档（含 12 篇经典文献映射 academic-foundations）
assets/                   # 项目简报 / 审查清单 / 联动契约模板
scripts/                  # 见下
agents/openai.yaml        # agent 平台元信息
```

## 脚本

脚本使用 Python 3。运行结构校验脚本 `validate_skill.py` 时还需要 PyYAML。

```bash
python scripts/scaffold_brief.py --help            # 拷贝项目简报模板
python scripts/audit_design_brief.py --help        # 简报关键词覆盖度提示（非质量评分）
python scripts/check_coordination.py <contract>    # 联动契约结构 lint（不做语义验证）
python scripts/validate_skill.py <skill_dir>       # skill 结构校验
python scripts/package_skill.py --help             # 打包导出
```

## 安装

```bash
git clone https://github.com/techdou-cli/research-visual-analytics.git ~/.agents/skills/research-visual-analytics
```

也可将发布的 ZIP 解压到 `~/.agents/skills/`。安装后重启 Agent 会话。

## 配套技能

与 [visualization-innovation](https://github.com/techdou-cli/visualization-innovation) 配合时，本技能负责分析正确性与证据审查，对方负责提出新机制。两者可独立使用，也可用同一套联动契约交接。

## 文档与模板

- [工作流与审查要求](SKILL.md)
- [研究文献与设计依据](references/academic-foundations.md)
- [分析任务与视图映射](references/task-to-view-matrix.md)
- [项目简报模板](assets/project-brief-template.md)
- [审查清单](assets/review-checklist.md)
- [联动契约模板](assets/coordination-contract-template.json)

## 许可证

[MIT](LICENSE.txt)。
