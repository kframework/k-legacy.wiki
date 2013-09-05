This page list specific commands for doing things in Git that we used to do in SVN on Google code, that people on the project have asked about.

### Recover a deleted file

The command `git checkout -- <file>` will overwrite file with it's contents in whatever version you have checked out, replacing deleted files and overwriting modifications.
The easiest way to use it is probably to run `git status` whose output includes a reminder of this command and a list of all (non-ignored) modified and deleted files so you can just copy and paste filename.

"svn up" was used to replace deleted files, "git pull" doesn't do that because it considers deleting files to be possibly an intentional local change that it doesn't want to overwrite.
