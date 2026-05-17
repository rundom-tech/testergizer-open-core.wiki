### If an element selector changes in production, how does Testergizer resolve fallback selectors defined in the selectors array? Does it try them sequentially?

When a logical locator provides an array of physical selectors, the execution engine processes them using a deterministic, sequential fallback loop. 

```json
"username.edit": {
  "contexts": ["login"],
  "selectors": [
    { "using": "css", "value": "[data-test=\"username\"]" },
    { "using": "css", "value": "#user-name" }
  ]
}
```

If the first selector fails to resolve within the implicit synchronization threshold, the engine catches the failure, instantly falls back to the second selector, and attempts verification again. Only if all declared selectors fail to resolve does the engine declare a physical structural breach.

### How do I handle dynamic test targets where the CSS or XPath selector depends on a runtime variable?

Testergizer completely rejects hardcoded imperative string interpolation. Dynamic targets are handled elegantly by embedding mustache tokens right inside the CTR selector strings.

```json
"inventoryGridItem.button": {
  "contexts": ["inventory"],
  "selectors": [
    {
      "using": "xpath",
      "value": "//div[contains(normalize-space(.), '{{PARAM_GRID_ANCHOR}}')]//button"
    }
  ]
}
```

At runtime, the execution engine maps variables directly from your inputs matrix, injecting the correct parameter state transparently into the selector before performing the physical action.

### What is the structural difference between a locator context and a target path in multi-domain setups?

While both live inside the Central Target Registry (CTR), they govern entirely different runtime environments:

*   **Locator Contexts (`locators`)**: These belong strictly to the UI domain (Web or Mobile viewports). They map elements to application-specific states, like `["login"]` or `["inventory"]`, and require an active browser DOM evaluation pool to resolve selectors.
*   **Target Paths (`paths`)**: These belong strictly to the File System (`fs`) domain. They bypass browser evaluation pools entirely, mapping logical names directly to absolute or relative hardware or network system path locations.

### What is the purpose of versionRange in the CTR, and how does Testergizer handle mismatches?

The `versionRange` field enforces strict contract-to-code alignment using semantic versioning (SemVer) syntax, such as `>= 1.0.0 < 2.0.0`. 

```json
{
  "appId": "jsonplaceholder-api", 
  "versionRange": ">= 1.0.0 < 2.0.0"
}
```

During the precompilation phase, Testergizer queries the target Application Under Test (AUT) environment to detect its active deployment version. If the engine detects a version that falls outside the specified range, it safely halts execution before running physical checks. This prevents running stale validation logic against modified production structures.

---