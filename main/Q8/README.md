# Question 8 – A Password Was Already Committed

## Git Commands
```bash
git rm --cached config.env
git commit -m "Stop tracking config.env"
git push origin main
```

## Explanation
`.gitignore` only prevents untracked files from being added to Git; because `config.env` was already committed and tracked in the repository, Git continues to track changes to it until it is explicitly removed from the index.

## Recommended Action
Rahul should immediately rotate/change the exposed database password, as it is already present in the remote commit history.
