# Getting started with Datalad / git-annex

## Tips/tricks:
* Go through the git-annex walkthrough *first* https://git-annex.branchable.com/walkthrough/ before using datalad
* git-annex puts files (symlink targets) in lock-down (read-only); to make changes you need to unlock them, then commit (commit automatically locks them again)
* when you create a github sibling, you need to also make *it* aware of any special remotes (i.e. those to get the data) see below
* use the datalad flag `--existing replace` if a command is interrupted to force replace



## 1. create a datalad dataset

`datalad create`

This uses git-annex init to create a local repository

## 2. add files to the repository

```
datalad add sub-*
```
* note this does an implicit `datalad save` as well

## 4. make a remote to actually store the files

In this example, using a local webserver, created with python, to host the files, along with a datalad-created webpage.
* To start the server, run the following in a background terminal (creates server on port 8000):
```
mkdir ~/public_html
cd ~/public_html
```
For Python2:
```
python -m SimpleHTTPServer
```
For Python3:
```
python -m http.server
```
* Back in your datalad repository, add this url as a sibling (git remote)
`datalad create-sibling --ui true --target-url http://LOCALHOSTNAME:8000/DATASETNAME USER@LOCALHOSTNAME:~/public_html`
* the `--ui true` flag creates a index.html for the datalad dataset
* this could have also been a remote webserver with ssh access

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


## Things I still need to clarify/try out:
* datasets and sub-datasets -- how datalad deals with them, and what underlying git-annex/git representation is
* using other special remotes (dropbox, S3 etc..)
