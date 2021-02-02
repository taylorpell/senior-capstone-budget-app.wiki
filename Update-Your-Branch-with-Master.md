# To Update Your Branch with the Master Branch, follow these steps:

- `git checkout *yourBranchName*`

- `git fetch`

- `git rebase origin/master`

  - If there is a conflict please go to the conflicting file and fix the conflict
  - To view conflicts run git status. Unstaged files(the red files) are the conflicting ones.
  - After you fix your conflicts, stage those files by running `git add .`
  - Continue rebaseing by running `git rebase --continue`
  - Repeat the steps if there are more conflicts

- `git status`

  - If rebase was successful and `git status` shows that the branch has diverged, you will have to force push.
  - Use caution. `git push -u origin *yourBranchName* --force`
  - A force push will overwrite everything that is on your github branch. BE CAREFUL!

- `git push`

# ALWAYS UPDATE YOUR BRANCH BEFORE PUSHING FROM YOUR LOCAL TO YOUR GITHUB BRANCH