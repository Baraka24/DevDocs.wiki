* Get the commit ID you want to cherry-pick:
`git log --author=username`

* Go to the branch where you want to cherry-pick:
`git checkout -b branchname`

* Cherry-pick:
`git cherry-pick -x CommitID`

* Resolve conflicts if there is then: `git add .`

* Terminate: `git cherry-pick --continue`

* Push your branch and create a MR:
`git push -u origin branchname`