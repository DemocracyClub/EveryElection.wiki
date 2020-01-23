Every Election may run across multiple databases in production using postgres replication.

The process for adding/removing capacity is documented in https://github.com/DemocracyClub/ee_deploy#databases

As well as giving us extra capacity, this gives some extra resilience. With replicas, we can scale up the master or run a heavy maintenance task and still serve API reads off the replicas while we do it.

TODO: [Create a playbook for adding/removing DB replicas](https://github.com/DemocracyClub/ee_deploy/issues/32)