---
> `git clean -xdf` removes my `.git-sym` symlink!

Use this alias:
```
git config --global alias.cleanx 'clean -x -e .git-sym'
```
---
> How can I make `git-sym update` run automatically?

Add a post-checkout script as `.git/hooks/post-checkout`:
```
#!/bin/sh
exec git sym -v update
```
---