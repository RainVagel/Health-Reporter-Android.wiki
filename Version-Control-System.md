* We will be using Github to hold our repository and the Git DVCS.
* We have decided on trying out the Gitflow workflow. Which has the following ideas:
    * There are two main branches.
        * The master branch will be used for major releases. Each major release will be released by the time of the iteration's deadline.
        * The development branch is where most of the work is done. Here when somebody starts working on a new feature, he or she will branch out and later merge back in. The only time a master and development branch are merged, is with a different release branch.
    * There is also a feature branch. Over here when a collaborator starts working on a new feature, they will branch out of the development branch and later merge it back in with a pull request.
    * A release branch for merging development and master branches. This branch will be used for final touches before an iteration deadline.
* This workflow should give us a lot of flexibility and merge history that in case something goes wrong, we can roll back and also review the code. It will also allow for example two people to work on an iteration deadline, while the other two can already work on the next iteration.
* Several members have done at least five commits/pushes to the repository.
* The repository is created with the basic project structure before the 1st deadline. This means that we have given thought on how we will structure our data, documentation, libraries etc.
* There is a trace of links between the tasks in issue tracker and code in VCS. Assessor is able to access the VCS in read-only mode.