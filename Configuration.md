## Configuration

### Configuration file 

Both Loader and Mutator use same configuration file with [iglu:com.snowplowanalytics.snowplow.storage/bigquery_config/jsonschema/][config] schema, that looks like following:

```
{
    "schema": "iglu:com.snowplowanalytics.snowplow.storage/bigquery_config/jsonschema/1-0-0",
    "data": {
        "name": "Alpha BigQuery test",
        "id": "31b1559d-d319-4023-aaae-97698238d808",

        "projectId": "com-acme",
        "datasetId": "snowplow",
        "tableId": "events",

        "input": "enriched-good-sub",
        "typesTopic": "bq-test-types",
        "typesSubscription": "bq-test-types-sub",
        "badRows": "bq-test-bad-rows",
        "failedInserts": "bq-test-bad-inserts",

        "load": {
            "mode": "STREAMING_INSERTS",
            "retry": false
        },

        "purpose": "ENRICHED_EVENTS"
    }
}
```

* All topics and subscriptions (`input`, `typesTopic`, `typesSubscription`, `badRows` and `failedInserts`) explained in [topics and message formats][topics-and-formats] section.
* `projectId` used to group all resources (topics, subscriptions and BigQuery table)
* `datasetId` and `tableId` (along with `projectId`) allow to identify BigQuery table to load
* `name` is an arbitrary human-readable description of a storage target
* `id` is unique identification in UUID format
* `load` specifies loading mode and explained in dedicated section
* `purpose` is a standard storage configuration, can be only `ENRICHED_EVENTS`

#### Loading mode

BigQuery supports two loading API:

* [Streaming inserts][streaming-inserts]
* Load jobs API



[config]: https://github.com/snowplow/iglu-central/tree/master/schemas/com.snowplowanalytics.snowplow.storage/bigquery_config/jsonschema
[topics-and-formats]: https://github.com/snowplow-incubator/snowplow-bigquery-loader/wiki#topics-and-message-formats
[streaming-inserts]: https://cloud.google.com/bigquery/streaming-data-into-bigquery
