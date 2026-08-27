# CV

LaTeX source for Georgios (George) Vassilakis's CV.

## Build locally

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

To remove generated files:

```sh
latexmk -c
```

## Sync with Overleaf

This repository is linked to Overleaf through Overleaf's GitHub synchronization. Synchronization is explicit rather than automatic.

### Edit locally

1. Pull the latest GitHub version with `git pull --ff-only`.
2. Edit `main.tex` and build it locally.
3. Commit and push the changes to GitHub.
4. In Overleaf, open **Integrations → GitHub** and pull the GitHub changes.

### Edit in Overleaf

1. In Overleaf, open **Integrations → GitHub** and pull before editing.
2. Edit and compile the CV in Overleaf.
3. Open **Integrations → GitHub** and push the Overleaf changes to GitHub.
4. Before the next local edit, run `git pull --ff-only`.

Edit on only one side at a time. If Overleaf creates a conflict branch, resolve and merge it on GitHub before continuing.
