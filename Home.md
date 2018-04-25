# Getting started with Datalad / git-annex

Adapted from:
http://datalad.org/asciicast/publish_on_github.sh

## Tips/tricks:
* Go through the git-annex walkthrough *first* https://git-annex.branchable.com/walkthrough/ before using datalad
* git-annex puts files (symlink targets) in lock-down (read-only); to make changes you need to unlock them, then commit (commit automatically locks them again)
* when you create a github sibling, you need to also make *it* aware of any special remotes (i.e. those to get the data) see below, unless you use the --as-common-datasrc command when setting it up.. (although still need to enable the remote)..
* use the datalad flag `--existing replace` or `--existing reconfigure`` if a command is interrupted to force replace

## Useful git annex commands:
```
git annex remote #lists remotes
git annex list #lists files, indicating which ones are located where
```
# Walkthrough

## 1. create a datalad dataset

`datalad create`

This uses git-annex init to create a local repository

## 2. add files to the repository

```
datalad add sub-*
```
* note this does an implicit `datalad save` as well

## 4. make a remote to actually store the files

In this example, using another system with ssh access, creating a webserver (python) to host the files, along with a datalad-created webpage.
* To start the server, run the following in a background terminal (creates server on port 8000):
```
ssh REMOTEHOST
mkdir ~/pub_html
cd ~/pub_html
#one of:
python -m SimpleHTTPServer #if python2
python -m http.server #if python3
```
* Back in your datalad repository, the command create-sibling creates a git annex remote with ssh access. 
* For http access, you need to also use the  --as-common-datasrc and  --target-url options to make a type=git special remote 
`datalad create-sibling --ui true --target-url http://neuron.imaging.robarts.ca:8000/deepbrain7T/.git alik@neuron.imaging.robarts.ca:pub_html/deepbrain7T --as-common-datasrc webgit -s webserver`
* Note: the `--ui true` flag creates a index.html for the datalad dataset

* Now, for those that can access that webserver, can go to:
http://REMOTEHOST:8000/DATASETNAME
* note: no data is on the server yet! not even links; need to publish to the sibling:
`datalad publish --to webserver`
* At this point, the links are there, but no actual files! To make it transfer files:
`datalad publish --to webserver --transfer-data all`
* Now you have files shared on a webserver!

## 5. to share on github:
* Suppose we want to share on a github repo, i.e. so a new user could just clone the repo and get the files.
* The following creates a github repository, and adds it as a remote to the local repository (named github, i.e. ` -s github`)
`datalad create-sibling-github --github-organization ORGNAME REPONAME --publish-depends webserver`
* the --publish-depends ensures that if you publish to github, it first does a publish to webserver
* after running this, the github repo will be created, but empty. To populate use publish:
`datalad publish --to github

## 6. getting the files from a special remote:

```
cd ~/
git clone http://github.com/ORGNAME/REPONAME mygitrepo
cd mygitrepo

*At this point, the github repository will have git annex symlink, but no special remotes enabled to get the data. 
*i.e. this command would return an error:
`datalad get .`
*To enable the sshserver special remote that was set-up, from `--as-common-datasrc webgit`, can use 
`git annex enableremote webgit`
*note: not sure if there is a datalad command to do the above; this doesn't seem to be required in the datalad example

*If you didn't use the `--as-common-datasrc webgit` command, can still create your own special remote to this repository:
```
git remote add webserver http://REMOTE_SERVER_NAME:8000/datalad/.git
git annex enableremote webserver
git annex sync
```

## 5. Now let's try a different type of special remote


## Things I still need to clarify/try out:
* datasets and sub-datasets -- how datalad deals with them, and what underlying git-annex/git representation is
* using other special remotes (dropbox, S3 etc..)
