# Getting started with Datalad / git-annex

## Tips/tricks:
* Go through the git-annex walkthrough *first* https://git-annex.branchable.com/walkthrough/ before using datalad
* git-annex puts files (symlink targets) in lock-down (read-only); to make changes you need to unlock them, then commit (commit automatically locks them again)
* when you create a github sibling, you need to also make *it* aware of any special remotes (i.e. those to get the data) see below


## 1. create a datalad dataset

`datalad create`

This uses git-annex init to create a local repository

## 2. add files to the repository

` datalad add sub-*`

## 3. save state 

` datalad save`

## 4. make a remote to actually store the files
In this example, using a local webserver
* create a webserver with python:
python -m SimpleHTTP 

## 5. to share on github:
`datalad create-sibling-github --github-organization ORGNAME REPONAME`

Creates a github repository, and adds it as a remote to the local repository (named github, i.e. ` -s github`)

At this point, the github repository will have git annex symlinks, but no special remotes to actually retrieve the data. To do this, need to (see if there is better way to do this):

```
cd ~/
git clone http://github.com/ORGNAME/REPONAME mygitrepo
cd mygitrepo
git remote add webserver http://REMOTE_SERVER_NAME:8000/datalad/.git
git annex enableremote webserver
git annex sync  # could datalad update be used instead?
```

## 5. 