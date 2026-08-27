# CV GitHub–Overleaf Synchronization Design

## Goal

Publish the existing local CV source to a private GitHub repository and use that repository to create a new, synchronized Overleaf project. The current local `main.tex` is the initial source of truth.

## Repository boundary

The Git repository will contain only `/Users/vassig/research/papers/cv`. It will not include the surrounding paper archive. The repository will use `main` as its default branch and will be named `cv` on GitHub.

The repository will track:

- `main.tex`
- a concise `README.md` describing local builds and synchronization
- `.gitignore`
- this design note

Generated LaTeX files, including `main.pdf`, will remain untracked. Local and Overleaf builds will produce their own PDFs from the same source.

## Initial publication

Before publication, the local source must compile with:

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

After successful validation, the repository will receive an initial source commit and be pushed to a new private GitHub repository under the authenticated `GeorgeVassilakis` account. No existing GitHub or Overleaf content will be merged into the initial history.

## Overleaf connection

The user will create a new Overleaf project through **New Project → Import from GitHub → cv**. This preserves the GitHub history as the initial source and avoids the unsupported operation of connecting an existing Overleaf project to an existing GitHub repository.

Overleaf's GitHub synchronization is manual. At the start of an Overleaf editing session, the user should pull GitHub changes through Overleaf's GitHub integration. After editing, the user should push Overleaf changes to GitHub. Before editing locally, the user should run `git pull --ff-only`; after editing and building, the user should commit and push.

## Conflict policy

Only one side should be edited at a time. Each session begins by synchronizing and ends by pushing. If both sides change the same lines, GitHub remains the place to resolve the resulting Overleaf conflict branch before further editing.

## Acceptance checks

The setup is complete when:

1. the CV builds successfully from the tracked local source;
2. generated files are ignored;
3. the local repository has a clean `main` branch;
4. the private GitHub repository exists and matches the local commit; and
5. the user has exact instructions for importing it into Overleaf.
