##Why Github?

We chose Github as version control so that all the members are able to work on the same project at the same time on different machines. With Github we will be synchronized to the remote repository on all machines.

###Branch Model

We decided to setup our Github repository with 2 infinite lifetime branches, develop and release. Which is based upon [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model) by Vincent Driessen.

There are also several temporary feature branches named with appropriate names created from the develop branch. These feature branches are created for each new feature set and killed upon the completion of the task. The progress from the feature task is merged to the develop branch once the code is done.