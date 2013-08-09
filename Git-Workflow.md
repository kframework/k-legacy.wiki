As we've just migrated from subversion, we're going to try to keep a subversion-style workflow on master.
This means project members can all commit directly onto master, and we keep a linear history unless we actually mean to merge a branch.

A good start is [Atlassian's Centralized Workflow guide](https://www.atlassian.com/git/workflows#!workflow-centralized)

There are only a few things to add

* Running "git pull" without the --rebase option will by default make a merge commit and a nonlinear history, so we should run "git config pull.rebase true" in your checkout to make that option the default. Or, just avoid git pull entirely and use "git fetch" and "git rebase" separately.

* gitk shows a nice visual view of the history of a branch, so running it right before you push (while you are on branch master, or explicitly like "gitk master origin/master") will let you see if you like what you are just about to push.

## History Translation

The git repository was converted from the Google Code repository at http://code.google.com/p/k-framework/ with git-svn. We also tried to translate SVN tags to git tags. A simple tag on master marks a version of the code that was tagged in SVN, a pair of tags lca/TAG and TAG indicates that the contents of the tag were modified in SVN, then lca/TAG points to the version on master that it diverged from (for the convenience of tools like git-describe), and TAG points to a commit including the modifications. For full history, the branches converted from SVN tags are retained in this repository under refs/tag-history.