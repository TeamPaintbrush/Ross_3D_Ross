# GitHub: push and pull

Run these in a normal **VS Code terminal** opened in the Ross_3D_Ross folder, not the Claude Code terminal (the GitHub sign-in prompt hangs there).

## First time only

Create an empty repo at https://github.com/new (no README), then:

```
git remote add origin <repo URL>
git push -u origin main
```

## Every day

```
git sync "what I changed"
```

Commits everything not in `.gitignore`, pulls from GitHub, then pushes. Move anything that shouldn't be uploaded into `local-only/` first.

Or by hand: `git pull origin main`, commit, `git push origin main`. Check where you stand with `git status -sb`.
