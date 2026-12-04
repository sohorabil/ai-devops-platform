# SOP: CI Pipeline Failure — Code Format Check

---

## Summary

The CI pipeline for the `main` branch failed at the **Quality Gate** stage during the **Format Check** step on commit `182face9bf1d59ca90526a3e863825570e6f2752` authored by Tukrim Sohorabil. This indicates that one or more files pushed to `main` do not conform to the project's enforced code formatting standards. The pipeline was halted to prevent non-compliant code from progressing further through the delivery process.

---

## Root Cause

The format check step runs an automated linter or formatter (e.g., `black`, `prettier`, `gofmt`, `eslint --fix`, or equivalent) in **check/validate mode**, comparing the committed code against the project's formatting ruleset. The failure occurs when the diff between the submitted code and the formatter's expected output is non-empty — meaning the code was not formatted before being committed and pushed.

Likely causes include:

- Developer did not run the formatter locally before committing
- Pre-commit hooks are not installed or were bypassed (e.g., `git commit --no-verify`)
- Editor auto-formatting was disabled or misconfigured
- A formatting configuration file (e.g., `.prettierrc`, `pyproject.toml`, `.eslintrc`) was recently updated, invalidating previously compliant code

> **Note:** The exact error output was unavailable at the time of writing. Confirm the specific formatter and affected files by reviewing the GitHub Actions logs directly at:
> `https://github.com/sohorabil/ai-devops-platform/actions`

---

## Impact

If this failure is not resolved:

- **The `main` branch is blocked** — subsequent CI jobs (tests, security scans, build, deploy) will not execute
- **Code cannot be promoted** to staging or production environments
- **Team velocity is degraded** as other developers may be blocked from merging dependent pull requests
- **Code quality standards erode** if the check is bypassed without a proper fix, setting a negative precedent

---

## Step-by-Step Fix

### 1. Identify the Failing Formatter and Affected Files

Navigate to the GitHub Actions logs to retrieve the exact error:

```
https://github.com/sohorabil/ai-devops-platform/actions
```

Look for the **Quality Gate → Format Check** step and note:
- The formatter being used (e.g., `black`, `prettier`, `gofmt`)
- The list of files that failed the check

---

### 2. Pull the Latest State of `main` Locally

```bash
git checkout main
git pull origin main
```

---

### 3. Run the Formatter Locally

Run the appropriate formatter based on what is configured in the project. Common examples:

**Python (Black):**
```bash
pip install black
black .
```

**JavaScript/TypeScript (Prettier):**
```bash
npx prettier --write .
```

**Go (gofmt):**
```bash
gofmt -w ./...
```

**Multiple languages (pre-commit):**
```bash
pip install pre-commit
pre-commit run --all-files
```

> Check `.github/workflows/ci.yml` or the project's `Makefile` / `package.json` scripts to confirm the exact command used in the pipeline.

---

### 4. Verify the Fix Locally

Re-run the formatter in **check mode** to confirm zero diff before pushing:

**Black:**
```bash
black --check .
```

**Prettier:**
```bash
npx prettier --check .
```

**pre-commit:**
```bash
pre-commit run --all-files
```

Expected output should indicate **no files would be changed**.

---

### 5. Stage, Commit, and Push the Formatting Fix

```bash
git add .
git commit -m "fix: apply code formatting to pass CI quality gate [commit 182face]"
git push origin main
```

---

### 6. Confirm the Pipeline Passes

```
https://github.com/sohorabil/ai-devops-platform/actions
```

Verify that the **Quality Gate → Format Check** step shows a green pass status.

---

## Prevention

| Action | Detail |
|---|---|
| **Install pre-commit hooks** | Enforce formatting automatically before every commit. Run `pre-commit install` once per developer machine after cloning the repo. |
| **Document setup in README** | Ensure the `README.md` or `CONTRIBUTING.md` includes mandatory local setup steps, including formatter installation and pre-commit hook activation. |
| **Add editor configuration** | Commit a `.editorconfig` and/or IDE-specific settings (e.g., `.vscode/settings.json`) to enable format-on-save across the team. |
| **Enforce branch protection** | Require CI checks to pass before any push or merge to `main` is accepted — this prevents bypassing via direct push. |
| **Prohibit `--no-verify`** | Add a team agreement (and document in `CONTRIBUTING.md`) that `git commit --no-verify` must never be used without an approved exception. |
| **Periodically audit formatter config** | When updating formatter configuration files, run `pre-commit run --all-files` across the entire codebase and commit the resulting changes in a dedicated PR. |

---

## Related SOPs

| Document | Path |
|---|---|
| CI/CD Pipeline Overview | `docs/sops/cicd-pipeline-overview.md` |
| Pre-Commit Hook Setup Guide | `docs/sops/pre-commit-setup.md` |
| Branch Protection Configuration | `docs/sops/branch-protection-rules.md` |
| Linter and Formatter Standards | `docs/sops/code-quality-standards.md` |
| Hotfix Procedure for `main` Branch | `docs/sops/hotfix-main-branch.md` |

---

**Document Owner:** DevOps Engineering
**Last Updated:** 2025-07-14
**Triggered By:** Commit `182face9bf1d59ca90526a3e863825570e6f2752` — Tukrim Sohorabil — `main`
**Repository:** https://github.com/sohorabil/ai-devops-platform