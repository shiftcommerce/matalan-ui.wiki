Welcome to the ui-bowerdeploy wiki!

WIP. IH to update.

Below is currently a dump of all the commands used to (in no particular order) split the dist folder into it's own branch, pull that branch into a newly created (or locally pre-existing) repo, delete the history, and of course register, de-register and update the bower repo.


```
## assumed osx or nix, filepaths:
# ~/Web/matalan         - entire matalan root
# ~/Web/matalan/ui-kit  - front end ui kit root


## create new subtree branch from required dist folders
## from ui-kit having a production ready dist folder. 
## current recommendation is gulp demo and check all ok in localhost:5000

# create the new preparation branch
git checkout -b bower-prep

# add & commit our required folders from dist to this
git add dist/css dist/js dist/img -f && git commit -m "Bower reg prep"

# push the dist folder from our previous commit to a new branch
git subtree push --squash --prefix dist origin bower-deploy

# switch to that new branch
git checkout bower-deploy

# delete prep branch
git branch -d bower-prep


# create a folder for the git repo side of the bower package
# or switch to existing bower deploy repo and jump to 'pull' below
cd ~/Web/matalan/

# create folder
mk ui-deployment

## either create a new repo if this is the first time
git init
## or clone the existing repo from github
git clone git@github.com:flex-commerce/ui-bowerdeploy.git
# and (or jump to here if pre-existing folder) pull the branch from our local big repo to our local small repo
git pull ~/Web/matalan/ui-kit bower-deploy

# if remote is not set, you'll need this to push & pull via github
git remote add origin git@github.com:flex-commerce/ui-bowerdeploy.git


## Tags should match semver we set in bower.json. preceding v is optional but good practise in git tags.
# tag a commit
git tag v0.0.1

## if you need to re-tag a specific commit, eg, noticed an need a hotfix before rollout
## re tag a commit (will overwrite / move identical tags so no need to remove old)
## HEAD can be substituted with a commit ref as usual
git tag -a v0.0.3 HEAD -f

# push tags to remote
git push origin --tags -f

# if remote is still not set after previous remote add command
git push origin -u master


##
## pull from github and register bower package, only needed once
mk uipackage
git clone git@github.com:flex-commerce/ui-bowerdeploy.git .
bower register matalan-ui git@github.com:flex-commerce/ui-bowerdeploy.git
## test
..
mkdir uibower
cd uibower
bower install matalan-ui




## DANGER here
# strip all git history
git checkout --orphan newBranch
git add -A
git commit
git branch -D master
git branch -m master
git push -f origin master
```