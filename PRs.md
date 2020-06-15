# Creation
The name should contain:
* jira ticket
* a short and clear description:
  * the Jira title if it makes sense from a development point of view
  * otherwise a short description of the work to be done
* PR should be flagged WIP if it’s not completed - this is for reviewer to be aware it might change. If it's very early stages the author might decide to not add any reviewer yet.

Example:
```
[WIP] TCKT-379 Initial implementation of the main screen
```

As for the content, our PR should always contain:
* required changes
* all required unit tests
* public classes should be documented - especially if it's an SDK


# Maintenance
No change of history allowed (squash or rebase) once the branch has been pushed to remote, reviewing a work in progress PR with changing commits can become a bit of a nightmare.


# Review

Other tips:
* controversial points could be discussed in a chat or in a quick call to resolve the issue quicker
* a notification for new PRs or update could be added to the chat channel if the team find it useful, if it's disrupting for the team then another solution should be considered.

## Review timing
Reviewing PRs as soon as they are available might be great for progressing quickly toward their merge, but for the devs to be always checking a new PR or an update could be very disruptive. My suggestion would be to review PRs twice a day, first thing in the morning and just after lunch - or some similar approach.
Of course

Please note: teams working across a wide time-zone difference might need different approaches to ensure a quick review: if I leave a comment on a PR whose author lives at 6+ hours difference we could easily end up in a situation where each reply takes a full day.

# PR Merge
At the time of merging we should ensure that:
* the PR branch should be deleted
* any PR pointing to this PR should be retargeted accordingly 