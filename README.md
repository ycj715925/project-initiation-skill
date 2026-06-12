# Project Initiation Skill

A Codex skill for starting new software projects with a lightweight,
Spec-driven, Git-ready workflow before writing application code.

It helps turn a raw idea into a project operating system:

```text
Goal -> Product brief -> MVP -> Spec -> Tasks -> Implementation -> Checks -> Git commit -> Acceptance review
```

## What It Creates

The skill guides Codex to prepare the minimum useful project structure:

```text
AGENTS.md
README.md
.gitignore
.env.example
docs/00-principles/CONSTITUTION.md
docs/01-product/PRODUCT_BRIEF.md
docs/01-product/MVP.md
docs/01-product/MILESTONES.md
docs/02-specs/001-mvp/spec.md
docs/02-specs/001-mvp/tasks.md
docs/02-specs/001-mvp/acceptance.md
app/
scripts/check.sh
```

It can grow the project into heavier docs only when needed, such as
architecture, data model, API, security, deployment, design, or ADR files.

## Install With Codex

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo ycj715925/project-initiation-skill \
  --path skills/project-initiation
```

Restart Codex Desktop after installation.

## Use

In Codex, call:

```text
$project-initiation 帮我初始化一个新项目
```

Or ask naturally:

```text
帮我为一个 AI 知识库 app 初始化适合 Codex 开发的项目文件
```

## Repository Structure

```text
skills/project-initiation/
  SKILL.md
  agents/openai.yaml
  evals/evals.json
```

## License

MIT

