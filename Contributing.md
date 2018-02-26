# Contributing to Holoclean

## Development workflow

We use a simplified version of [GitFlow](http://nvie.com/posts/a-successful-git-branching-model/). The lifecycle of a new feature or bug fix is as follows.

1. An issue is created and a developer/reviewer pair are assigned
2. From an issue, a feature branch is created from the `develop` branch with the name `feature-*`
3. The developer works on the branch `feature-*` until they have met the requirements to submit a PR
4. A PR is submitted, and the reviewer ensures that the PR requirements are met
5. The reviewer accepts the pull request
6. Eventually, two reviewers are assigned to the `develop` branch as a whole, and then the `master` branch receives the changes from `develop`

## PR submission requirements