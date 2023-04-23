# Branch
Branch naming conventions:
- if there is an associated issue, include your initials, the number of the issue, and a description of the content in the branch name. For example, a branch associated with issue #1 would be named something like "initials-1-branch-description" . 
- if there is no associated issue for the branch, the number can be omitted from the branch name. For example, a branch not associated with an issue would be named something like "initials-branch-description" . 

# Pull Request (PR)
PR naming conventions:
- when creating a PR, if there is an associated issue, include the number of the issue and a description of the content in the PR. For example, a PR associated with issue #1 would be named something like "1-PR-description" . 

What to include in the PR:
- Summary of PR (screenshots of content if possible)
- How the PR was Tested (optional)
- Any testing steps for the PR reviewer (optional)

Linking issues to PRs:
- Include a github keyword to link an associated to the PR. For example, a PR associated with issue #1 would be linked by including the text "Closes #1" somewhere in the PR description. When the PR is marked closed, the linked issue will then also auto close. [Reference to Github keywords](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue) See PR #35 that is associated with issue #28 for example https://github.com/KristinJJ/Cranidores/pull/35