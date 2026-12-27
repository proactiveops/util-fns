# AGENTS.md

## Lint Suppressions

- Suppress a finding with `# noqa: CODE` and a reason. Do not use `# ruff: ignore[...]`: `# noqa` is vendor agnostic.
- Refer to rules by code (`E501`, not `line-too-long`), both in comments and in `pyproject.toml`.
- `RUF105` and `RUF201` are ignored in `pyproject.toml` to allow this. Leave them ignored.
