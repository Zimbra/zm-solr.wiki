This article covers the details of Zimbra's SolrCloud architecture and deployment.

### Cluster Architecture

#### Shared Index
In classic Zimbra, each mailbox had its own isolated search index. This was possible because the mailbox code interfaced directly with the Lucene library, which stores its index data structures on disk.

In contrast, Zimbra Cloud uses a shared index architecture, meaning that data for all accounts is indexed in one place. Each document includes an “acct_id” field that stores the account’s ID. This field is included as a filter on each query to restrict the search to the target account.

Crucially, we make use of `compositeId` routing (described [here](https://github.com/Zimbra/zm-solr/wiki/Solr-Overview#document-routing)) at both index time and query time. By using the account ID as the routing key, two things are ensured:
1. All documents for a given account are co-located on the same shard
2. Search queries only need to search one shard to fetch an account’s data

Since there is never a need to search across multiple shards, the collections can theoretically grow arbitrarily large, as long as each shard does not get too big. When a shard grows too large, it can be split into smaller shards.

#### Index Types
Index data is currently split across two collections:
* `mailbox_index_data` indexes all MailItems except for contacts
* `contact_index_data` indexes only contacts

This was done to improve autocomplete performance. Since autocomplete queries are the most common index-bound searches, and they only target contacts, it made sense to split them out into their own collection.

#### Collection Aliases
The following [aliases](https://lucene.apache.org/solr/guide/7_5/collections-api.html#createalias) are configured:
* `mailbox_index` → `mailbox_index_data`
* `contact_index` → `contact_index_data`
* `contact_index_read` → `contact_index_data`

The mailbox client only references collections by their alias. Since aliases can be changed at runtime, this gives us the option of changing the actual Solr collection that an alias points to, should the need arise.
The reason for two aliases pointing to `contact_index_data` has to do with the upgrade steps needed for adding a dedicated contact index to an existing system. Specifically, it allows for a read/write split of contact data until a re-index of all contacts has taken place. While this is no longer relevant (since all Zimbra Cloud deployments have already been upgraded, or were created after the addition of the contact index), this approach may be useful in the future if we choose to split out other `MailItem` types into their own collections.

### Configsets
There are two configsets defined in the zm-solr repo, though only one of them is currently used.

#### “zimbra” configset
Both the `contact_index_data` and `maibox_index_data` collections use the `zimbra` configset. It includes the schema (under `conf/managed-schema`), `solrconfig.xml`, and several additional files such as stopwords list and japanese kana mappings.

#### “events” configset
The `events` configset provides configuration for a Solr event store introduced several years ago. It was added to power data-driven functionality like contact affinity and behavior-based email classification, but the event system is currently disabled and it is unclear if it would work in Zimbra Cloud as-is. If the need for this functionality arises, this configset can be a good starting point.

### Commit policy
As of this writing, Zimbra’s default commit configuration is as follows:
* Soft commit every 5 seconds
* Hard commit every 15 seconds, or 1000 docs.

All of these parameters are configurable via kubernetes configuration by injecting them as environment variables in `zmc-solr.yml`. They are then substituted into `solrconfig.xml`.

### Zimbra Schema
The schema defined in `conf/configsets/zimbra/conf/managed-schema` is very similar to the Lucene field definitions in classic zimbra. For example, this is the field that indexes message contents:
```
<field name="l.content" type="zmtext" indexed="true" stored="false" multiValued="true"/>
And this is the corresponding zmtext field type definition:
<fieldType name="zmtext" class="solr.TextField" positionIncrementGap="100" autoGeneratePhraseQueries="true" omitNorms="true">
  <analyzer>
    <charFilter class="solr.MappingCharFilterFactory" mapping="mapping-halfwidth-kana-voiced.txt"/>
    <charFilter class="com.zimbra.solr.ZimbraCharFilterFactory"/>
    <tokenizer class="com.zimbra.solr.ZimbraStandardTokenizerFactory"/>
    <filter class="solr.ManagedStopFilterFactory" managed="zimbra"/>
    <filter class="com.zimbra.solr.ZimbraClassicTokenFilterFactory"/>
  </analyzer>
</fieldType>
```

For comparison, this is the field definition in the `LuceneFields` class in classic Zimbra:
```
IndexField.CONTENT(L_CONTENT, Field.Store.NO, Field.Index.ANALYZED)
```
The analysis chain in classic Zimbra is programmatically defined elsewhere in the code, but it maps neatly to the XML definition in the Solr schema.

### Custom Plugins
We deploy several custom Solr components that provide zimbra-specific functionality.

#### Custom Analyzers
Several analysis chain components have been custom-built for tokenizing Zimbra documents. This is nothing new - their logic has been lifted directly from classic Zimbra, where they were implemented directly in the mailbox code, though some of them have been slightly modified.

They are all located in the `com.zimbra.solr` package.

#### WildcardQueryParser
This is a custom query parser that allows for complex multi-phrase wildcard queries. On the mailbox side, this is handled by the `ZimbraWildcardQuery` class, which uses Solr’s [local params syntax](https://lucene.apache.org/solr/guide/7_5/local-parameters-in-queries.html) to route wildcard clauses to this parser.

#### ZimbraItemIdPostFilter
This filter uses a lesser-known functionality of Solr called “post-filtering” to enable efficient filtering of results by item IDs.
In very large indexes, filtering by a set of values in a field (in this case, `l.mbox_blob_id`) is CPU and memory-intensive due to how Solr filters work internally. PostFilters are a different type of filter that iterate over the result set one-by-one and apply some boolean check. This turns out to be a much more efficient approach than a standard `fq` clause for Zimbra’s query patterns.

`ZimbraItemIdPostFilter` gets passed a list of `MailItem` IDs to filter on, and checks each result from the top-level query to see if its value of the `l.mbox_blob_id` field is contained in this list.

See https://github.com/ZimbraOS/zm-solr/pull/8 for a more in-depth explanation of why standard filter clauses become a bottleneck for this type of filter.

#### Adding new components
New Solr components (such as custom tokenizers) are compiled into `solrplugins.jar` using “ant jar”.
They can then be referenced in either `managed-schema` or `solrconfig.xml` by their fully-qualified class name, wherever a component definition calls for a class. For example:
```
<tokenizer class="com.zimbra.solr.ZimbraAddressTokenizerFactory"/>
```
As long as `solrplugins.jar` is on Solr’s classpath, this will work. 

### Performance Considerations
#### Caching
Tuning Solr’s cache configuration is crucial to a high performance system. The important thing to know is that caches are flushed after every commit. Since we autocommit every 5 seconds, we don’t get a huge performance gain from the various caches.
However, it’s actually possible for cache configuration to harm performance. Specifically, Solr provides _cache autowarming_ functionality that rebuilds caches after every commit in anticipation of common usage patterns. With very large indexes like ours, this can end up thrashing memory and using up tons of CPU cycles. So it’s highly recommended that all cache autowarming is turned off.

#### N-gram token indexing
A downside of using a shared index architecture is that prefix queries of the form `foo*` can be very slow and CPU-intensive on a shard with millions of documents, if the prefix consists of only a few characters. To get around this, we introduced _n-gram indexing_, which improves prefix query performance at the cost of a larger index size.
This is done with the [EdgeNgramFilterFactory](https://lucene.apache.org/solr/guide/7_5/filter-descriptions.html#edge-n-gram-filter) tokenizer, which emits substring tokens up to some configured length (6 in our case)
For example, given a token `zimbra`, we also index tokens `z`, `zi`, `zim`, `zimb` and `zimbr`. A query for `zim*` will then be compiled to a regular term query `zim` against this n-gram tokenized field. Prefix queries longer than 6 characters are treated as regular prefix queries, but at that point the performance is good even on very large indexes.

Only fields used for contact queries are indexed this way, since the most common use of prefix queries is autocomplete requests. These fields are created via a copyField directive:
```
<copyField source="to" dest="to_ngrams"/>
```
### Configuration Parameters
`zmc-solr.yml` in zm-kubernetes exposes a number of configuration parameters, governing:
* commit policy
* replication factor
* number of shards per collection
* cache sizing
* default stopwords list
* schema / config versions

