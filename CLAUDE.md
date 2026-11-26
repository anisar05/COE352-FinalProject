# CLAUDE.md

@AGENTS.md

`AGENTS.md` is the single source of project rules. Then read `PROJECT_PROGRESS.md`.

Claude-specific notes:
- Do not use subagents or multi-model workflows unless Arav asks.
- Do not add the default `Co-Authored-By` or "Generated with" lines to commits or PRs in this project.
- Git auth uses repo-local config and `gh` (account `aravp4`). Do not change global Git config or the other account's setup.
- `pdftoppm` is not installed. Extract PDF text with macOS PDFKit (`osascript -l JavaScript`) and read only the needed pages.
