# Lesson: Telemetry Pipelines for Logs, Metrics, Traces and Events

**Milestone:** The checkout path is visible in all four signals, and a redacted window is exported.

:::note[Scaffolded — not yet authored]

This lesson is a scaffold stub for **M2 · Telemetry Pipelines**. `course-authoring` (Slice 2) writes the
analogy-first concepts and at least one Mermaid diagram here.

:::

## What you'll learn

- Deploy an OpenTelemetry Collector pipeline for logs, metrics, traces and Kubernetes events
- Follow one failing request across signals, using a trace id where one is present and a service and time window where it is not
- Control telemetry volume: measure the series count before and after dropping a high-cardinality attribute
- Export a bounded, redacted time window to files for analysis
- Run a read-only agent on live metrics, with secrets removed and every tool call logged
