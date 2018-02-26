saaskit-stripe notes


## How repo history was preserved

```
git checkout -b merged
git rebase merged stripe-original
git rebase merged origin/stripe-original
git reset --hard eb84a7e
```
> 
Move root to *./stripe/* (inside *master*):
```
git filter-branch --tree-filter 'mkdir stripe; mv * ./stripe; git mv -k * ./stripe' HEAD
```

Move LICENSE file back into roo (inside *master*)t:

```
git filter-branch -f --tree-filter 'mv stripe/LICENSE LICENSE; git mv -k stripe/LICENSE LICENSE' HEAD
```