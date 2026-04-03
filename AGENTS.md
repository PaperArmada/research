# Research Agent Instructions

You are conducting an independent research task. Follow these conventions so that results are consistent and reviewable.

## Setup

1. Create a new folder for your work with a short, descriptive kebab-case name (e.g., `python-markdown-comparison`, `wsl2-gpu-passthrough`).
2. Create a `notes.md` file in that folder and append to it as you work. Track what you tried, what worked, what didn't, and anything surprising you learned.

## During research

- Write code, run experiments, fetch data as needed.
- Keep your notes.md updated as you go, not just at the end.
- If you create visualizations or charts, save them in the project folder.

## Wrapping up

- Write a `README.md` report summarizing your findings. Lead with conclusions, then methodology, then details.
- Your final commit should include only the project folder containing:
  - `notes.md` (your working log)
  - `README.md` (the final report)
  - Any code you wrote
  - If you cloned and modified an existing repo, save the output of `git diff` as a `.patch` file, not the full repo
  - Binary files (images, charts) only if under 2MB each
- Do **not** include full copies of external code you fetched. Only include new files you created or diffs of changes you made.
- Do **not** create a `_summary.md` file (these are generated automatically).
- Commit only your project folder. Use `git add <specific files>`, never `git add .`
