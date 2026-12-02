# Question 10 – Fixing the Last Commit Before Pushing

## Git Commands
```bash
git add login.css
git commit --amend -m "Add login page"
git log --oneline
```

## Explanation
Amending rewrites the commit hash and alters history, which causes divergence and conflicts for teammates who have already pulled the original commit.
