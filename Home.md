Welcome to the GraceShopper wiki!

Reset everything
* `git fetch origin`
* `git reset —-hard origin/master`

Make sure to have fresh master
* `git checkout master​` or `git checkout origin/master​` (to prevent comparing changes)
* `git pull origin master​`

​​Check branch
* ​`git branch`

Create branch of ​master​ & switch 
* `git checkout -b tams_branch`

Continually edit and commit
* `git add .`
* `git commit -m 'commit message'`
* `git push origin tams_branch`

Switch branch (checkout)
* `git checkout master​`, ​`git pull​`, switch to branch, ​`git merge master​`. Fix conflicts
* Push the branch to origin
* When task is complete, make a pull request (and reference the issue) on GitHub

Locally work with someone else’s branch
​* fetch it
* ​`git fetch origin​`

​Check it out
* `git checkout origin/someone-elses-feature​`

Create local copy
* `git checkout -b someone-elses-feature​`

Now you can commit and push against their branch as well
When a branch has been merged on GitHub - delete the local branch version of it and pull down your new changes to master