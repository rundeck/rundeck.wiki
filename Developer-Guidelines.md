Here are some Guidelines to follow before submitting pull requests to RunDeck. (Borrowing from [ThinkUp's Pull Request Checklist](https://github.com/ginatrapani/thinkup/wiki/Developer-Guide:-Pull-Request-Checklist)).

2. Make sure you can perform a full build and that the tests all pass. (See [[Building and Testing]])

3. Please try to add unit tests to demonstrate that your submission fixes an existing bug, or performs as intended.

1. Rebase your branch on the current state of the `development` branch. Use `git rebase development`.  This means you might have to deal with conflicts.

1. Consolidate commits so that all related file changes are within a single commit. You can [squash commits](http://www.gitready.com/advanced/2009/02/10/squashing-commits-with-rebase.html) into a single commit by doing `git rebase -i`.

2. Be descriptive in your commit messages: explain the purpose of all changes. You can modify commit messages by doing `git commit --amend` (for the previous change), or `git rebase -i` for earlier changes.

Once your branch is cleaned up, please submit the Pull request against the `development` branch.

Thanks for your help!