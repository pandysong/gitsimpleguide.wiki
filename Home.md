Welcome to the gitsimpleguide wiki!
# a simple guild for using git
## Set the git user’s info to save it to .git# config
git config --global user.email "your email address"
git config --global user.name "Pandy Song"

##Get the modified files
git status | grep modified: | awk -F: '{printf "%s ", $2}'
or 
git status | grep modified: | sed 's/modified://'

## get all modified file names so that you could use “git add” to stage the change for committing.
git status | grep modified: | sed 's/modified://' | xargs git add

##discard all uncommitted changes and all changes on the stage (index), this will not delete un-tracked files:
git reset --hard  

## move the object store to the previous commit
git reset HEAD^


## rebase
### git rebase master
rebase onto “master” on the current branch.

### git rebase remotes/origin/master
rebase onto “origin/master” on the current branch.

## git fetch –all

## using gitk --all  
to check graphically 

## git do pull
this will go to each sub dir and do “git pull”

## get diff for a specific file
git diff remotes/origin/master finename

## push
following  command will push to remotes/origin from local branch l_branch to remotes/origin/master
git push origin l_branch:master

## git reset to origin/master
git reset --hard origin/master

## undo commit
undo last commit, the change are retained in index buffer
git reset --soft HEAD^

## under last two commit, the changes on the last 2 commits will still be in index buffer
git reset --soft HEAD^1

## generate diff

git diff --full-index  origin/master > youdifffilename.diff

## Reset un-staged file to staged status
git checkout – [filename]
This will discard the unstaged changes, while keep the staged change untouched. 
