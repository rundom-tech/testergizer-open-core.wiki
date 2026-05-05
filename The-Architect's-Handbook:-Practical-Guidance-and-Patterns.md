## Common Quality Intelligence Patterns

To achieve the highest levels of structural confidence, Testergizer should be used to bridge architectural layers. These patterns represent the most efficient ways to utilize the engine.

### Pattern: Seed-and-Switch
This is one of the most efficient patterns for modern application testing. Instead of navigating through multiple UI screens to set up a state, you use the API layer (00010) to authenticate a session or seed necessary data. Testergizer automatically preserves this context, allowing you to "switch" immediately to the UI layer (00001) to perform visual actions within that authenticated session.

### Pattern: Post-Action Audit
In this pattern, you use the UI layer to perform a transaction, such as exporting a report or submitting a form. You then use the File System layer (00100) or the API layer (00010) to audit the resulting artifacts or system state. This ensures that the system internal behavior matches its external appearance, providing a 360-degree view of the transaction.

### Pattern: Divergent Path Selection
Rather than using conditional logic or "if/else" statements within a test script, use the data matrix to drive role-based access. The matrix selects the specific, linear execution path for each user role before the run starts. This keeps the execution thread deterministic and easy to audit, as there is no branching logic during runtime.

### Pattern: The "Steel Cable" Wait
Leverage the native auto-waiting capabilities of the Playwright adaptor. Instead of manual timeouts, define logical targets in your CTR that represent the "ready state" of the application. Testergizer will ensure the UI element is stable and actionable before attempting an interaction, eliminating the primary cause of flake in traditional automation.