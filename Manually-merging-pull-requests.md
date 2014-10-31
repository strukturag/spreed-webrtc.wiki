## Set up

```
 $ git remote add $ACCOUNT https://github.com/$account/spreed-webrtc.git
 $ git fetch $ACCOUNT
 $ git checkout --track $ACCOUNT/$BRANCH -b $BRANCH
 $ git rebase master
```

## Modify working directory

 - Reformat and fix the pull request branch as required.
 - Once the changes are finalized and commited to the local branch, you typically will want to squash multiple commits into a single commit. For example use `git rebase --interactive --autosquash`. Check if it makes sense to keep multiple commits and squash them accordingly as you see fit.

## Merge into master and push

Before merging to master, make sure your local master fork is up to date.

```
 $ git checkout master
 $ git merge --no-ff --log -m "Merge pull request #$PR-NUMBER from $ACCOUNT/$BRANCH" $BRANCH
 $ git push spreed-webrtc master:master
```

You should add `--no-ff` for third-party contributions as it adds a seperated commit for the merge. If the PR is from the core team it shouldn't be added.

The above commands assume you have configured a `spreed-webrtc` remote like this:

```
 $ git show remote spreed-webrtc
 * remote spreed-webrtc
   Fetch URL: git@github.com:strukturag/spreed-webrtc.git
   Push  URL: git@github.com:strukturag/spreed-webrtc.git
