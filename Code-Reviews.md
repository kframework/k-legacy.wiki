In order to enforce good code quality in our repository, we will be implementing a code review policy for all commits to the K framework repository's master branch. The purpose of this document is to outline and explain this policy as unambiguously as possible in order to answer questions that might arise in the execution of code reviews.

# Code Review eligibility

All code committed to the "master" branch of the K framework repository must be code reviewed. It is up to you to decide how best to allocate your time and effort in order to make this happen, however, be aware that only clean code will be allowed to be pushed to master, and some workflows will make that easier than others. For example, all commits to a long-running feature branch must be code reviewed or we will automatically reject the pull request to merge the branch into "master". So you should consider committing to that branch on a fork and sending a pull request out.

## Example commits that should be code reviewed

* Commits to a fork of a long-running feature branch that you intend to eventually merge into master
* Commits to a short-running feature branch that you will merge quickly
* Commits to a fork of the k framework repository that you would like to pull into the main repository

## Expectations for changes

* Commits to be code reviewed should be [tested](Testing).
* Commits to be code reviewed which leave some specific piece of functionality undone for later should have that functionality labelled with a TODO.
* The reviewer can reserve the right to **categorically reject** a change if they believe it is too hard to understand because of the way it intermixes multiple conceptually unique modifications to the code.
* Commits to be code reviewed should do their best to strive to be clean according to the [Code Quality Principles](Code-Quality-Principles).

# Code Review process

In order to commit your code to master, you must get it reviewed first. To do this, commit it to someplace that is not subject to code reviews (i.e. either a short-term feature branch or a fork of the main repository). Then log in to github and create a pull request. 

## Code Reviewers

All code must be reviewed by two people. An approved "senior engineer", and another team member who is expected to own responsibility for that section of the code base. For example, if someone were to commit to the Java Rewrite Engine, it is expected that they get both a senior engineer and someone else familiar with the Java Rewrite Engine to review the change.

## Expectations on reviewers regarding timeline

In order to ensure that lack of developer interaction does not bottleneck the productivity of developers, we are instituting a policy that all code reviews in which you are explicitly asked to review should either be reviewed within 2 business days, or else you should explain in a comment on the pull request why you are not able to complete the pull request right away and give a date you plan to get to it. If you are unable to get to it at that date, you must continue to provide updates until you are able to complete the review. Failure to abide by these simple rules will mean that your own changes that you want others to review will not be eligible to be merged until you complete the pending reviews.

It is the responsibility of the owner of the change to remind any users who have not reviewed within 1 business day that they only have one additional business day in which to review the code. For the purposes of enforcement, the reviewer is only subject to penalty if they do not either review the code or explain when they intend to review the code within one business day of the reminder, which must be issued at least one business day following the original code review submission.

## Expectations on reviewers regarding review content

The senior engineer reviewing the code ultimately has final veto regarding whether the code goes out. If they say it's fine, it's fine. If they say it's not fine, it's not fine. If they tell you to change something, you either change it or attempt to persuade them it should not be changed, and if you can't persuade them, you need to bring it up in a larger design review and reach group consensus before you can check the code in.

That said, **it is not the senior engineer's responsibility to make design decisions regarding system behavior.** In other words, if you can demonstrate to me that you are able to provide a clean design and implementation of the choices you made in order to pursue your own research, the senior engineer cannot force you to change the direction you are taking your code. I (Dwight) ran into situations recently where I overstepped my authority, so I wanted to formalize this. There is a difference between code that does something uncleanly and code that cleanly does something slightly different than you think it should do, and we need to respect that distinction. So if you feel the senior engineer is overstepping their bounds, you should direct them to review this policy and if you cannot reach agreement following that point, you should bring Grigore into the discussion to arbitrate.

The senior engineer is expected to be familiar enough with code quality to understand whether the code is ready to go out. This means documentation, test coverage, style and cleanness of the code, and design considerations in the architecture of the change. Only engineers on the team who can demonstrate proficiency in each of these areas will be eligible to be considered as senior engineers.

The second reviewer is expected to _understand_ the change. If they have feedback, great. The more we can improve the code, the better. But their purpose in the review process is a little different. They are present in order to ensure that no code is written which is not understood by the other members of the group who need to be able to maintain a change. In order to do this, they must be able to explain in very clear terms what the change is doing, why, and how. If they cannot do this easily, the primary owner of the change needs to modify their commit to make it easier to understand these things. It is not the responsibility of the owner to explain their code. It is their responsibility to make it _self-explanatory_. It is also the responsibility of the senior engineer to not approve any changes which do not meet this minimum requirement between the owner and the second reviewer.

# Enforcement

In order to speed up the development process, we will not at first be preventing users from committing to the k framework's master branch. Instead, we will have a mechanism of punitive enforcement where users who do not obey the policy as laid out above will be subject to processes which ensure the eventual enforcement of the policy.

