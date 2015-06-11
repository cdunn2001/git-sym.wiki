---
> `git clean -xdf` removes my `.git-sym` symlink!

Use this alias:
```
git config --global alias.cleanx 'clean -x -e .git-sym'
```
---