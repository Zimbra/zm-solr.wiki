This page gives a brief overview of how Solr works, without going into Zimbra's implementation. It is recommended for anybody working on Zimbra's search system.

Solr is a search engine built on top of Apache Lucene. Technically, “Solr” refers to a standalone server while “SolrCloud” refers to a distributed cluster of Solr servers, coordinated by Zookeeper, that supports features like sharding and replication. Zimbra Cloud uses a SolrCloud cluster, so this wiki will use the term “Solr” for brevity.

### Terminology
* **Node**: a JVM instance running a single Solr server
* **Core**: a search index that is hosted on a Solr node. Maps to an underlying Lucene index. Multiple cores can exist in a single node.
* **Collection**: a logical index that can span multiple nodes and cores
* **Shard**: a logical part of a collection, handling some subset of its documents
* **Replica**: a core hosting a copy of data for a shard
* **Leader**: a shard replica that accepts write requests and handles replication (among other things); elected via ZooKeeper

### Basic Concepts
#### Documents
Solr indexes _documents_, which are collections of _fields_. Data in a field gets converted into _tokens_ that get indexed in an inverted index.

#### Indexing / Query Pipeline
A crucial component of Solr (and more generally, Lucene), is the _analysis chain_. This is a set of transformations that data in a document field goes through to transform it into a list of tokens that are actually stored in the index. There are three steps to this chain:
1. _character-level filtering_: modifying the input at a character level (generally modifying or dropping characters). Handled by `CharFilter` classes.
2. _tokenization_: splitting a character sequence into a list of tokens. Handled by `Tokenizer`classes.
3. _token filtering_: modifying a token stream in some way. Handled by `TokenFilter` classes.

A similar analysis pipeline is applied at query time, to transform a search query string into tokens to be matched in the index. An analysis chain can have zero or more CharFilters, exactly one Tokenizer, and zero or more TokenFilters.

The index and query-time chains can be the same, but they don’t have to be. There are several places in our schema where the query-time analysis chain is slightly different.

### Commits
A crucial part of configuring Solr is determining which commit policy to use. There are two types of commits:
* _Hard commits_ persist data to the on-disk index, ensuring data durability
* _Soft commits_ make the data visible to searches, without actually writing to disk

Commits can be triggered by time constraints (commit even N seconds), batched (commit every N documents), or both. Manual commits are also possible, but generally not used in production. Uncommitted documents will not be visible in queries.

### Configuration
There are several configuration components used by Solr.

#### Solr.xml
This contains node-level configuration, and manages things like timeouts for zookeeper and inter-shard communication. There is rarely a need to alter this. A full list of what can be configure here can be found at https://lucene.apache.org/solr/guide/7_5/format-of-solr-xml.html.

#### Schema
Solr can be run in a “schemaless” mode, or conform to an XML-defined schema. The schema file is either called `schema.xml`, or `managed_schema` (in managed-schema mode, the schema can be configured via the schema API

#### Fields
Fields in the schema specify the following:
* The name of the field
* What field type to use (see below)
* Whether the field should be indexed, stored, or use [doc values](https://lucene.apache.org/solr/guide/6_6/docvalues.html) (doc values are an "uninverted" data structure for easy field value access)

There are three types of field directives:
* `<field>` defines a “standard” field
* `<copyField>` copies incoming data from one field to another, allowing for the same data to be stored in different forms
* `<dynamicField>` offers more flexibility by defining a field pattern (such as `myfield_*`)

#### Field Types
Each field must define a _field type_. A field type encapsulates the following:
* The underlying data type (text, int, etc)
* What index-time and query-time analyzer chain should be used to convert the field data to tokens

Solr provides many default field types out of the box, but it’s common to provide custom field type definitions.

### SolrConfig
Collection-level configuration is managed in a file called `solrconfig.xml`. It enables configuration for a wide variety of components, such as:
* Commit policy
* Cache configuration
* Low-level lucene configuration (merge policy, etc)
* Request handlers, search components, query parsers
* Java classpath available to the JVM

Any custom plugins or components are registered in this file.

#### Configsets
A configset is a named set of configuration files. Collections reference a configset when they are created.
A configset contains:
* schema file (schema.xml or managed-schema)
* solrconfig.xml
* any additional files needed by the schema or config (one example is a list of stopwords)

Configsets are stored in ZooKeeper, so that all nodes in the cluster have access to them.

### Replication Strategy
Solr uses master-slave replication. Each shard has a leader replica that is chosen with an election process (the details of which are not very important here). Updates go to the shard leader, which distributes them to all followers. Queries can go to any replica.

Even though leader replicas are responsible for handling update requests, they can actually be sent to any replica, which will forward them to the correct location if necessary.

### Document Routing
Solr provides two ways to route documents to shards in a collection:
1. With `compositeId` routing, if a document ID of the form `prefix!rest-of-id`, all documents with the same `prefix` will be hashed to the same shard. This is the default routing strategy.
2. With `implicit` routing, every update request needs to include a special field that contains the name of the destination shard.

Each of these mechanisms comes with a different approach to scalability. With `compositeId` routing, scaling an existing collection involves _shard splitting_, while `implicit` routing enables directly adding new shards. In general, `compositeId` is preferred when you don't need fine-grained control of which shards documents end up on, but you _do_ need to ensure document co-location.

#### Query-time routing
By default, a query to a Solr collection will be broadcast to all shards and the results merged. However, if we only want results from one shard, the `route` query parameter can be used to only search the specified shard (by routing prefix for compositeId, by shard name in implicit routing).

The upshot is that, with a multi-tenancy system (in Zimbra's case, tenant=account), combining `compositeId` routing with a query-time `route` parameter can be ensure that only one Solr core needs to be searched to get all documents for a given tenant, regardless of how many shards the collection has.

More information on document routing can be found [here](https://lucene.apache.org/solr/guide/7_5/shards-and-indexing-data-in-solrcloud.html#document-routing).

### Zookeeper
Apache Zookeeper is used as a cluster coordination system for Solr. It stores shard metadata, facilitates leader elections, among other cluster management-related tasks. For high availability, Zookeeper should also be run as a cluster to avoid a single point of failure.
