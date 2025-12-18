The result schema is not an output format.
It is a contract.

## Design goals

Result schemas are:

* Stable
* Explicit
* Versioned
* Machine-analyzable

They are designed for downstream consumption.

## What results represent

Results capture observations, not interpretations.

They describe:

* What was executed
* What was observed
* What deviated
* Under which conditions

Interpretation belongs elsewhere.

## Why versioning matters

Schemas evolve.

Versioning enables:

* Backward compatibility
* Tool evolution
* Historical comparison

This prevents coupling intelligence to a single format.