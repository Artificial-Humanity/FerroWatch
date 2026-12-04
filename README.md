# FerroWatch

FerroWatch is the observability and monitoring sub-project of [FerroLoop](https://github.com/Artificial-Humanity/FerroLoop). It reads FerroLoop's workspace data to show what agents are doing, whether they are healthy, and how much capacity they are using.

The move to this standalone repository is in progress. The current implementation lives in [FerroLoop's `crates/watch`](https://github.com/Artificial-Humanity/FerroLoop/tree/main/crates/watch) and is available through the `fl watch` command and the Hub's `/api/v1/watch/*` endpoints.

## What it does

- Rolls up attempts, gate outcomes, and costs by project, runtime, and agent.
- Tracks agent liveness using attempt heartbeats and hosted-session records, and surfaces alerts for spend, quota, stale heartbeats, and repeated failures.
- Reports token usage and plans how to balance supported vendor subscriptions.
- Exports telemetry reports as OTLP/JSON traces and metrics through the `fl-watch` Rust crate.

## Use FerroWatch today

Follow [FerroLoop's getting-started guide](https://github.com/Artificial-Humanity/FerroLoop/blob/main/docs/getting-started.md), then run these commands from your FerroLoop workspace:

```sh
fl watch status
fl watch rollups
fl watch liveness
fl watch usage
```

See `fl watch --help` for alert and balancing commands. Visit [ferroloop.ai/ferrowatch](https://ferroloop.ai/ferrowatch) for an overview.
