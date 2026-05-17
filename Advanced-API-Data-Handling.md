### What does the transform parameter do during API data extraction?

When extracting values from an HTTP response payload using a JSONPath expression, the raw data type might not match what your downstream target system expects (for example, a database ID returned as a string that needs to be injected as an integer).

```json
"extract": [
  { "as": "capturedUserId", "path": "$.id", "transform": "number" }
]
```

The `transform` property forces an explicit type casting directive (such as `number`, `string`, or `boolean`) during the state-capture phase. This ensures that when the variable is injected into later payloads or assertions via mustache tokens, it complies perfectly with the target system schema.

---