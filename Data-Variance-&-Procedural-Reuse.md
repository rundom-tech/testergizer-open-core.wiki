### How are arguments passed from a test file down into a parameterizable step inside a reusable procedure?

Arguments are passed implicitly through scope inheritance. When a test includes a reusable contract, it supplies an input data matrix, either locally or via a variance file. The tokens inside the reusable file are automatically populated by matching keys from that matrix.

For example, if your reusable step references `{{USERNAME}}`, the execution engine automatically evaluates that placeholder against the current `inputs.USERNAME` state provided by the active test iteration block.

### In the variance matrix, how does order or action injection work? Can I inject a step at the beginning of a foundation reusable, or only at the end?

By default, declared variance extensions append steps sequentially to the tail end of the core test definition thread. 

If your workflow requires pre-injection, such as performing a setup configuration action before the foundation login sequence executes, you should decouple the foundation reusable into clean, atomic phases, like `pre-login.json` and `post-login.json`, or handle those prerequisite actions using separate target suites or orchestration layer blocks.

### Is there a limit to how deeply I can nest reusable files using the include action?

Mechanically, the `testergizer` precompilation engine enforces a strict call-stack safety ceiling of **10 nested inclusion layers** to catch infinite recursion loop bugs before they execute. 

From an architectural standpoint, however, nesting procedures more than 2 or 3 layers deep introduces an unnecessary layer of complexity. If you find your reusables are nesting like Russian dolls, it is typically an indicator that your step blocks should be flattened or consolidated into an intent-driven variance file instead.

### Why do Testergizer step files use a promise key instead of standard text descriptions?

In traditional QA scripting, a description is just a passive comment that quickly goes out of date. In Testergizer, the `promise` key represents a binding contract of behavioral intent. 

```json
{
  "id": "qi-preflight-clean",
  "promise": "Sterilize the execution environment",
  "action": "fs.cleanDirectory",
  "target": "maestro-downloads-dir"
}
```

The language shifts the mindset from reactive script checking to proactive certainty mapping. The runtime engine parses these fields to dynamically build the conversational HTML dashboard view, ensuring that your technical step definitions read explicitly as a list of fulfilled behavioral guarantees.

---