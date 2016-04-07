# git-sync

This is a script to easily update all the local branches of a repository from an upstream remote/branch. To use it, copy the script to a location in your `${PATH}`. Then, within a clean repository. just run

```
$ git sync <remote> [<branch>]
```

This will fetch from `<remote>/<branch>`, merge it to each of your local branches, then push each branch to your origin. Branches with merge conflicts are skipped. At the end, the script tells you which branches successfully merge and pushed, which failed, and which were skipped.