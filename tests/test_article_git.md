# Understanding Git Branching

Git branching is one of the most powerful features of Git, allowing developers to diverge from the main line of development and continue work independently. When you create a branch, Git doesn't copy all the files—it simply creates a new pointer to a specific commit.

## How Branches Work

A branch in Git is essentially a lightweight movable pointer to one of the commits. The default branch name in Git is "main" (previously "master"). When you make a new commit, the current branch pointer moves forward to the new commit. Each branch tracks its own history, but they share the same underlying commit objects until they diverge.

Creating a branch is fast because Git only creates a new pointer—no file copying is involved. This is fundamentally different from centralized version control systems where branching requires copying the entire codebase.

## Merging Branches

Merging combines the changes from one branch into another. There are two main types of merges:

A fast-forward merge happens when the target branch has no new commits since the source branch was created. Git simply moves the target branch pointer forward to the latest commit. This produces a linear history with no merge commit.

A three-way merge occurs when both branches have diverged—each has commits the other doesn't have. Git creates a new merge commit that has two parent commits, joining the two histories. The merge commit itself captures the fact that two lines of development were combined.

## Merge Conflicts

When the same lines of code are modified differently in two branches, Git cannot automatically merge them. This results in a merge conflict. Git pauses the merge and marks the conflicting sections in the file with conflict markers (<<<<<<<, =======, >>>>>>>). The developer must manually resolve the conflict by choosing which version to keep, or by writing a new combined version.

Conflicts only occur when the same lines are changed differently. If different files or different parts of the same file are modified, Git can merge automatically without conflict.

## Rebasing vs Merging

Rebasing is an alternative to merging that replays your commits on top of another branch. Instead of creating a merge commit, rebasing rewrites the commit history to appear as if the changes were made sequentially. This produces a cleaner, linear project history.

However, rebasing rewrites commit history. You should never rebase commits that have been pushed to a shared remote branch, because it will cause problems for other developers who have based work on those commits. The golden rule: rebase locally, merge publicly.
