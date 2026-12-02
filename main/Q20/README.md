# Question 20 – Release Week: Feature Branch to Production

## Git Commands
```bash
# 1. Create branch and commit invoice feature
git switch -c feature/invoice
git add invoice.c
git commit -m "Add invoice generation"

# 2. Fetch and merge origin/main into feature/invoice
git fetch origin
git merge origin/main

# 3. After resolving conflict in invoice.c (keeping both changes), stage and commit
git add invoice.c
git commit --no-edit

# 4. Push feature/invoice to origin
git push -u origin feature/invoice

# 5. Switch to main, merge with a merge commit, and push
git switch main
git merge --no-ff feature/invoice
git push origin main

# 6. Delete feature/invoice locally and on origin
git branch -d feature/invoice
git push origin --delete feature/invoice
```
