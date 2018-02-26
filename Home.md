saaskit-stripe notes


## How repo history was preserved

```
git checkout -b merged
git rebase merged stripe-original
git rebase merged origin/stripe-original
git reset --hard eb84a7e
```
> 
Move root to *./stripe/*, inside *master*:

``git filter-branch --tree-filter 'mkdir stripe; mv * ./stripe; git mv -k * ./stripe' HEAD``