# git-helpers

Collection of quick-and-dirty helpers for working with git.
If put into the `PATH`, they are available as subcommands for the `git(1)` CLI.

## `git recent`

This command lists local branches ordered by their head commit's date, starting with the most recent one.
I often find myself wondering what I named the branch I was working on the other day.
With this command, it's often enough to run `git recent | head` to refresh my memory.
