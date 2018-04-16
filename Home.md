# Getting started with Datalad / git-annex

## Things to remember:
* git-annex puts files (symlink targets) in lock-down (read-only); to make changes you need to unlock them, then commit (commit automatically locks them again)
* when you create a github sibling, you need to also make it aware of any special remotes (i.e. those to get the data)


## 1. create a datalad dataset

```datalad create```

This uses git-annex init to create a local repository

## 2. add files to the repository

``` datalad add```

