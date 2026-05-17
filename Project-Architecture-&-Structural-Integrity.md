### How do I bind metadata schemas in my IDE for real-time autocomplete?

To get instant validation, autocomplete, and inline error highlighting in editors like VS Code, you must include the `$schema` key at the root of your JSON contracts. Point the key to the relative path of your local schema files.

For an executable contract (tests or reusables):
```json
{
  "$schema": "../schemas/executable.schema.json",
  "id": "saucedemo-login-matrix",
  "testDomain": "ui",
  "steps": []
}
```

For an orchestration suite contract:
```json
{
  "$schema": "../schemas/suite.schema.json",
  "suiteId": "variance-integration-suite",
  "baseUrl": "[https://www.saucedemo.com](https://www.saucedemo.com)",
  "tests": []
}
```

### What happens if a file fails precompilation validation against executable.schema.json? Does the execution abort entirely?

If a contract violates the schema rules during the model validation phase, the `testergizer` engine aborts the run immediately with a non-zero exit code. 

Because Testergizer operates on a decoupled multi-stage execution model, this structural validation happens before any browser context is initialized, API token is requested, or sandbox directory is modified. This guardrail prevents broken logic from wasting infrastructure compute time and polluting your environment telemetry.

### Can a project have multiple CTR files, or must the entire application footprint live in a single massive JSON mapping?

Testergizer explicitly avoids the monolithic single source of truth trap for large enterprise ecosystems. You can break your application maps into domain-specific or service-specific CTR files, such as `ctr-checkout.json`, `ctr-billing.json`, or `ctr-api.json`.

You simply map the authoritative file path inside the specific suite orchestration contract that requires those targets:

```json
"ctr": {
  "path": "ctr/ctr-checkout.json" 
}
```

---