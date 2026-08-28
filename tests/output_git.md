# Test 1: Technical Article (Git Branching)

**Source file:** tests/test_article_git.md
**Source:** Understanding Git Branching · ~400 words

---

## Card 1: Branches Are Lightweight Pointers

**核心知识:** A Git branch is a movable pointer to a specific commit, not a copy of the codebase.

**简明解释:** Creating a branch is fast because Git only creates a new pointer—no files are copied. Each branch tracks its own history but shares the same underlying commit objects until the branches diverge. This is fundamentally different from centralized VCS where branching duplicates the entire codebase.

**自测:** What does Git do when you create a branch—copy files or create a pointer?

## Card 2: Fast-Forward vs Three-Way Merge

**核心知识:** A fast-forward merge simply moves the pointer forward when the target has no new commits; a three-way merge creates a new commit with two parents when both branches have diverged.

**简明解释:** If only one branch moved ahead, Git just slides the pointer forward, giving a linear history with no merge commit. If both branches advanced independently, Git creates a merge commit with two parent commits to join the two histories.

**自测:** When does Git perform a fast-forward merge versus a three-way merge?

## Card 3: Merge Conflicts Occur on Overlapping Lines

**核心知识:** Merge conflicts happen only when the same lines of code are modified differently in two branches; different files or different regions of the same file merge automatically.

**简明解释:** Git pauses the merge and inserts conflict markers (<<<<<<<, =======, >>>>>>>) at the conflicting lines. The developer must manually choose or combine the versions. If the changes touch different parts, Git resolves them without intervention.

**例子:** Two branches both modify line 42 of app.py with different code—Git cannot decide which to keep, so it marks a conflict for manual resolution.

## Card 4: Rebasing Produces Linear History

**核心知识:** Rebasing replays your commits on top of another branch, rewriting history to look sequential instead of creating a merge commit.

**简明解释:** Instead of joining two histories with a merge commit, rebasing takes your divergent commits and re-applies them after the target branch's latest commit. The result is a clean, linear project history with no merge commits.

**自测:** What does rebasing do to commit history that merging does not?

## Card 5: The Golden Rule of Rebasing

**核心知识:** Never rebase commits that have been pushed to a shared remote branch—rebase locally, merge publicly.

**简明解释:** Rebasing rewrites commit history. If you rebase commits others have already built on, their work will break because the commit hashes have changed. Keep rebasing for your local, unshared work; use merging when changes are already public.

**自测:** Why is it dangerous to rebase commits that others have already pulled?

5 cards.
