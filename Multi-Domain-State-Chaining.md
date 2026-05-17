### How long do variables captured via extractAs persist? Are they localized to the individual test instance, or can they be passed across different tests in a suite?

Variables captured via the `extractAs` or `extract` directive persist strictly for the duration of that specific test instance iteration runtime thread. 

Once the test iteration finishes and records its telemetry to the log, the execution thread scope is sterilized. This strict isolation completely eliminates cross-test state contamination, a notorious root cause of intermittent test instability in legacy pipelines.

### Can I use a variable extracted from an API step directly as a text input value in a subsequent UI layer step?

Yes. This is the core intent behind the Unified Execution Thread. Testergizer treats the application boundary as a fluid continuum. 

If an initial step targets the REST domain using `--engine api` and runs an `extract` assignment to capture an authentication token or order ID, that token state is immediately accessible to any downstream step. You can plug that variable directly into a subsequent UI page transition step or a local file check step using standard mustache bracket syntax.

### How does the fs engine resolve absolute local paths across distinct CI/CD execution environments?

Hardcoded absolute paths like `C:/Users/Lenovo/Downloads` are fine for local workstation debugging, but they will fail on a Linux based CI runner. 

To make your cross-layer suites portable, replace absolute paths in your `ctr.fs.json` maps with environment relative tokens or dynamic workspace context variables:

```json
"paths": {
  "maestro-downloads-dir": {
    "value": "{{env.WORKSPACE_ROOT}}/sandbox-downloads",
    "type": "directory"
  }
}
```

At runtime, the execution engine dynamically maps the `{{env.X}}` token directly onto the active runner host shell space, ensuring absolute environment portability without modifying the core validation contract.

### What happens if the File System engine (fs.waitForLatestFile) times out? Does it automatically capture a screenshot of the active browser layer as visual evidence?

Yes, it does. Because cross-layer validations run on a single Unified Execution Thread, the engine retains an active lifecycle map of all involved domains. 

If an operational execution step fails or times out in the `fs` domain while checking a local storage location, the orchestrator triggers an immediate fallback diagnostic grab. This snapshot captures the machine metadata along with a high-fidelity visual screenshot of whatever page state the `playwright` browser layout was rendering immediately before the downstream file verification step stalled.

---