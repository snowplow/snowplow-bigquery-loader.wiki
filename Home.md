**This wiki page is no longer being maintained.** For up-to-date documentation, please refer to the [Snowplow Docs](https://docs.snowplowanalytics.com/docs/open-source/setup-snowplow-on-gcp/setup-bigquery-destination/technical-architecture/) website.

## Overview

This is a project to load Snowplow enriched events into [Google BigQuery](https://cloud.google.com/bigquery/).

## Technical architecture

The available tools are:

1. **Snowplow BigQuery Loader**, an [Apache Beam](https://beam.apache.org/) job that reads Snowplow enriched data from Google Pub/Sub, transforms it into BigQuery-friendly format and loads it. It also writes information about encountered data types into an auxiliary `typesTopic` Pub/Sub topic.
2. **Snowplow BigQuery Mutator**, a Scala app that reads the `typesTopic` (via `typesSubscription`) and performs table mutations to add new columns as required.
3. **Snowplow BigQuery Repeater**, a Scala app that reads `failedInserts` (caused by *mutation lag*) and tries to re-insert them into BigQuery  after some delay, sinking failures into a dead-end bucket.
4. **Snowplow BigQuery Forwarder**, an alternative to Repeater implemented as an Apache Beam job. In most cases, we recommend using Repeater.

![Snowplow BigQuery architecture](https://raw.githubusercontent.com/snowplow/snowplowanalytics.com/6df5f6188f9e38c95e09acf171f9e99b3ebbf914/assets/img/blog/2018/11/bigquery-architecture.png)

### Snowplow BigQuery Loader

#### Overview

An Apache Beam job intended to run on [Google Dataflow](https://cloud.google.com/dataflow/) and load enriched data from `enriched` Pub/Sub topic to Google BigQuery.

#### Algorithm

* Reads Snowplow enriched events from `input` Pub/Sub subscription.
* Uses the JSON transformer from the [Snowplow Scala Analytics SDK](https://github.com/snowplow/snowplow-scala-analytics-sdk) to convert those enriched events into JSONs.
* Uses [Iglu Client](https://github.com/snowplow/iglu-scala-client/) to fetch JSON schemas for self-describing events and entities.
* Uses [Iglu Schema DDL](https://github.com/snowplow/iglu/tree/master/0-common/schema-ddl) to [transform](#transformations) self-describing events and entities into BigQuery format.
* Writes transformed data into BigQuery.
* Writes all encountered Iglu types into a `typesTopic`.
* Writes all data failed to be processed into a `badRows` topic.
* Writes data that succeeded to be transformed, but failed to be loaded into a `failedInserts` topic.

### Snowplow BigQuery Mutator

#### Overview

This is a Scala app that reads data from the `typesTopic` via a `typesSubscription` and performs table mutations.

#### Algorithm

* Reads messages from `typesSubscription`.
* Finds out if a message contains a type that has not been encountered yet (by checking internal cache).
* If a message contains a new type, double-checks it with the connected BigQuery table.
* If the type is not in the table, fetches its JSON schema from Iglu Registry.
* Transforms JSON schema into BigQuery column definition.
* Adds the column to the connected BigQuery table.

### Snowplow BigQuery Repeater

A JVM application that reads a `failedInserts` subscription and tries to re-insert them into BigQuery to overcome mutation lag.

#### Overview

Repeater has several important behaviour aspects:

* If a pulled record is not a valid Snowplow event, it will result into a [loader_recovery_error](iglu:com.snowplowanalytics.snowplow.badrows/loader_recovery_error/jsonschema/1-0-0) bad row.
* If a pulled record is a valid event, Repeater will wait some time (5 minutes by default) after the `etl_tstamp` before attempting to re-insert it, in order to let Mutator do its job.
* If the database responds with an error, the row will get transformed into a [loader_recovery_error](iglu:com.snowplowanalytics.snowplow.badrows/loader_recovery_error/jsonschema/1-0-0) bad row.
* All entities in the dead-end bucket are valid Snowplow bad rows.

#### Mutation lag

Loader inserts data into BigQuery in near real-time.
At the same time, it sinks `shredded_type` payloads into the `typesTopic` approximately every 5 seconds. It also can take up to 10-15 seconds for Mutator to fetch, parse the message and execute an `ALTER TABLE` statement against the table.

If a new type arrives from `input` subscription in this period of time and Mutator fails to handle it, BigQuery will reject the row containing it and it will be sent to the `failedInserts` topic. This topic contains JSON objects *ready to be loaded into BigQuery* (ie not canonical Snowplow Enriched event format).

In order to load this data again from `failedInserts` to BigQuery you can use Repeater or Forwarder (see below). Both read a subscription from `failedInserts` and perform `INSERT` statements.

### Snowplow BigQuery Forwarder

Used for exactly the same purpose as Repeater, but uses Dataflow under the hood, which makes it suitable for very big amounts of data.
At the same time, it has several important drawbacks compared with Repeater:

* User needs to re-launch it manually when failed inserts appear.
* Otherwise, it could be extremely expensive to run a Dataflow job that idles 99.9% of the time (it cannot terminate as it is a streaming/infinite job<sup>1</sup>).
* There's no way to tell Forwarder that it should take a pause before inserting rows back. Without the pause there's a chance that Mutator doesn't get a chance to alter the table.
* Forwarder keeps retrying all inserts (default behaviour for streaming Dataflow jobs), while Repeater has a dead-end GCS bucket. 
* In order to debug a problem with Forwarder, operator needs to inspect Stackdriver logs.

<sup>1</sup>Forwarder is a very generic and primitive Dataflow job. It could be launched using the standard Dataflow templates. But a standard template job cannot accept a subscription as a source, only a topic. That means the job must be running all the time and most of the time it will be idle.

### Topics and message formats

Snowplow BigQuery Loader uses Google Pub/Sub topics and subscriptions to store intermediate data and communicate between applications.

* `input` subscription -- data enriched by Beam Enrich, in canonical `TSV+JSON format`;
* `typesTopic` -- all shredded types in `iglu:com.snowplowanalytics.snowplow/shredded_type/jsonschema/1-0-0` self-describing payload encountered by Loader are sinked here with ~5 seconds interval;
* `typesSubscription` -- a subscription to `typesTopic` used by Mutator with `iglu:com.snowplowanalytics.snowplow/shredded_type/jsonschema/1-0-0` self-describing payloads;
* `badRows` topic -- data that could not be processed by Loader due to Iglu Registry unavailability, formatted as `bad rows`;
* `failedInserts` topic -- data that has been successfully transformed by Loader, but failed loading to BigQuery usually due to mutation lag, formatted as `BigQuery JSON`.