Git can seem complicated, but most of the commands are fairly basic and will become repetitive over time.

*  `git clone <repository_address>`: Clone contents of a remote repository to local machine.  
    *  On GitHub, a repository always shows a green button that says `Clone`. Copy the link (the SSH link) and then past this in the `<repository_address>` spot.
*  `git branch`: See all available branches and see the current working branch. Default shows local branches only. Run with `git branch -a` to see local and remote branches; `-r` shows remote only.
*  `git fetch`: If you have not cloned recently, new branches may be added/deleted from the repository. Use fetch to update Git's knowledge about which branches exist
*  `git checkout branch_name`: If checking out a remote branch, do NOT include the `remote/` in front of the name. 
*  'git status': Shows which files/directories have been added or removed or changed. Also shows which files have been added to the stage to commit. Use this prior to committing.
*  `git add <filename>` or `git add <directory>`: Add an altered file or directory to the stage, such that when you commit it will include these files
*  `git commit -m "Message goes here"`: Commit files added to stage and include a commit message describing the changes made. This makes a local instantaneous snapshot of the repository
*  `git push`: Push local (committed) repository to the remote branch
*  `git pull`: Pull any changes from remote repository to local branch

