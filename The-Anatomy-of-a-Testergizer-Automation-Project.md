# Project Building Blocks & Workflow

To implement the Quality Intelligence (QI) paradigm, you must move away from imperative scripting and toward structured mapping. A Testergizer project is an organized ecosystem of JSON-based assembly parts designed for reuse, scalability, and absolute determinism.

### The Pathways to Orchestration
The JSON assembly parts are the "Source of Truth." There are three primary ways to generate them:

1. **AweMG Project Studio (High-Speed Refinery):** The Studio (in development, upcoming soon) replaces "writing" with **Mapping by Observation**. It records interactions and automatically generates Tests, Reusables, and CTR entries, handling implementation debt in real-time. At the moment, AweMG is specifically the Project Studio.
2. **AweMG Maestro Migration Tool:** For those with legacy debt from tools like Selenium or Cypress, this tool (in the Testergizer Ecosystem roadmap) acts as an observational bridge. It "watches" legacy execution, extracts the intent, and distills it into Maestro JSON parts automatically.
3. **Manual Drafting (Surgical Precision):** Architects can dive into the JSON directly for deep structural customization, such as defining complex **Divergent Topologies** or advanced parameterization chains.

### The Anatomy of a Project
A standard Testergizer workspace separates concerns so that a change in one layer, such as a UI locator, does not force a rewrite of your business logic.

* **`tests/`**: Logical execution threads that represent the core "Intent" of the process.
* **`reusables/`**: Composable, parameterized steps designed for efficient reuse across multiple tests.
* **`suites/`**: Orchestration files that define the specific environment and target matrices for a run.
* **`ctr/`**: The Central Target Registry, acting as the structural "DNS of Automation" to map logical names to physical addresses.
* **`data/`**: The repository for Data Matrices and the definitions for Divergent Topologies.

---
**© 2026 RunDOM Technologies. All rights reserved.**