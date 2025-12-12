# Workflow

## Issues
- **Needs triage**: brand-new issues stay unlabelled and unassigned so triagers can pick them up cleanly.
- **Being triaged**: assign yourself when you start investigating or asking clarifying questions; hold off on labels until you know what it is.
- **Triaged**: once scope is clear, add the right labels (bug/feature/area/etc.). Normally remove yourself so it’s available for pickup; if you intend to own it, keep yourself assigned and carry it forward.


## Pull requests

- **To be picked up**: Brand new PRs are not assigned and have no DRI (no DRI:@somebody in the body)
- **Being worked on**: PRs are being worked on have a DRI string and are assigned (the person currently "blocking" it)
- **Ready for merge**: PRs the DRI decided after review that are ready to be merged (label:ready_for_merge, no assignee)

Each PR should have exactly one assignee while it’s in progress; brand-new and ready-for-merge PRs are unassigned.

This is the life cycle of a PR:

- Pick up a new PR (collaborators only): When collaborators pick up a PR, they add `DRI:@yourself` to the PR body to set themselves as the Direct Responsible Person; they are the steward of that PR. They also set themselves as the only assignee for that PR.
- Review the PR thoroughly, ask questions, propose changes. After review, set the OP as the assignee, and wait for them to address the requests
- Once the OP comes back with comments and changes, the DRI will once again become the assignee who will review the changes (TODO: We need a bot that will set the assignee as the DRI automatically on a commit from the OP)
- NOTE: if OP goes MIA, DRI will either close the issue, or handle the coding and ask another collaborator for review, or ask another collaborator to do the coding and act as a reviewer. In this case, the PR will need to be marked "op_mia" to clarify that OP is no longer available. If the PR is left open, the bouncing of "assignee" will continue as normal.
- Post-review loop: DRI is happy with the results: DRI adds label "ready_for_merge", deleted assignee
- Maintainers with merging rights will merge the PR; if they discover something wrong, they can take the label off and set the assignee to DRI again


If OP goes MIA, and collaborators do NOT have push permissions on the OP branch, the DRI will have to chose between:
* close that PR and create a new one referencing the closed one; 
* close that PR and give it up

## Links

# GitHub Saved Searches – knex/knex

Repository: `knex/knex`  
User: `mercmobily`

## Links for specific users

* Open issues assigned to `__YOU__`:

`https://github.com/knex/knex/issues?q=is%3Aissue+is%3Aopen+assignee%3A__YOU__`

* Pull request where `__YOU__` is blocking

`https://github.com/knex/knex/pulls?q=is%3Aopen+assignee%3A__YOU__`

* PRs where `__YOU__` is DRI: 

`https://github.com/knex/knex/pulls?q=is%3Apr+is%3Aopen+%22DRI%3A%40__YOU__`

<!--
* PRs where `__YOU__` is DRI **and it’s their turn**: 

`https://github.com/knex/knex/pulls?q=is%3Apr+is%3Aopen+%22DRI%3A%40mercmobily%22+assignee%3A__YOU__`

* PRs where `__YOU__` is DRI but waiting:

`https://github.com/knex/knex/pulls?q=is%3Apr+is%3Aopen+%22DRI%3A%40mercmobily%22+-assignee%3A__YOU__`

-->

## Issues

* [Open issues not being worked on](https://github.com/knex/knex/issues?q=is%3Aissue+is%3Aopen+no%3Aassignee) (no assignee)
* [Open issues that *are* being worked on](https://github.com/knex/knex/issues?q=is%3Aissue+is%3Aopen+assignee%3A*) (assigned) 
* [Open issues untriaged (NO labels attached)](https://github.com/knex/knex/issues?q=is%3Aissue+is%3Aopen+no%3Alabel
) (assigned) 

## Pull requests

* [Open PRs with **no DRI**](https://github.com/knex/knex/pulls?q=is%3Apr+is%3Aopen+in%3Abody+NOT+%22DRI%3A%40%22+) (completely unowned): 
* [Any open PR with a DRI](https://github.com/knex/knex/pulls?q=is%3Apr+is%3Aopen+%22DRI%3A%40%22)
* [PRs with a DRI but no assignee](https://github.com/knex/knex/pulls?q=is%3Apr+is%3Aopen+%22DRI%3A%40%22+no%3Aassignee) (error!)