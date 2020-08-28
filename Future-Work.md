This section outlines recommended future improvements to our Solr deployment and related components.

### Shard Splitting
As mentioned in [this article](https://github.com/Zimbra/zm-solr/wiki/Administering-SolrCloud), horizontal scalability over time can be achieved with shard splitting. Unfortunately, we do not currently have any utilities or tooling that would make this more user-friendly. Ideally, we should implement a utility that can trigger a shard split, monitor its progress, and clean up inactive parent shards.

A related issue is knowing when a shard split should occur. Once Prometheus monitoring of Solr is in place, it should be easy to identify when the number of documents on a shard is getting too large (it’s not recommended for a shard to have more than several hundred million documents), or if the shard performance is dropping.

### Multiple Collection Support
With the current shared-index infrastructure, there is only a single Solr collection per index “type”: `mailbox_index_data` and `contact_index_data`. However, it may be more beneficial to have a fixed number of these collections instead. This is an approach commonly used in high-cardinality multi-tenancy systems, and it allows for more flexibility.

In fact, the mailbox code already has support for this kind of deployment, using the LC keys
`zimbra_index_num_collections` and `zimbra_contact_index_num_collections`. These are currently set to 1, but if set to some larger value, accounts would be routed to one of these collections, now named `mailbox_index_data_1`, `mailbox_index_data_2`, etc.
Unfortunately, the `zmc-solr` deployment itself does not support this kind of topology. Two areas where support for this would need to be implemented:
1. The collection / alias creation logic in `zm-docker/solr/configure.sh` would need to create multiple collections of each type
2. The schema / config update system in `schema_utils.py` would need to support upgrading multiple collections

One possible use case for this kind of topology is a different approach to scalability. The idea is that each collection would have an upper limit on how many accounts it should host, and a new collection can be provisioned when this limit is reached. At creation time, accounts would be assigned to this new collection for indexing. This way, if an influx of new accounts is expected, a new collection of each type could be provisioned, and the new accounts would be indexed there.
This could reduce the risk of existing shards experiencing a sudden increase in load caused by a batch of new accounts beginning to index data. This can of course be mitigated by further shard splits, but using multiple collections may provide a more streamlined solution to the problem. Of course, shard splitting would still be used on “old” collections as accounts indexed there add more and more documents.

### Simplified schema updates
The Solr schema / config update system described [here](https://github.com/Zimbra/zm-solr/wiki/Schema-and--Config-Upgrades) could be simplified. Specifically, it’s not great that the entire change history file is mounted to each `zmc-solr` pod - it results in huge manifests, and only the latest change would ever be needed (except for some unforeseen edge cases).

Ideally, only the latest schema/config change would be mounted as a standalone configmap entry.
On a related note, the `schema_utils.py` script should probably be included as part of the docker image instead of being mounted as configuration. This script is not likely to change very often, and it results in a very bloated `zmc-solr.yml` manifest.

### Improved build process
The `zmc-solr` image [build process](https://github.com/Zimbra/zm-solr/wiki/Building-Docker-Image) should be improved. Having to build a tarball with the contents of the `zm-solr` repo, manually push it to S3, and update the solr Dockerfile to reference the new snapshot is an overly manual and error-prone process.

### Solr 8
We are currently deploying Solr 7.5, but it is worth investigating whether upgrading to the latest version (8.6 as of this writing) is worthwhile. Two features in the 8.x release are of interest:
1. HTTP/2 support for improved performance
2. A [package management system](https://lucene.apache.org/solr/guide/8_6/package-manager.html) that may make it possible to deploy custom components without creating a new `zmc-solr` image. This, in turn, can simplify the zmc-solr build process.

### Global Reindexing
While this is more a mailbox / infrastructure change, it is worth mentioning here.
Currently, there is no way to reindex all data on the system, except for kicking off a `ReIndexRequest` for every account. There are several scenarios where a full reindex is needed:
1. Every schema update should ideally be followed by a re-index to ensure that the change is actually applied to previously-indexed documents. Whether this is truly necessary depends on the nature of the change, but generally it is needed.
2. If Solr experiences an outage for an extended amount of time, it will miss updates from messages added in that time period. A reindex would ensure that everything is indexed.
3. A Solr major version upgrade (to 8.x in our case) would likely require a reindex.

Since a full reindex is a long-running operation consisting of many sub-tasks (reindexing an account), it could be implemented using a stateful task queue. This system should have some status-tracking mechanism, to make it possible to view the progress on the reindex.
