## Contributing

1. Create a new branch containing the changes you want to merge. If you do have commit rights to the main K repository, you may use it instead of your own fork. This allows others to help with fixes to your code instead of merely pointing them out.
2. If you know the right person to review your pull request, assign them to the PR. There should be one main reviewer (who will be responsible for merging the pull request) but you can ask for an opinion from multiple people.
3. Add the [ready-for-review](https://github.com/kframework/k/labels/ready-for-review) tag. 
4. Wait for the review. If the person doesn't make a complete review (marked by the [reviewed](https://github.com/kframework/k/labels/reviewed) tag) within two days, feel free to ask someone else.
5. Once you have addressed, either through code or comments, the raised issues, re-add the [ready-for-review](https://github.com/kframework/k/labels/ready-for-review) tag and assign the PR back to the reviewer (i.e.,  go to step 3).
6. Do not merge the pull request yourself. The reviewer will do it for you when they are content with the changes.

## Reviewing

1. You will be asked to do a review by being "@" mentioned on a pull request which is [ready-for-review](https://github.com/kframework/k/labels/ready-for-review). If you cannot make the review in the next couple of days, please tell the contributor as soon as possible. If you think you may not be qualified to review those changes, ask someone else either to take over the PR or give advice.
2. Make suggestions or even fix small things directly if you have time.
3. Once done, remove the [ready-for-review](https://github.com/kframework/k/labels/ready-for-review) tag and replace it with [reviewed](https://github.com/kframework/k/labels/reviewed), and assign the contributor to the PR.
4. Once the person has integrated the changes (and has marked the pull request with ready-for-review), if there is anything else that you are not content with, mention it and flip the ready-for-review/reviewed flags again (essentially go to step 1).
5. Once you are content with the changes, merge the pull request yourself. This way you are both saying that you are content with the changes, and you are putting permanent marker in the history (the merge commit) taking responsibility for the quality of the pull request.