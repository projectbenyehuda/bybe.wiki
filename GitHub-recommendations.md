I propose to use following conventions while working with Git:
1. We use standard git approach, when direct commits to master are prohibited (with rare exceptions) and all changes should be made in a separate branch and pass PR stage. Ensure all CI checks passes before merging it into master.


>#### Rationale
>Such approach prevents accidental pushes of breaking changes. PR will run CI checks and ensures nothing is broken before merging it to master.

2. While merging PR into a base branch prefer `Squash and merge` approach.

>#### Rationale
>Quite often PR contains one-two major commits with main logic changes and several, sometimes dozens of smaller commits fixing bugs, code review fixes, test enhancements etc. Having all this smaller commits in the master branch will create an additional noise, makes rebasing more complex and will make it harder to investigate file changes history in future (e.g. if we need to find source of some bug, etc). `Squash and merge` approach will create a single commit instead.

3. When you need to merge changes from one branch into another PR branch (e.g. adopting changes from `master` into a feature branch) prefer `Rebase` over `Merge Commit` approach.

>#### Rationale
>Such approach simplify commits tree and makes future merges easier.

4. Single PR should address single issue. Rare exception are `feature branches` when we have a separate branch where we develop large pieces of functionality (e.g. lexicon branch which existed for years). In a case of feature branches  avoid making there changes not directly related to feature being developed there (e.g. I believe it was better to make TOC changes in the `master` branch or maybe in the separate feature branch instead of doing it in `lexicon`.)

>#### Rationale
>Having several features developed in a single branch increases number of conflicts during merge and makes it impossible to merge one feature into master without another.