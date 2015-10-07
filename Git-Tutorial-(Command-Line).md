##How-To

This describes how to get an remote repository to an existing local directory. First a Github shell needs to be installed. A program called Github Desktop contains both a desktop client and a shell. On Mac the Git shell is prepackaged with Xcode.

* Start Git Shell program (Program starts automatically in your Github folder)

#### Git Clone
The command git clone which gives the user a full copy of the data from the remote repository on Github.
* git clone https://github.com/FriendlyAppDA401A/MeetApp.git

####Check branch updates/changes
* git status (also displays uncommitted added files)

####Download latest up-to-date version of branch
* git pull origin "current branch"

####Branch a new feature from _develop_ branch
* git checkout develop (if not already in develop, step into develop branch)
* git checkout -b newBranchName (create new feature branch from develop branch)

####Commit local work to branch
* git add . (adds all files)
* git commit -m "message describing what you have done" (always write a message)

####Push work to repository
* git push origin "current branch name"

####Merge feature branch with develop branch
* git checkout develop (step into develop branch before merging)
* git merge --no-ff myNewBranchName (merge myNewBranchName with develop branch and no default fast forward mode to keep branch history)

####Kill an obsolete merged feature branch
* git branch –d myNewBranchName