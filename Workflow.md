# When do I open an issue?

* When there's something you want to document discussing about.
* When there's something that needs doing but you're not ready to hop into it immediately.

# When do I open a Pull Request?

* When you have some changes in a local branch ready to be merged.
* When you're going to be working on something for some time and want to keep the process public.

If your PR is meant to resolve an issue mention it using it's number, like [#7](https://github.com/HeisenbergPeople/weather-station-site/pull/7) references [#5](https://github.com/HeisenbergPeople/weather-station-site/issues/5).

Either way, add a short description of what the PR is about. You can just copy or quote the one from the issue, if there's one.

# I think my PR is ready. What do I do next?

Mark it with the `needs review` label first. The reviewer might have some comments and/or feedback. Once you both agree the PR is ready she'll try to merge it as described below.

She might ask you to rebase the branch atop the current master. It's ok to force push the rebased version. Nobody should start work off of something that's in review.

# How do I merge a PR?

Do *not* use the web interface.

Check that the branch starts atop the current `master`. If it doesn't try to rebase it. If it fails or requires manual intervention, ask the submitter to clean things up. It's their responsibility, not yours.

Next, checkout the current master and do a merge with the `--no-ff` option. Finally, push the new master to the central repository.

If it fails, do *not* force the push. Instead:

* fetch changes from the central repository
* force reset your local master to the last common point with the remote one
* fast-forward it to the remote one
* ask the submitter to rebase atop the new remote master and push the new version of his branch
* repeat the procedure from it's start.