### Admin Console
Solr comes with a robust admin console that provides a lot of useful functionality.
To access the console, port-forward one of the Solr pods on port 8983:
```
kubectl port-forward zmc-solr-0 8983:8983
```

Then the console will be available on `http://localhost:8983/solr/`.

The first thing the console is useful for is getting a visual overview of the cluster state, under Cloud → Graph.
This will immediately call out replicas that are down or recovering. If there is a search or indexing outage, this is the first place to look. Note that the node names make it clear which `zmc-solr` pod they are hosted on.

The admin console also provides a UI for running some (but not all) admin operations on collections:
* Create / delete collection
* Create / delete alias
* Add / delete a shard replica

Unfortunately, the admin console does not provide the ability to split shards or relocate replicas.

Additionally, the console provides a detailed low-level view into each of the Solr cores hosted on the solr node that resides on the pod that is serving the console. This includes cache utilization, number of docs, memory utilization, and many more.

### Collections API
An alternative to using the admin console is to use Solr’s powerful [Collections API](https://lucene.apache.org/solr/guide/7_5/collections-api.html).
All of the commands in the collections API are simple `GET` requests to `{solr-host}:8983/solr/admin/collections`, and can be run either synchronously or asynchronously.
For example, the `CLUSTERSTATUS` command returns a summary of the the state of all collections:
`kubectl exec zmc-solr-0 -- curl "localhost:8983/solr/admin/collections?action=CLUSTERSTATUS”`

### Adding nodes
At some point, it may become necessary to add more nodes to the Solr cluster. For example, if each shard in the `mailbox_index_data needs` to be split, it’s best to host them on fresh nodes.
Luckily, adding new nodes is as simple as scaling up the `zmc-solr` StatefulSet. When the new pods come up, they will automatically register themselves with ZooKeeper as Solr nodes, visible in the live_nodes section of the `CLUSTERSTATUS` response.

### Manual Shard Splitting
Inevitably, it will become necessary to execute a shard split operation, either due to a performance decrease or excessive resource utilization. When this happens, it’s likely that all shards of the collection will need to be split, since they tend to be roughly the same size.

The shard splitting process has zero downtime, and has the following steps:
1. New sub-shards are created in a “construction” state
2. The shard leader begins forwarding updates to the sub-shards, which are buffered
3. The shard index is split, and replicated to the sub-shards accordingly
4. The buffered updates are applied to the sub-shards
5. Replicas for the new sub-shards are created
6. The sub-shards are marked `active`, while original becomes `inactive`


A few notes on this process:
* The newly-created shards will inherit the original shard’s name, with a numerical suffix. For example, `shard1` would be split into `shard1_0` and `shard1_1`.
* Once the process is complete, the original shard remains on the system and must be cleaned up manually. Its `inactive` state simply means it no longer does anything.
* If an error is encountered, the shard split process will be retried.
* Sub-shard leaders will be on the same nodes as the original shard leader, while replicas will be placed on other nodes. This may work, or it may be worthwhile to move the replicas around to less-utilized nodes.

All that being said, the process to manually split `shard1` of `mailbox_index_data` is as follows:

First, [split](https://lucene.apache.org/solr/guide/7_5/collections-api.html#splitshard) the shard:
```
curl "localhost:8983/solr/admin/collections?action=SPLITSHARD&collection=mailbox_index_data&shard=shard1”
```

Then, [delete](https://lucene.apache.org/solr/guide/7_5/collections-api.html#deleteshard) the inactive original shard:
```
curl localhost:8983/solr/admin/collections?action=DELETESHARD&collection=mailbox_index_data&shard=shard1"
```

Lastly, if necessary, [move](https://lucene.apache.org/solr/guide/7_5/collections-api.html#movereplica) the newly-created replicas to more appropriate nodes. The replica names and node names can be found either in the admin console or gotten via the CLUSTERSTATUS command:
```
curl "localhost:8983/solr/admin/collections?action=MOVEREPLICA&collection=mailbox_index_data&shard=shard1_0&replica={replica_name}&sourceNode={source_node}&targetNode={target_node}"
```