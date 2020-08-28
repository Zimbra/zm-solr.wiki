Several tools have been developed to help identify or fix problems with the Solr cluster.

### Solr Test Cluster
We have the ability to deploy a Solr test cluster in the same kubernetes cluster (but different namespace) as an existing Solr deployment. This is very useful for debugging performance issues in large indexes, testing configuration changes, or experimenting with irreversible topology changes (such as shard splitting). This has been used in the past to identify performance and stability issues in long-running QA clusters with index sizes in the hundreds of gigabytes.

Setting up the cluster is done with make commands from the zm-kubernetes repo:
* `make solr-test-cluster-create-ns`: creates test cluster namespace
* `make solr-test-cluster-delete-ns`: deletes test cluster namespace
* `make solr-test-cluster-init`: renders solr/zk k8s manifests
* `make solr-test-cluster-clean`: deletes solr/zk k8s manifests
* `make solr-test-cluster-up`: creates solr test cluster
* `make solr-test-cluster-down`: deletes solr test cluster

See https://github.com/ZimbraOS/zm-kubernetes/pull/194 for more details on setting up a test cluster.

Once a test cluster is set up, there are two ways to add data to it:
1. Clone one or more existing shards
2. Capture indexing operations and replay them

Both of these are controlled with the `zm-kubernetes/bin/solr_test_cluster.py` CLI utility.

#### Shard Cloning
A test cluster can copy one or more shards from an existing Solr deployment into itself, using Solr’s replication mechanism. Since cloning a shard can take quite a long time (upwards of several hours), the python script is stateful and can track replication progress.

The command `python3 bin/solr_test_cluster.py --populate` begins the process of replicating shards from the source collection (`mailbox_index_data` by default) to the equivalent collection in the test cluster.
If the number of shards in the two collections is the same, all the shards will be replicated. However if the collection in the test cluster has fewer shards (which is possible, since the replication factor is driven by k8s configuration), the user will be prompted to select which of the source shards should be replicated. This is useful when we don’t need the entire logical index to be replicated, but just one large shard.

See https://github.com/ZimbraOS/zm-kubernetes/pull/195 for more details on this functionality.

#### Request logging
The second way to inject data into the cluster is to enable request logging on the source cluster and then replay those updates in the test cluster. This is useful when certain types of update operations result in bugs or slow performance, and we want to replicate them exactly in a controlled environment.
When request logging is enabled, a separate JSON-formatted log file is created on each solr pod that contains information about the update operations performed there. These update logs can then be replayed on a test cluster in exactly the same order, with the same timing, using the tools provided in the https://github.com/ZimbraOS/zm-solr-testing repo.
The time delay between subsequent requests can be scaled up or down, in case the issue lies with the request rate. More advanced functionality is also available, such as manually controlling the update operations and taking thread dumps to identify bottlenecks.

See https://github.com/ZimbraOS/zm-kubernetes/pull/223 and https://github.com/ZimbraOS/zm-solr-testing/wiki/Instructions for more details on this functionality.

### Cluster State Repair
There is a pernicious type of error (rarely encountered), in which one or more shards end up without a leader. The exact cause of this error is still unknown, but may have to do with the timing of Solr pod restarts during a leader election process (or some other topology change).
When this happens, the affected shard goes into a “down” state and the following error is seen in the solr logs:
```
No registered leader was found after waiting for 1000ms
```

To address this, there is a script called `solr_collection_repair.py` in the `zm-kubernetes/bin` directory that can sometimes solve this problem.
To use the script, two things need to happen:
The `kazoo` python library needs to be installed (for interfacing with ZooKeeper)
One of the zookeeper pods must be accessible. The easiest way is to do `kubectl port-forward zmc-zookeeper-0 2181:2181`, which makes it available on localhost:2181.

Then, run:
```
python3 bin/solr_collection_repair.py -c <collection name>.
```

If everything is OK, then the script exits with an OK message. However, if the specified collection is experiencing this issue, the script will propose a list of repair steps that may solve the problem. Once approved, the steps will be executed.

At a high level, the repair steps “kickstart” a leader election by clearing out some zookeeper state that prevents this from happening automatically. Sometimes resolve the problem immediately; however it’s usually necessary to recycle the `zmc-solr` pods that host the follower shards.
Note that, depending on how far behind a follower shard is behind the leader, it may trigger a full re-synchronization of all index data. On large clusters, this can take a long time, which will result in the follower replicas being in `recovering` state for a while. This is OK - as long as the leader is running, search functionality should be restored.

Currently, this script can only resolve this one type of error, but it provides a framework to potentially identify and resolve other Solr topology-related issues in the future.
