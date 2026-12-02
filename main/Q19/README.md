# Question 19 – Merge or Rebase on a Shared Branch?

## Decision & Justification
Merge `main` into `feature/api` instead of rebasing. Because `feature/api` is a shared branch that Arun and Kavya have already pulled and are committing to, rebasing and force-pushing would rewrite shared commit history and cause conflicts for the team. Merging preserves existing commits and safely integrates `main`.

## Git Commands
```bash
git fetch origin
git merge origin/main
git push origin feature/api
```
