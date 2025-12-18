Testergizer’s execution model is intentionally simple.

Complexity is pushed into explicit data structures.

## High-level flow

1. Load test suite definition (JSON)
2. Validate against versioned schema
3. Execute steps deterministically
4. Capture observations
5. Emit structured results

Each step is explicit and inspectable.

## Why simplicity matters

Execution engines tend to accumulate hidden behavior.

Retries.
Magic waits.
Framework assumptions.

These reduce interpretability.

Testergizer avoids this by:

* Favoring explicit configuration
* Rejecting implicit defaults
* Keeping execution transparent

## Separation of concerns

* Definition expresses intent
* Execution performs observation
* Results preserve evidence

No layer silently compensates for another.