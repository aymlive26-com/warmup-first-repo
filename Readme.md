Git basics:

Staging – Preparing a snapshot of changes you want to save.
You git add files to the staging area before committing them.

Commit – Saving a permanent snapshot of the staged changes to
your local repository, with a unique ID and message describing what changed.

Push – Uploading your local commits to a remote repository, 
making them available to others.

Pull – Downloading new commits from a remote repository and merging 
them into your local branch (essentially fetch + merge).

Merge – Combining changes from different branches (or from a remote)
into one branch, resolving conflicts if needed.

branching:

Main- The primary branch. Every commit on main is supposed to be deployable.
In most professional envs, it is often protected.

dev- the integration branch for ongoing work. Features are merged here first
for testing before being promoted to main

feature/*- temp branches for developing single features. branched off dev; 
and worked on in isolation, then merged back, and deleted. 

what git solves in collaborative dev envs:

version control is incredibly important when multiple devs are collaborating
on a project:

- multiple people editing the same file can merge their work without conflicts
- everyone can work in parallel with ther oen copy and then merge later, 
without having to wait for checkouts.
- every change is documented and reversible, so if anything breaks, you can
fix it wit ease
- branches like feature help you exprirement while isolating what you do with
others

Git enables safe, parallel, traceable, and flexible collaboration without a 
single point of failure or bottleneck
