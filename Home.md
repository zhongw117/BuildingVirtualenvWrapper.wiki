## Create a new repository on the command line
### touch README.md
### git init
### git add README.md
### git commit -m "first commit"
### git remote add origin https://github.com/gitname/repository.git
### git push -u origin master
## Push an existing repository from the command line
### git remote add origin https://github.com/gitname/repository.git
### git push -u origin master

## If it shows "! [rejected] master ->master(non-fast-forward")

### try:

### git fetch origin master
### git merge origin master
## If still existing error: (non-fast-forward)

### git fetch origin master:tmp
### git rebase tmp
### git push origin HEAD:master
### git branch -D tmp