Users who commit code to the master branch or a long-running feature branch which has not been approved by the senior engineer and understood by a second reviewer have committed what for the purposes of this policy we will call a "violation". Users who commit a violation but immediately remove the offending change from the respective branch have "self-corrected" their violation. Users can commit violations on accident without penalty as long as they immediately self-correct the violation. 

Users who commit violations purposely or who do not self-correct their violation immediately are put on probation. Probations last two weeks. A user who commits a violation while on probation and does not immediately self-correct will have the ability to commit to the main repository removed. Users who would otherwise go on probation a third time will also have their access removed.

## Dealing with loss of access

Loss of commit access to the repository will not significantly impact your productivity. Continue to make changes on your own fork of the repository and submit pull requests. If they are approved, the senior engineer with commit access will complete the pull for you.


# Example commands

## Create a fork (do this once)

1. Go to: https://github.com/kframework/k
2. Click the "Fork" button in the upper right, then select your personal account.
3. In your git console, run `git clone` with the argument in the right sidebar on github. For example, Dwight runs `git clone https://github.com/dwightguth/k.git`.

## Create a new clean branch to contain your change

In order to simplify the process of manipulating changes, it is often very convenient to have a local branch named "master" which tracks "origin" and contains no local changes. This allows you to easily create new clean branches by running the command `git checkout -b <branch_name> master`. These branches then contain your changes so that the "master" branch remains unmodified and in sync with the main kframework repository.

To create a new feature branch to commit your changes to, run the above command. However, if you already have made changes to your local "master" branch, it is advisable to move these changes onto a feature branch. To do this:

    git checkout -b <branch_name> master # this creates a branch containing your changes so they are not lost when you rebase master
    git checkout master # move back to master branch so that the following command works correctly
    git reset --hard upstream/master # reset working copy and all local commits to the upstream/master which is clean

By making your changes only on branches of your local "master" branch, you simplify the process of merging, rebasing, moving changes between branches, etc.

## Make your change

4. Once you have a working copy, make your changes, committing as necessary. Then push to your fork. Make sure if you merge changes from another branch that you rebase in order to keep the history clean, unless you have already made your commits public (e.g. for code review), in which case you should merge (and not rebase) in order to preserve history for others to view.

## Create the pull request

5. Log into github and click "Pull request" next to the line that says "This branch is <X> commits ahead and <Y> commits behind master".
6. Make sure you are submitting the correct change, type up a description for it, then submit it. This automatically emails everyone watching the K framework repository except yourself.
1. If you need a particular user to review your change, you should tag their Github user ID in the pull request description. For example to ask me to review something you might say "@dwightguth Please review."
7. At this point it becomes the responsibility of reviewers to comment on your change and either approve it or request modifications. They can do this by accessing the pull request online and commenting on the change or on specific lines of code. If they request changes, you can update the pull request simply by pushing further changes on the same branch to your fork. Once the pull request is approved, you are free to click the "Merge pull request" button on the bottom of the pull request screen to automatically merge and close the pull request.

## Continuing to work after submitting the pull request

8. Note that any push made to the same branch after the pull request is opened but before it is closed will add that commit to the pull request. To continue working on a different change during that time period, you must work on a _branch_.
9. Create a short-term feature branch in your fork by running the command `git branch <branch_name> <commit_id_to_branch_from>`. For example to create a branch named "foo" from the commit immediately prior to the most recent, you might run `git branch foo HEAD^`. For information on how to specify commits, see `git help revisions`
10. Switch to the new branch by running `git checkout <branch_name>`.
11. Start making your new change. When it comes time to perform a pull request, push the changes upstream to the branch you created by running `git push origin <branch_name>`.
12. Proceed from section "Create the pull request"

## Syncing your fork with the upstream repository

13. (do this once) run `git remote add upstream <github_url_for_main_repo>`. This adds a remote repository to your local repository for the kframework/k repository.
14. Run `git pull --rebase upstream <branch_name>` to sync a particular branch with the main repository. Do this if you are creating a new pull request and see that it contains commits that are not yours.

# Summary and conclusions

This policy is intended to improve the code quality of all code in the master K framework repository. By doing this, we increase efficiency in the long run by preventing long delays that arise from having to clean up, refactor, and fix bugs in code. Consistently industry case studies show that productivity is increased when the code base is in a clean state all the time, and evolves by moving incrementally from clean state to clean state. By causing each commit to be reviewed by someone familiar with the component that is changed, we also ensure any one team member may leave the team without impacting the overall understanding of the code base.

We understand that this transition is complex and requires a lot of details to work correctly. So if you have questions, please email us at dwight.guth@runtimeverification.com and grosu@illinois.edu.