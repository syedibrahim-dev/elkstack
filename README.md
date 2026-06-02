# Logstash Aggregation Demo (Elasticsearch + Kibana)

This project demonstrates how Logstash parses a log file, aggregates events, and ships results to both a JSON file and Elasticsearch for visualization in Kibana. It is designed as a learning sandbox for understanding Logstash aggregation fundamentals.

## What is in the stack

- Logstash: parses and aggregates a dummy log file
- Elasticsearch: stores aggregate events for search and visualization
- Kibana: explores data via Discover and dashboards

## Project structure

- pipeline/logstash.conf: Logstash pipeline (input, filter, aggregation, output)
- data/input.log: dummy log file
- output/aggregations.json: aggregate output (JSON lines)
- output/raw-events.json: raw parsed events (JSON lines)
- docker-compose.yml: stack definition
- config/logstash.yml: Logstash pipeline settings

## How the pipeline works (high level)

1) Input reads the log file from /data/input.log (container path).
2) Grok parses each line into fields like level, service, path, status, and duration_ms.
3) Date converts the timestamp string into @timestamp for time-based logic.
4) Aggregate groups events per minute and emits summary events.
5) Output writes aggregates to JSON and to Elasticsearch; raw events go to a separate JSON file.

## Aggregation details (what and how)

- What is aggregated: count of requests per minute.
- How it works: each event is assigned a minute key (YYYY-MM-ddTHH:mm). The aggregate filter keeps a map per minute, increments a counter for each event in that minute, and emits a summary event when the minute goes idle.
- Where it lands: per-minute summaries are tagged with "_aggregate" and written to output/aggregations.json and the logstash-aggregations index.

## Run the stack

From the project root:

```bash
docker compose up --abort-on-container-exit
```

Logstash will process the file and then exit because the input is in "read" mode. Elasticsearch and Kibana stay up.

## View outputs

Local files:

```bash
cat output/aggregations.json
cat output/raw-events.json
```

Elasticsearch:

```bash
curl "http://localhost:9200/_cat/indices?v"
curl "http://localhost:9200/logstash-aggregations/_count"
```

## Kibana quick start

1) Open Kibana: http://localhost:5601
2) Go to Stack Management -> Data Views -> Create data view
3) Index pattern: logstash-aggregations
4) Time field: @timestamp
5) Open Discover and set the time range to include June 1, 2026

Note: The "No monitoring data found" message appears in Stack Monitoring if monitoring is not enabled. This is not related to your aggregation index.

## Common issues

- No data in Kibana: Make sure you are in Discover (not Stack Monitoring) and the time picker includes the log timestamps.
- zsh error on curl with ? in URL: Wrap the URL in quotes.
- Aggregation not appearing: Ensure Logstash ran to completion and the output index exists.

## Reset and re-run

To reprocess from scratch:

```bash
rm -f output/aggregations.json output/raw-events.json
docker compose up --abort-on-container-exit
```
