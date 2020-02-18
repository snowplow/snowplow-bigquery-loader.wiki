## Overview

This is a project to load Snowplow enriched events into the [Google BigQuery](https://cloud.google.com/bigquery/).

## Technical architecture

This application consists of two independent apps:

1. **Snowplow BigQuery Loader**, an [Apache Beam](https://beam.apache.org/) job which reads Snowplow enriched data from Google PubSub, transform into BigQuery-friendly format and loads it. Also it writes data into auxiliary `typesTopic` PubSub topic
2. **Snowplow BigQuery Mutator**, a Scala app which reads `typesSubscription` and performs necessary table mutations to add new columns
3. **Snoplow BigQuery Repeater**, an Scala app which reads `failedInserts` (caused by *mutation lag*) and tries to re-insert them into BigQuery table after some delay, sinking failures into dead end bucket
4. **Snoplow BigQuery Forwarder**, same as Repeater, but implemented as Apache Beam job. In most cases, Repeater should be used

![Snowplow BigQuery architecture](https://raw.githubusercontent.com/snowplow/snowplowanalytics.com/6df5f6188f9e38c95e09acf171f9e99b3ebbf914/assets/img/blog/2018/11/bigquery-architecture.png)

### Snowplow BigQuery Loader

#### Overview

An Apache Beam job intended to run on [Google Dataflow](https://cloud.google.com/dataflow/) and load enriched data from `enriched` PubSub topic to Google BigQuery.

#### Algorithm

* Reads Snowplow enriched events from `input` PubSub subscription
* Uses the JSON transformer from the Snowplow Scala Analytics SDK to convert those enriched events into JSONs
* Uses [Iglu Client](https://github.com/snowplow/iglu-scala-client/) to fetch JSON Schemas for contexts and self-describing events
* Uses [Iglu Schema DDL](https://github.com/snowplow/iglu/tree/master/0-common/schema-ddl) to [transform](#transformations) contexts and self-describing events into BigQuery format 
* Writes transformed data into BigQuery
* Writes all encountered iglu types into `typesTopic` topic
* Writes all data failed to be processed into `badRows` PubSub topic
* Write data that succeeded to be transformed, but failed to be loaded into `failedInserts` topic

### Snowplow BigQuery Mutator

#### Overview

This is a Scala app which reads data from `typesSubscription` PubSub topic and performs table mutations.

#### Algorithm

* Read messages from `typesSubscription`
* Find out if message contains a type that has not been encountered yet (by checking internal cache)
* If message contains new type - double-check it with connected BigQuery table
* If type is not in the table - fetch its JSON Schema from Iglu Registry
* Transform JSON Schema into BigQuery column definition
* Add column to connected BigQuery table

### Snowplow BigQuery Repeater

A JVM application that reads a `failedInserts` subscriptions and tries to re-insert them into BigQuery table to overcome a mutation lag.

#### Overview

Repeater has several important behavior aspects:

* It is better to run Repeater constantly on a very small/cheap node
* If pulled record is not a valid Snowplow event, it will result into [iglu:com.snowplowanalytics.snowplow.badrows/loader_recovery_error/jsonschema/1-0-0][loader_recovery_error] bad row
* If pulled record is a valid event, Repeater will wait some time (5 minutes by default) compared to `etl_tstamp` before attempting to re-insert it, in order to let Mutator do its job
* If Database responds with an error, the row will get transformed into  [iglu:com.snowplowanalytics.snowplow.badrows/loader_recovery_error/jsonschema/1-0-0][loader_recovery_error] bad row
* All entities in dead end bucket are valid Snowplow bad rows

#### Mutation lag

BigQuery Loader inserts data into BigQuery in near real-time.
At the same time, it sinks `shredded_type` payloads into `types` topic approximately every 5 seconds.
It also can take up to 10-15 seconds for Mutator to fetch, parse message and execute alter table statement against the table.

If new type arrives from `input` subscription in this period of time and mutator fails to handle it - BigQuery rejects a row containing it and sends it to `failedInserts` topic.
This topic contains JSON objects *ready to be loaded to BigQuery* (i.e. not canonical Snowplow Enriched event format).

In order to load this data again from `failedInserts` to BigQuery you can use Repeater or Forwarder.
It reads a subscription from `failedInserts` and simply performs insert statements.

### Snowplow BigQuery Forwarder

Used for exactly the same purpose as Repeater, but uses Dataflow under the hood, which makes it suitable for very big amounts of data.
At the same time, it has several important drawbacks compared to Repeater:

* User needs to re-launch it manually when failed inserts appear
* Otherwise, it could be extremely expensive to run a Dataflow job that idles 99.9% of the time (it cannot terminate as it is a streaming/infinite job)
* There's no way to tell Forwarder that it should take a pause before inserting rows back. Without the pause there's a chance that Mutator didn't manage to alter the table
* Forwarder keeps retrying all inserts (default behavior for streaming Dataflow jobs), while Repeater has a dead end GCS bucket. In order to debug a problem with Forwarder, operator needs to inspect Stackdriver logs

Loader is a very generic and primitive Dataflow job. It could be done using standard Dataflow template jobs.
But standard template job cannot accept subscription, only topic, which means it must be running all the time and 99% of time it will be idle.



### Topics and message formats

Snowplow BigQuery Loader uses Google PubSub topics and subscriptions to store intermeidate data and communicate between applications.

* `input` subscription - data enriched by Beam Enrich, in canonical `TSV+JSON format`
* `types` topic - all shredded types in `iglu:com.snowplowanalytics.snowplow/shredded_type/jsonschema/1-0-0` self-describing payload encountered by Snowplow Loader are sinked here with ~5 seconds interval
* `typesSubscription` subscription - subscription to `types` topic used by Mutator with `iglu:com.snowplowanalytics.snowplow/shredded_type/jsonschema/1-0-0` self-describing payload
* `badRows` topic - data that could not be processed by Loader due Iglu Registry unavailability with `bad rows` format
* `failedInserts` topic - data that has been successfully transformed by Loader, but failed loading to BigQuery usually due mutation lag in `BigQuery JSON` format

[loader_recovery_error]: https://github.com/snowplow/iglu-central/blob/master/schemas/com.snowplowanalytics.snowplow.badrows/loader_recovery_error/jsonschema/1-0-0
