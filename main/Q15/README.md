# Question 15 – Resolving a Merge Conflict in the Website Title

## Start Merge & List Conflicted Files
```bash
git merge feature/footer
git diff --name-only --diff-filter=U
```

## Resolved `index.html` Line
```html
<title>TechSoft Student Portal</title>
```

## Mark Resolved & Complete Merge
```bash
git add index.html
git commit --no-edit
```
