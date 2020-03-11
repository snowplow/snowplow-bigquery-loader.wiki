**This wiki page is no longer being maintained.** For up-to-date documentation, please refer to the [Snowplow Docs](https://docs.snowplowanalytics.com/docs/open-source/setup-snowplow-on-gcp/setup-bigquery-destination/setup-guide/) website.

## Setup guide

## Configuration file 

Loader, Mutator, Repeater and Forwarder accept the same configuration file with [iglu:com.snowplowanalytics.snowplow.storage/bigquery_config/jsonschema/][config] schema, which looks like this:

```json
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

* All topics and subscriptions (`input`, `typesTopic`, `typesSubscription`, `badRows` and `failedInserts`) are explained in the [topics and message formats][topics-and-formats] section.
* `projectId` is used to group all resources (topics, subscriptions and BigQuery table).
* `datasetId` and `tableId` (along with `projectId`) specify the target BigQuery table.
* `name` is an arbitrary human-readable description of the storage target.
* `id` is a unique identificator in UUID format.
* `load` specifies the loading mode and is explained in the dedicated section below.
* `purpose` is a standard storage configuration. Its only valid value currently is `ENRICHED_EVENTS`.

### Loading mode

BigQuery supports two loading APIs:

* [Streaming inserts API][streaming-inserts]
* [Load jobs API][load-jobs]

You can use the `load` property to configure Loader to use one of them.

For example, the configuration for using **streaming inserts** can look like this:

```json
{
    "load": {
        "mode": "STREAMING_INSERTS",
        "retry": false
    }
}
```

`retry` specifies if failed inserts (eg due to mutation lag) should be retried infinitely or sent straight to the `failedInserts` topic.
If a row cannot be inserted, it will be re-tried indefinitely, which can throttle the whole job. In that case a restart might be required.

The configuration for using **load jobs** can look like this:

```json
{
    "load": {
        "mode": "FILE_LOADS",
        "frequency": 60000
    }
}
```

`frequency` specifies how often the load job should be performed, in seconds. Unlike the near-real-time **streaming inserts** API, load jobs are more batch-oriented.

Load jobs do not support `retry` (and streaming inserts do not support `frequency`).

It is generally recommended to stick with the **streaming jobs** API without retries and use [Repeater][repeater] to recover data from `failedInserts`. However, the **load jobs** API is cheaper and generates fewer duplicates.

## Command line options

All four apps accept a path to a config file as specified above, and to an Iglu resolver config.

### Loader

Loader accepts two required arguments, one optional argument, and [any other][dataflow-cli] supported by Google Cloud Dataflow.

```bash
$ ./snowplow-bigquery-loader \
    --config=$CONFIG \
    --resolver=$RESOLVER
    --labels={"key1":"val1","key2":"val2"} # optional
```

The optional `labels` argument accepts a JSON with key-value pairs that will be used as [labels](https://cloud.google.com/compute/docs/labeling-resources) to the Cloud Dataflow job. This will be helpful if you are launching Loader as a Kubernetes job: because labels assigned to the job will not be replicated in the resulting Dataflow job.

This can be launched from any machine authenticated to submit Dataflow jobs.

### Mutator

Mutator has three subcommands: `listen`, `create` and `add-column`.

#### `listen`

`listen` is the primary command and is used to automate table migrations.

```bash
$ ./snowplow-bigquery-mutator \
    listen
    --config $CONFIG \
    --resolver $RESOLVER \
    --verbose               # Optional, for debugging only
```

#### `add-column`

`add-column` can be used once to add a column manually. This should eliminate the risk of mutation lag and the necessity to run a Repeater or Forwarder job.

```bash
$ ./snowplow-bigquery-mutator \
    add-column \
    --config $CONFIG \
    --resolver $RESOLVER \
    --shred-property CONTEXTS \ --schema iglu:com.acme/app_context/jsonschema/1-0-0
```

The specified schema must be present in one of the Iglu registries in the resolver configuration.

#### `create`

`create` creates an empty table with `atomic` structure.

```bash
$ ./snowplow-bigquery-mutator \
    create \
    --config $CONFIG \
    --resolver $RESOLVER
```

### Repeater

We recommend constantly running Repeater on a small / cheap node or Docker container.

```bash
$ ./snowplow-bigquery-repeater \
    create \
    --config $CONFIG \
    --resolver $RESOLVER \
    --failedInsertsSub $FAILED_INSERTS_SUB \
    --deadEndBucket $DEAD_END_GCS \   # Must start with gcs:\\ prefix
    --desperatesBufferSize 20 \       # Size of the batch to send to the dead-end bucket
    --desperatesWindow 20 \           # Window duration after which bad rows will be sunk into the dead-end bucket
    --backoffPeriod 900               # Seconds to wait before attempting a re-insert (calculated against etl_tstamp)
```

`desperatesBufferSize`, `desperatesWindow` and `backoffPeriod` are optional parameters.

### Forwarder

Like Loader, Forwarder can be submitted from any machine authenticated to submit Dataflow jobs.

```bash
$ ./snowplow-bigquery-forwarder \
    --config=$CONFIG \
    --resolver=$RESOLVER
    --labels={"key1":"val1","key2":"val2"} # optional
    --failedInsertsSub=$FAILED_INSERTS_SUB
```

Its only unique option is `failedInsertsSub`, which is a subscription (that must be created *upfront*) to the `failedInserts` topic.

The `labels` argument works the same as with Loader.

By convention both Dataflow jobs (Forwarder and Loader) accept CLI options with `=` symbol and camelCase, while Mutator and Repeater accept them in UNIX style (without `=`).

## Docker support

All four applications are available as Docker images.

* `snowplow-docker-registry.bintray.io/snowplow/snowplow-bigquery-loader:0.3.0`
* `snowplow-docker-registry.bintray.io/snowplow/snowplow-bigquery-mutator:0.3.0`
* `snowplow-docker-registry.bintray.io/snowplow/snowplow-bigquery-repeater:0.3.0`
* `snowplow-docker-registry.bintray.io/snowplow/snowplow-bigquery-forwarder:0.3.0`

## Partitioning

During initial setup it is strictly recommended to [setup partitioning][partitioning-setup] on the `derived_tstamp` property.
Mutator's `create` command does not automatically adding partitioning yet.

[config]: https://github.com/snowplow/iglu-central/tree/master/schemas/com.snowplowanalytics.snowplow.storage/bigquery_config/jsonschema
[topics-and-formats]: https://github.com/snowplow-incubator/snowplow-bigquery-loader/wiki#topics-and-message-formats
[streaming-inserts]: https://cloud.google.com/bigquery/streaming-data-into-bigquery
[load-jobs]: https://cloud.google.com/bigquery/docs/reference/rest/v2/jobs
[repeater]: https://github.com/snowplow-incubator/snowplow-bigquery-loader/wiki#snowplow-bigquery-repeater
[dataflow-cli]: https://cloud.google.com/dataflow/pipelines/specifying-exec-params#setting-other-cloud-pipeline-options
[partitioning-setup]: https://cloud.google.com/bigquery/docs/creating-column-partitions