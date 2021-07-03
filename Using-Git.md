Git can seem complicated, but most of the commands are fairly basic and will become repetitive over time.

*  `git clone <repository_address>`: Clone contents of a remote repository to local machine.  
    *  On GitHub, a repository always shows a green button that says `Clone`. Copy the link (the SSH link) and then past this in the `<repository_address>` spot.
*  `git branch`: See all available branches and see the current working branch. Default shows local branches only. Run with `git branch -a` to see local and remote branches; `-r` shows remote only.
*  `git fetch`: If you have not cloned recently, new branches may be added/deleted from the repository. Use fetch to update Git's knowledge about which branches exist
*  `git checkout branch_name`. If checking out a remote branch, do NOT include the `remote/` in front of the name. 
