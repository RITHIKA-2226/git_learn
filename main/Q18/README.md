# Question 18 – Conflict in the Middle of a Rebase

## Resolved `pricing.c` Line
```c
#define DISCOUNT_RATE 15
```

## Mark Resolved & Continue Rebase
```bash
git add pricing.c
git rebase --continue
```

## Cancel Rebase Command
```bash
git rebase --abort
```
