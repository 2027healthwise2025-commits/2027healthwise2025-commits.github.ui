Purpose
=======
This file gives short, actionable guidance to AI coding agents working in this repository. It focuses on what is immediately discoverable and what to do next — not on aspirational practices.

Repository snapshot (discovered)
--------------------------------
- Only `.git/` and `.gitattributes` were found at the workspace root when these instructions were generated.
- No `README.md`, `package.json`, `pyproject.toml`, `src/` or CI configs were present in the working tree.

First actions (discover what's missing)
--------------------------------------
- Confirm repository contents and recent history:
  - Run `git status --porcelain` to see untracked/modified files.
  - Run `git ls-files` to list tracked files.
  - Inspect the latest commit for deleted files: `git show --name-only HEAD`.
  - If a `README.md` or other top-level docs were removed, try `git show HEAD:README.md` to view the last committed copy.
- Search for common project files (stop when you find matches):
  - `package.json`, `package-lock.json`, `yarn.lock`
  - `pyproject.toml`, `requirements.txt`
  - `src/`, `app/`, `public/`, `www/`
  - `.github/workflows/`, `azure-pipelines.yml`, `netlify.toml`
  - `.env`, `.env.production`, `secrets/`

How to proceed when files are missing
------------------------------------
- If no language manifest is present, ask the repository owner where the source lives or whether this is an empty placeholder repo.
- If you have access to the git history, explore older commits for the app code (`git log --stat --full-history -- README.md` or `git log --name-only`).

What to collect and report back (minimal reproducible checklist)
--------------------------------------------------------------
- Which language / framework is used? (e.g., Node, Python, static site)
- Where are build & test commands? (example: `scripts` in `package.json`)
- Where are deployment/CI configs? (`.github/workflows/*` or `netlify.toml`)
- Any environment variables or external services required? (`.env*`, docs, or CI secrets)

Agent behavior notes (do these exactly)
-------------------------------------
- Do not assume build/test commands exist. Detect `package.json` or `pyproject.toml` first, then run the corresponding commands.
- When modifying or adding files, prefer small, focused changes and include a brief rationale in the commit message.
- If you cannot find source files, stop making code changes and ask the human owner for the repository layout or missing artifact locations.

Repository-specific hints discovered
----------------------------------
- The only confirmed items in the repository root are `\.git/` and `\.gitattributes`. Use git-history inspection commands before creating or guessing files.

Examples (commands to run from repo root, PowerShell syntax)
----------------------------------------------------------
```powershell
git status --porcelain
git ls-files | Select-String -Pattern "README.md|package.json|pyproject.toml|src/"
git show --name-only HEAD
``` 

If you want me to proceed
-------------------------
- Tell me whether the source is in a different branch, submodule, or another folder, or provide a pointer to the repo that contains the application files.
- I can also enumerate the entire history for you and attempt to find removed files (slow on very large repos).

Feedback
--------
If any of the sections above are unclear or you have additional files I should consider, tell me and I will update these instructions and merge them into the repository.
