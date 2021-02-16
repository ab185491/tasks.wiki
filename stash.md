The git stash command takes uncommitted changes (both staged and unstaged), saves them away for later use, and then reverts them from working copy.
> $ git stash -> to stash the current work

> $ git stash push -m -"some message"  -> to stash the current work along with message

> $ git stash list -> to list all stashed work

> $ git stash apply -> to revert the latest stashed work back to workspace

> $ git stash apply {INDEX_NUMBER} -> to revert the stashed work identified by INDEX_NUMBER, back to workspace
