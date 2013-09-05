This page list specific commands for doing things in Git that we used to do in SVN on Google code, that people on the project have asked about.

### Visualize status

`git status` will tell you what branch you are on, and summarize changes you've made, divided into the changes you've staged (marked to include in your next commit), and other changes. It also includes useful reminders of the commands to unstage or to completely forget and overwrite the local changes.
With the `--ignored` flag it also lists all files that exist but are covered by the `.gitignore` files, in case you want to check on that.

`gitk` displays a graph of the commit and branch history starting from whatever you've checked out, annotating any of the older commits that happen to be the head of some branch or tagged with some tag,
and letting you inspect lots of things.
It can take as arguments as many local branch names like <branch> and remote branch names like origin/<branch> as you like, and then will show a combined graph including history back from each of those points. (there are tons of extra options and argument forms you can find in man pages, one particularly useful form is `<branch>...<branch>` to show only commits from the two branches back up to common ancestors, if you are thinking about a merge).

### Recover a deleted file

The command `git checkout -- <file>` will overwrite file with it's contents in whatever version you have checked out, replacing deleted files and overwriting modifications.
The easiest way to use it is probably to run `git status` whose output includes a reminder of this command and a list of all (non-ignored) modified and deleted files so you can just copy and paste filename.

"svn up" was used to replace deleted files, "git pull" doesn't do that because it considers deleting files to be possibly an intentional local change that it doesn't want to overwrite.
