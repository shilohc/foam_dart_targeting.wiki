## Setup

Set up a catkin workspace, [as described in the ROS tutorials](http://wiki.ros.org/catkin/Tutorials/create_a_workspace).  

Fork [https://github.com/ShilohAndRyan/foam_dart_targeting](the project repo).  

Clone the repo:
```
cd <your_catkin_ws>/src/
git clone https://github.com/<your_username>/foam_dart_targeting.git
git remote add upstream https://github.com/ShilohAndRyan/foam_dart_targeting.git
```

Now, if you run
```
git remote
```
you should see remotes named `origin` and `upstream`.  Running
```
git remote show upstream
```
should output something similar to the following:
```
* remote upstream
  Fetch URL: https://github.com/ShilohAndRyan/foam_dart_targeting.git
  Push  URL: https://github.com/ShilohAndRyan/foam_dart_targeting.git
  HEAD branch: master
  Remote branch:
    master new (next fetch will store in remotes/upstream)
  Local ref configured for 'git push':
    master pushes to master (up to date)
```
Check that the fetch/push URLs point to the upstream repository at github.com/ShilohAndRyan/foam_dart_targeting.git.  

## GitHub Workflow

Create a new feature branch to do your work in:
```
git checkout -b <branch_name>
```
Don't make any changes in the master branch.  

Make some commits in your feature branch.  Commit messages should be concise.  The first line should be imperative and limited to 50 characters or so.  Any additional explanation can take place in subsequent paragraphs (separated from the subject line by a blank line).  Generally, you should follow [these guidelines](https://chris.beams.io/posts/git-commit/) when writing commit messages.  

Use rebase to bring your branch up-to-date with upstream changes.  To rebase your feature branch onto the master branch of the upstream repository:
```
git rebase upstream/master
```
[This tutorial](https://www.atlassian.com/git/tutorials/rewriting-history/git-rebase) is a good introduction to the concept of rebasing.  

You can also use an [interactive rebase](https://www.atlassian.com/git/tutorials/rewriting-history#git-rebase-i) to combine commits and rewrite commit messages.  

Periodically push your changes to your fork of the repository:
```
git push origin <your_feature_branch>
```

When you're ready to have your changes pulled into the upstream repository, open a pull request on GitHub.  This is an opportune time to clean up your commit history, if necessary.  
TODO: write more about pull requests