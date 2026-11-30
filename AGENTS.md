- Read spec.md before making any change.
- After each request, add an entry to prompts.md: who entered the prompt (use the name from `git config user.name`), what they asked, what you changed, and whether it worked.
- Pull before starting work, and push after every change that passes validation.
- Units are US customary; label every number shown to the user.
- Rerun the validation cases in spec.md after every change.

## Project layout

This is a single-file web app for GitHub Pages. Keep `index.html`, `AGENTS.md`,
`spec.md`, and `prompts.md` at the repository root. Store all other project
files in the appropriate numbered folder:

- `00_planning/` — notes and sketches.
- `01_data/` — data files.
- `02_validation/` — hand calculations and test cases.
- `03_output/` — screenshots and exported results.

Save every new file in the folder that matches its purpose. Add new root-level
files only when they are required for GitHub Pages or project-level
documentation/configuration.