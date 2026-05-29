# Copilot instructions for 2T2P

## Build, test, lint
- No build/test/lint commands are defined in this repo.

## High-level architecture
- `_bmad/` houses BMAD modules (bmm, bmb, cis, tea) plus installer-managed config (`config.toml`, `config.user.toml`) that define output folders and module settings.
- `_bmad-output/` is the generated artifact root (planning, implementation, test outputs as configured).
- `.claude/skills/` contains installed skill definitions (SKILL.md, workflow.md, templates). BMad Builder outputs new skills to `skills/` and reports to `skills/reports` (from `_bmad/bmb/config.yaml`).
- `_bmad/tea/workflows/testarch/` uses a step-file workflow architecture with per-workflow SKILL.md entrypoints and mode-specific steps (`steps-c/`, `steps-e/`, `steps-v/`).

## Key conventions
- Treat `_bmad/config.toml` and `_bmad/config.user.toml` as installer-managed read-only. Put team overrides in `_bmad/custom/config.toml` and personal overrides in `_bmad/custom/config.user.toml`. Resolve merged config via `_bmad/scripts/resolve_config.py` (Python 3.11+).
- Skill customization follows `{skill-root}/customize.toml` defaults with overrides in `_bmad/custom/{skill}.toml` and `{skill}.user.toml`; merges are deep and arrays with shared `code` or `id` keys merge by key (see `_bmad/scripts/resolve_customization.py`).
- TEA workflow edits must preserve the step-file layout and mode separation; `SKILL.md` remains the canonical entrypoint for each workflow.
- Documentation/knowledge artifacts are expected under `docs/` (configured as `project_knowledge`).
