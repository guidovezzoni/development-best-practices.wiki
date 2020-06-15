# Branch creation
Branches name should follow the gitflow approach - for clarity reasons and be grouped in folders like:
* /features
* /bug
* /hotfix
* /release 
* etc

Also the name should contain:
* jira ticket
* a short and clear description:
  * the Jira title if it makes sense from a development point of view
  * otherwise a short description of the work to be done

Example:
```
/feature/TCKT-379-initial-implementation-main-screen
```

## Other notes
* if the codebase is spread across multiple repos and the same work involve changes across more than one repo, then the branch name should be the same for all repos so it's easy to identify when a piece of work affects multiple repos

# Branch maintenance
No change of history allowed (squash or rebase) once the branch has been pushed to remote, reviewing a work in progress PR with changing commits can become a bit of a nightmare.