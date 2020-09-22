## Git

* Forcefully replacing a remote branch (A) with another branch (B)
  * Backup and delete local version of A
  * Rename branch B to match branch A's name with `git branch -m <A>`
  * Force push the renamed branch with `git push -f origin <A>`
* **Checking out a forked repo's branch**:
  * `git fetch git@github.com:theirusername/reponame.git theirbranch:ournameforbranch`
  * Pushing modifications back: `git push git@github.com:theirusername/reponame.git ournameforbranch:theirbranch`
  * Can use dotfiles' `gitcheckoutfork <user/repo> <branch>` function
 [source](https://stackoverflow.com/a/42716331/341512)
* Rebase another branch onto your branch: `git rebase --onto master your_branch your_branch_and_new_changes`
* Interactive-rebase changes that aren't in master: `git rebase -i master`
* To restore discarded vim commit message in editor after `git reset --soft HEAD^`, do: `git commit -c ORIG_HEAD`

## Github

* Use `?ts=2` to change tabs from 8 spaces to 2
* Use "split" diff in PR diff views
* Ignore whitespace with `?w=1`
