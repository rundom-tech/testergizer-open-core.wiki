## Controlling the Execution Contract

The CLI is the primary interface for governing the Quality Intelligence (QI) contract. It ensures that every execution is anchored to a specific intent and version, providing a strict gate for structural confidence.

### The `run` Command
The entry point for all operations is `run <file>`, where `<file>` is the mandatory path to your suite JSON.

### Core Governance Flags
* **`--engine`**: Selects the driver for the execution thread.
    * **`testergizer` (Default)**: The logic-only engine that executes a dry-run for schema validation.
    * **`playwright`**: The physical executor for UI and API layers.
    * **`api`**: Dedicated engine for API-centric execution.
* **`--intent`**: Sets the governance goal.
    * **`review`**: This is forced automatically when the engine is set to `testergizer`.
    * **`verify`**: The default intent for physical engines (`playwright`, `api`) if not explicitly specified.
* **`--aut-version` (alias `--autVersion`)**: Captures the detected Application Under Test (AUT) version for governance validation and evidence anchoring.
* **`--debug`**: A boolean flag (default `false`) that allows "debug-only" behaviors, such as utilizing literals inside reusable executables that would otherwise be restricted.

### Execution Environment Control
* **`--workers`**: A positive integer that defines the number of suite scheduling workers for orchestration parallelism.
* **`--retries`**: A non-negative number specifying how many additional attempts to make after an initial failure.
* **`--base-url` (alias `--baseUrl`)**: Provides a runtime override for the target application URL.
* **`--headed` / `--headless`**: Boolean flags to explicitly control whether the browser is visible during physical execution.
* **`--slow-mo` (alias `--slowMo`)**: Introduces a specified millisecond delay between steps to aid in manual observation.
* **`--out`**: Specifies the directory for the resulting telemetry and evidence artifacts.