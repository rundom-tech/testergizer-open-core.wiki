### Why should I run the testergizer engine separately if the playwright engine executes the actual browser? What does a structural audit catch that physical verification misses?

The `--engine testergizer` flag runs a pure Model Validation audit. It is the compiler layer for Quality Intelligence.

```bash
testergizer-cli --suite suites/suite.demosauce.json --engine testergizer
```

This mode acts as a fast compiler, parsing all suite references, expanding variance matrices, flattening included reusables, and verifying that every single logical target maps to a valid CTR descriptor. Running a model validation check allows you to audit the complete structural veracity of your logic across thousands of permutations in seconds, without spinning up expensive browser resources.

### When exactly should I use the --debug flag, and how does it alter how variables are parsed at runtime?

The `--debug` flag is a specialized standalone troubleshooting tool. It instructs the execution engine to completely bypass the variable evaluation layer, processing target descriptors as raw literal selector strings instead of parsing them through the Central Target Registry.

Use this flag during rapid diagnostic loops when you want to isolate an element problem and verify whether a localized physical selector works on a page without altering your central CTR layout.

### How do I configure the engine to run multiple test suites in parallel, and how are workers allocated dynamically?

Parallel execution is controlled via the CLI using the `--workers <count>` flag, or by embedding the configuration directly within your project profile metadata:

```bash
testergizer-cli --suite suites/suite.demosauce.json --engine playwright --workers 4
```

Testergizer maps variance matrices dynamically. If a single test contract contains a data variance file with 10 distinct profiles, the orchestration engine flattens those variations into individual execution plans and instantly schedules them across the available background worker allocation blocks.

### When should I use the CLI --slowMo flag versus modifying step-level timeoutMs keys?

These two configurations serve entirely distinct debugging workflows:

*   **`--slowMo <ms>`**: Injects a global, artificial execution delay after *every* single processed interaction step. Use this flag exclusively during headed visual monitoring sessions when local verification is moving too fast for human analysis.
*   **`timeoutMs`**: Defines a localized, structural synchronization barrier for a specific step, like waiting up to 10000ms for a massive PDF download to finish processing on disk. This is a permanent, target dependent rule that remains active during headless production optimization cycles.

---