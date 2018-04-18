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

## 3. Create a webserver to host the files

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

## 4. Setup the remote ssh/web server as a sibling to the datalad repository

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

## 5. To share on github:

Creates a github repository, and adds it as a remote to the local repository (named github, i.e. ` -s github`)
`datalad create-sibling-github --github-organization ORGNAME REPONAME --publish-depends webserver`
* the --publish-depends ensures that if you publish to github, it first does a publish to webserver
* to populate the repository, do a publish:
`datalad publish --to github

Now, for another user to get the files, just need to:
```
git clone http://github.com/ORGNAME/REPONAME mygitrepo
cd mygitrepo
git annex enableremote webgit #this was from create-sibling --as-common-datasrc
datalad get . # or git annex get, or git annex sync
```
* Note: if you try to get without enableremote first, will complain about repositories not available..
* Note 2: of course, the user needs to be able to access that webserver to get the files 


## 6: Metadata

Running the following command aggregates metadata into a .datalad/meta/meta.json
`datalad aggregate-metadata --guess-native-type`

* uses some referenced schemas to do this?? http://docs.datalad.org/en/latest/metadata.html

Can then search with e.g.:
`datalad search -s author Khan -R`


## Things I still need to clarify/try out:
* datasets and sub-datasets -- uses git submodules ; unfamiliar with this..
* using other special remotes (dropbox, S3 etc..);  dropbox uses a wrapper on rclone, has been finicky to get working on mac os x
* more details on metadata handling

