### Where are the generated run.json artifacts saved by default, and how do I configure the output path for CI/CD pipelines?

By default, the machine-readable analytics log is generated as a `run.json` file inside the local `.testergizer-results/` directory relative to your project workspace root. 

For continuous integration workflows, you can override this location using the `--output-dir` CLI flag. This allows build runners to automatically harvest the structured file payload, passing the raw intelligence data straight to central storage or downstream processing nodes.

### How does the upper-layer observation engine (AweMG*) consume this machine-readable telemetry to flag structural anomalies?

While humans scan the generated interactive HTML report for quick visual validation, the AweMG Observation Engine ingests the raw `run.json` matrix to model system health trends over time.

Because `run.json` logs execution details down to individual target resolution times, fallback selector matches, and environmental variables, AweMG can run long-term statistical analysis across multiple builds. It uses this stream to automatically flag flaky element drift, identify platform performance bottlenecks, and pinpoint systemic software risk before an explicit failure occurs.

* AweMG Analytics is in the Testgergizer Ecosystem roadmap for 2027