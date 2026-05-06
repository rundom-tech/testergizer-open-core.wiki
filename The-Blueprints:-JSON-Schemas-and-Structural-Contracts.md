## The Logic of the Contract

In the Quality Intelligence paradigm, every assembly part is a strictly typed JSON contract. This ensures that the engine can validate the structural integrity of your entire project before a single browser instance is created.

### 1. The Test Schema (`executable.schema.json`)
The test file defines a linear sequence of behavioral steps. Each step must target a specific architectural layer using the bitwise matrix.

*   **`id`**: A unique string identifier for the test.
*   **`steps`**: An array of objects, each containing:
    *   **`layer`**: The bitwise code (e.g., `00001` for UI).
    *   **`target`**: The logical identifier mapped in the CTR.
    *   **`action`**: The operation to perform (e.g., `click`, `type`, `get`).
    *   **`value`**: Optional data for injection or extraction.

### 2. The Reusable Schema (`executable.schema.json`)
Reusables are modular, parameterized blocks of logic. They act as the "functions" of your testing architecture.

*   **`params`**: Definitions for variables that must be injected at runtime.
*   **`executables`**: The sequence of steps, identical in structure to a test, but capable of utilizing dynamic parameters.

### 3. The Suite Schema (`suite.schema.json`)
The suite is the orchestration layer. It defines which tests to run and provides the environment configuration for the engine.

*   **`app`**: Contains the `baseUrl` and version metadata.
*   **`files`**: An array of paths to the specific `.test.json` files included in the run.
*   **`config`**: Runtime overrides for workers, retries, and engine selection.

### 4. The Central Target Registry (`.ctr.json`)
The CTR is the source of truth for physical addresses. It maps the logical identifiers used in tests to the physical reality of the application.
```json
PLACEHOLDER
```

### 5. Telemetry Schema (run.json)
After execution, Maestro produces a forensic record of the run. This is the machine-readable evidence used for audits.

* metadata: Includes the autVersion, executionIntent, and timestamp.

* audit trail: A complete trace of every step taken, including the resolved physical address, the resulting state, and any input or extracted data.

* status: A final deterministic assessment based on the structural contract.