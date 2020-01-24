## Cancelled Elections

Sometimes an election is scheduled and then cancelled. Usually this is either because the election is uncontested so no poll is held, or because one of the candidates dies during the campaign period. Generally when an election is cancelled due to death of a candidate the same election is rescheduled a few weeks later. For example:

- [local.forest-of-dean.newent-taynton.2019-05-02](https://elections.democracyclub.org.uk/elections/local.forest-of-dean.newent-taynton.2019-05-02/) was cancelled and replaced by another ballot
- [local.wychavon.bretforton-and-offenham.2019-05-02](https://elections.democracyclub.org.uk/elections/local.wychavon.bretforton-and-offenham.2019-05-02/) was uncontested

When this happens, we set the cancelled flag on the election via [/admin](https://elections.democracyclub.org.uk/admin). This means its still discoverable via the front end and other services that rely on the data can surface this information.

We can also optionally:

* Mark another election object as the replacement for this election
* Associate a [metadata object](https://elections.democracyclub.org.uk/admin/elections/metadata/) with this election to provide more information


## Soft Deletes

Sometimes we've accidentally approved an election that was never scheduled and shouldn't have been created in the first place (usually due to a human data entry error). In this case, we don't want to mark it as cancelled because it was never scheduled in the first place. We want to mark it as deleted (but not actually fully delete it). This allows YNR, WCIVF, etc to pick up the deletion and propagate it.

To do this, we add a [ModerationHistory event](https://elections.democracyclub.org.uk/admin/elections/moderationhistory/) with the status 'Deleted' via /admin to any applicable elections (including ballot, group etc). ModerationHistory is an append-only log, so we can only add history events.

TODO: this [needs a better interface in /admin](https://github.com/DemocracyClub/EveryElection/issues/655), but it is a very rarely used feature so low priority.

When we do this, the deleted election is no longer discoverable via the front end, but we can use an API query to find out about deleted elections. If we ever needed to un-delete an election, we could add another history event to the log with the status 'Approved'.

Only elections with the 'Approved' status are visible to `Elections.public_objects`. See https://github.com/DemocracyClub/EveryElection/blob/cfe79ec3b8d5b9da057ff3f3b84f9ff5841e0749/every_election/apps/elections/managers.py#L52-L75