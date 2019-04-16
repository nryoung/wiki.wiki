Commands and info about Git that I find useful


## Renaming a local and remote branch

1. Rename your local branch.
If you are on the branch you want to rename:

```bash
$ git branch -m new-name
```
If you are on a different branch:

```bash
$ git branch -m old-name new-name
```

2. Delete the old-name remote branch and push the new-name local branch.

```bash
git push origin :old-name new-name
```

3. Reset the upstream branch for the new-name local branch.
Switch to the branch and then:

```bash
git push origin -u new-name
```

## Making a new branch with a different base than `master`

```bash
git branch -b <new-branch> <branch-you-want-track>
```