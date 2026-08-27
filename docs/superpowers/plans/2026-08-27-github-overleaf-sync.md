# CV GitHub–Overleaf Sync Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Publish the existing local CV source to a private GitHub repository ready for import into Overleaf.

**Architecture:** The `cv` directory is an independent Git repository. GitHub stores source history; local LaTeX and a newly imported Overleaf project build from the same `main.tex` and synchronize through explicit pulls and pushes.

**Tech Stack:** Git, GitHub CLI, LaTeX, latexmk, Overleaf GitHub synchronization

**Spec:** `docs/superpowers/specs/2026-08-27-github-overleaf-sync-design.md`

## Global Constraints

- Keep the Git repository boundary at `/Users/vassig/research/papers/cv`.
- Create `GeorgeVassilakis/cv` as a private GitHub repository.
- Keep generated LaTeX files, including `main.pdf`, untracked.
- Preserve the existing `main.tex` as the initial CV source.

---

### Task 1: Publish the CV source

**Files:**
- Create: `.gitignore`
- Create: `README.md`
- Track: `main.tex`
- Verify: `main.pdf`

**Interfaces:**
- Consumes: the existing local `main.tex` and authenticated GitHub CLI account
- Produces: private GitHub repository `GeorgeVassilakis/cv` on branch `main`

- [ ] **Step 1: Add ignore rules and operating instructions**

Create `.gitignore` with standard LaTeX build artifacts, including `main.pdf`, and create `README.md` with the exact local build and two-way synchronization routine.

- [ ] **Step 2: Validate the source**

Run:

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

Expected: exit status 0 and a readable two-page `main.pdf`.

- [ ] **Step 3: Commit the source**

Run:

```sh
git add .gitignore README.md main.tex docs/superpowers/plans/2026-08-27-github-overleaf-sync.md
git commit -m "Add CV source and sync workflow"
```

Expected: tracked source and documentation with generated files ignored.

- [ ] **Step 4: Create and push the private repository**

Run:

```sh
gh repo create cv --private --source=. --remote=origin --push
```

Expected: `https://github.com/GeorgeVassilakis/cv`, with local `main` tracking `origin/main`.

- [ ] **Step 5: Verify local and remote state**

Run:

```sh
git status --short --branch
git ls-remote --heads origin main
gh repo view GeorgeVassilakis/cv --json nameWithOwner,isPrivate,url,defaultBranchRef
```

Expected: clean local branch, matching local and remote commit hashes, and `isPrivate: true`.
