As bugs are fixed and new features are implemented, it is inevitable that the Solr schema and configuration will need to be updated (in fact, this has already happened several times).

To this end, we have a framework that allows for incremental updates to either the schema or to `solrconfig.xml` for a given collection, using either the Schema API or Config API. 

Unfortunately, this system currently only works for the `mailbox_index_data` collection (see https://jira.corp.synacor.com/browse/ZCS-9725).

Schema/config changes are defined in a JSON change file in the zm-kubernetes repo:
* templates/data/zmc-solr/mailbox_config_changes.json for changes to solrconfig.xml
* templates/data/zmc-solr/mailbox_schema_changes.json for changes to the schema

Each of these files consists of a JSON list. Each element in the list represents a change, and contains:
* A version number
* A description of what the change does
* A `payload` object, which contains a JSON representation of the changes to be applied, as defined by Solr’s config/schema APIs linked above.

These files get mounted to the solr pods, along with `schema_utils.py`, which handles the actual upgrade logic.

Here is an example of a change entry from `mailbox_schema_changes.json`:
```
{
    "version": 2,
    "description": "adds edge n-gram tokenized fields for efficient prefix queries for l.contactData/to/from/cc fields",
    "payload": {
      "add-field-type": [
        ... ommitted for brevity ... 
  }
```

Currently-deployed schema/config versions are tracked as [collection properties](https://lucene.apache.org/solr/guide/7_5/collections-api.html#collectionprop) (essentially key/value pairs) called `zimbraSchemaVersion` and `zimbraConfigVersion` on each Solr collection. The most recent versions, on the other hand, are passed in as environment variables to solr pods as `MAILBOX_SCHEMA_VERSION`, `MAILBOX_CONFIG_VERSION`, `CONTACT_SCHEMA_VERSION`, and `CONTACT_CONFIG_VERSION`.

When the deployed version in the collection property is lower than the latest version in the environment variable, the missing version updates are applied at `zmc-solr-0` pod startup. The updates happen on `zmc-solr-0` because StatefulSet rolling updates happen in reverse numerical order, so this is the last solr pod to restart. This guarantees that the other pods are already running, and can accept schema/config change.

To summarize, if a schema/config change is needed, the following steps should be taken:
1. Add the change to the “baseline” files in the configset, so that fresh deployments will have the latest changes without needing an upgrade path; build a new zmc-solr image to include these changes.
2. Increment the appropriate version number template variable in `templates/zmc-solr.yml`.
3. Add a new entry to the appropriate JSON change file, with the new version number.
4. Perform a rolling restart of the `zmc-solr` StatefulSet.

