# research-visual-analytics

<!-- techdou-show:begin -->

[简体中文](README.md)

![Research Visual Analytics project illustration](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

Design and audit visual analysis workspaces around a research question. Map analysis tasks to data, encodings, views, and interactions, then check whether linked views, model diagnostics, and human interventions lead to traceable evidence.

Start from the research question and review the task, data abstraction, encoding, view, interaction, evidence, and evaluation in order. Check identity across views, denominators and missing data, stale computation, and the evidence behind causal claims. A conventional view can pass when it serves the research question.

## When it triggers

- Design / audit a research visual-analysis workspace (panels, coordinated views, model diagnostics)
- Audit custom visual encodings (expressiveness, decoding, valid comparisons)
- Design or debug linked views (explicit mappings, operators, invariants, state tests)
- Review statistics / uncertainty (population, denominator, missingness exposure)
- Human-in-the-loop / model steering (action authority, real computation, provenance)
- Implement / refactor (shared state, derived views, testable code)

Load [SKILL.md](SKILL.md) and give the agent a concrete research visualization task.

## Layout

```
SKILL.md                  # Entry: task routing table + workflow + integrity gates
references/               # Task-scoped docs (incl. 12 classic-paper mapping in academic-foundations)
assets/                   # Project brief / review checklist / coordination-contract templates
scripts/                  # See below
agents/openai.yaml        # Agent-platform metadata
```

## Scripts

The scripts use Python 3. The structural validator, `validate_skill.py`, also requires PyYAML.

```bash
python scripts/scaffold_brief.py --help            # Copy the project-brief template
python scripts/audit_design_brief.py --help        # Keyword-coverage hints (not a quality score)
python scripts/check_coordination.py <contract>    # Coordination-contract structural lint
python scripts/validate_skill.py <skill_dir>       # Structural skill validation
python scripts/package_skill.py --help             # Export packaging
```

## Install

```bash
git clone https://github.com/techdou-cli/research-visual-analytics.git ~/.agents/skills/research-visual-analytics
```

Or unzip a release into `~/.agents/skills/`. Restart your agent session to activate.

## Companion skill

Pairs with [visualization-innovation](https://github.com/techdou-cli/visualization-innovation): this skill owns correctness and evidence review, the companion owns innovative mechanism design. Both share the coordination-contract template and also work standalone.

## Documentation and templates

- [Workflow and integrity checks](SKILL.md)
- [Research foundations and source papers](references/academic-foundations.md)
- [Task-to-view matrix](references/task-to-view-matrix.md)
- [Project brief template](assets/project-brief-template.md)
- [Review checklist](assets/review-checklist.md)
- [Coordination contract template](assets/coordination-contract-template.json)

## License

[MIT](LICENSE.txt).
