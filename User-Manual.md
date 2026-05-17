# Testergizer Open Core: Technical Implementation Manual

Welcome to the technical implementation documentation for **Testergizer Open Core**. This guide defines the structural specification, repository topology, and contract patterns required to build deterministic validation suites under the Quality Intelligence (QI) paradigm. 

By decoupling logical intent from physical execution, Testergizer eliminates probabilistic script failures and replaces them with strict structural guarantees.

---

## 1. Project Architecture & Anatomy

A Testergizer project is modeled as a structured repository of declarative, schema-validated JSON contracts. The architecture strictly isolates the *where* (targets) from the *how* (reusable logic) and the *what* (data matrices).

### 1.1 Directory Structure

The project directory hierarchy ensures that physical updates to application locators or data profiles do not cause cascading failures across your validation suites.

*   `ctr/` : The Central Target Registry folder. Contains the authoritative application maps.
*   `suites/` : Orchestration entry points that define the target execution environments, variables, and scope.
*   `reusables/` : Atomic, parameterizable procedural contracts designed for composition.
*   `tests/` : Structural validation contracts that reference reusables and assign data variance matrices.

### 1.2 Schema Enforcement

Every declarative contract must comply with strict metadata schemas located in your project's workspace. These schemas validate the execution integrity before any runtime environment is spun up:

*   `schemas/executable.schema.json` : Governs structural rules for individual tests and reusable procedures.
*   `schemas/suite.schema.json` : Governs the suite-level orchestration, environment parameters, and target variables.

---

## 2. UI Layer Orchestration (SauceDemo Blueprint)

UI verification abstracts physical page elements into logical components using the Central Target Registry (CTR), ensuring validation logic treats target mutations transparently.

### 2.1 Central Target Registry (CTR) Specification

The CTR maps high-level logical descriptors to an array of physical selectors. Testergizer uses fallback resolution strategies to ensure execution resilience.

**File:** `v2-demosauce/ctr/ctr-demosauce.json`
```json
{
  "schemaVersion": "v1",
  "appId": "demosauce",
  "appName": "SauceDemo",
  "versionRange": "demo",
  "locators": {
    "username.edit": {
      "contexts": ["login"],
      "selectors": [
        { "using": "css", "value": "[data-test=\"username\"]" },
        { "using": "css", "value": "#user-name" }
      ]
    },
    "password.edit": {
      "contexts": ["login"],
      "selectors": [
        { "using": "css", "value": "[data-test=\"password\"]" },
        { "using": "css", "value": "#password" }
      ]
    },
    "submit.button": {
      "contexts": ["login"],
      "selectors": [
        { "using": "css", "value": "[data-test=\"login-button\"]" },
        { "using": "css", "value": "#login-button" }
      ]
    },
    "error.banner": {
      "contexts": ["login"],
      "selectors": [
        { "using": "css", "value": "[data-test=\"error\"]" }
      ]
    },
    "inventory.cart.badge": {
      "contexts": ["inventory"],
      "selectors": [
        { "using": "css", "value": ".shopping_cart_badge" }
      ]
    },
    "inventory.addBackpack.button": {
      "contexts": ["inventory"],
      "selectors": [
        { "using": "css", "value": "[data-test=\"add-to-cart-sauce-labs-backpack\"]" }
      ]
    }
  }
}
```

### 2.2 Suite Orchestration Contract

The suite maps the base target URL, binds the authoritative CTR file, and sequences the entry test files.

**File:** `v2-demosauce/suites/suite.demosauce.json`
```json
{
  "schemaVersion": "v2",
  "suiteId": "variance-integration-suite",
  "suiteName": "Data Matrix End to End Proof",
  "resolveFrom": "..",
  "baseUrl": "[https://www.saucedemo.com](https://www.saucedemo.com)",
  "ctr": {
    "path": "ctr/ctr-demosauce.json" 
  },
  "tests": [
    {
      "id": "saucedemo-matrix-exec",
      "testRef": "tests/login.test.json"
    }
  ]
}
```

### 2.3 Test and Reusable Procedures

The foundational workflows are captured as parameterizable steps inside a reusable file, allowing the actual test file to remain purely intent-driven.

**File:** `v2-demosauce/reusables/login-foundation.json`
```json
{
  "id": "login-foundation",
  "reusable": true,
  "steps": [
    {
      "id": "nav-root",
      "action": "goto",
      "target": "/"
    },
    {
      "id": "fill-username",
      "action": "fill",
      "target": "login.username.edit",
      "value": "{{USERNAME}}"
    },
    {
      "id": "fill-password",
      "action": "fill",
      "target": "login.password.edit",
      "value": "{{PASSWORD}}"
    },
    {
      "id": "click-login",
      "action": "click",
      "target": "login.submit.button"
    }
  ]
}
```

**File:** `v2-demosauce/tests/login.test.json`
```json
{
  "id": "saucedemo-login-matrix",
  "title": "SauceDemo Conditional Boundary",
  "testDomain": "ui",
  "variance": {
    "sourceType": "JSON",
    "filePath": "login-matrix.variance.json"
  },
  "steps": [
    {
      "type": "include",
      "ref": "../reusables/login-foundation.json"
    }
  ]
}
```

### 2.4 Variance and Divergent Topology

Data variance contracts handle alternative paths, functional boundaries, and conditional action injection inside a single logical file structure.

**File:** `v2-demosauce/tests/login-matrix.variance.json`
```json
[
  {
    "id": "standard_login_only",
    "description": "Primary success path.",
    "inputs": {
      "USERNAME": "standard_user",
      "PASSWORD": "secret_sauce"
    },
    "expect": [
      { "target": "url", "matcher": "endsWith", "value": "/inventory.html" }
    ]
  },
  {
    "id": "login_and_add_to_cart",
    "description": "Divergent topology: Injects cart actions into the foundation.",
    "inputs": {
      "USERNAME": "standard_user",
      "PASSWORD": "secret_sauce"
    },
    "order": [
      { "type": "include", "ref": "../reusables/add-to-cart-extension.json" }
    ],
    "expect": [
      { "target": "url", "matcher": "endsWith", "value": "/inventory.html" },
      { "target": "inventory.cart.badge", "matcher": "assertText", "value": "1" }
    ]
  }
]
```

---

## 3. The Testergizer Engine Runtime

Execution in Testergizer runs via a decoupled, multi-stage model that completely separates structural logic validation from physical execution environments.

### 3.1 The Four Execution Engines

| Engine | Target Domain | Execution Phase Purpose | Default Execution Intent |
| :--- | :--- | :--- | :--- |
| **`testergizer`** | Model Validation | Precompiles execution plans. Resolves references, variance matrices, and CTR definitions into a flat plan before any browser opens. | `review` (Audits logical structural veracity) |
| **`playwright`** | UI Environment | Executes physical verification routines against designated web browser runtimes. | `verify` (Evaluates physical system status) |
| **`api`** | REST Network Layer | Directly processes sequential HTTP/REST API system validation contracts. | `verify` (Evaluates physical system status) |
| **`fs`** | File System Layer | Directly processes local or remote network directory state checks. | `verify` (Evaluates physical system status) |

### 3.2 CLI Flag Configurations

*   `--engine <type>` : Switches runtime execution context to `testergizer`, `playwright`, `api`, or `fs`.
*   `--debug` : Standalone flag that forces the engine to parse literal selector parameters rather than variables, bypassing the internal evaluation layer to facilitate rapid troubleshooting.
*   `--headed` : Disables default headless execution to provide a visible UI browser window during runtime validation.
*   `--headless` : The standard operating mode. Suppresses browser rendering pipelines to ensure optimal resource efficiency.
*   `--slowMo <ms>` : Injects an explicit operation delay in milliseconds. Typically applied alongside `--headed` for active monitoring.

---

## 4. API Layer Integration (Sequential State Chaining)

The REST domain treats network endpoints as core architecture structures. State variables extracted from an HTTP response payload fuel subsequent request layers.

### 4.1 API Central Target Registry (CTR)

**File:** `v2-api/ctr/endpoints.json`
```json
{
  "id": "CTR-JSON-PLACEHOLDER",
  "description": "API Targets for the JSONPlaceholder mock service",
  "domain": "REST",
  "appId": "jsonplaceholder-api", 
  "versionRange": ">= 1.0.0 < 2.0.0", 
  "endpoints": {
    "T-USER-PROFILE": {
      "url": "[https://jsonplaceholder.typicode.com/users/1](https://jsonplaceholder.typicode.com/users/1)",
      "defaultMethod": "GET"
    },
    "T-USER-POSTS": {
      "url": "[https://jsonplaceholder.typicode.com/posts](https://jsonplaceholder.typicode.com/posts)",
      "defaultMethod": "POST"
    }
  }
}
```

### 4.2 API Suite Configuration

**File:** `v2-api/suites/suite.api.json`
```json
{
  "schemaVersion": "v2",
  "suiteId": "api-sprint1",
  "suiteName": "API Sprint 1 (Isolated Target)",
  "resolveFrom": "..",
  "baseUrl": "[https://jsonplaceholder.typicode.com](https://jsonplaceholder.typicode.com)",
  "ctr": {
    "path": "ctr/endpoints.json"
  },
  "tests": [
    {
      "id": "run-get-user-data-extraction",
      "testRef": "tests/get-user-data-extraction.json"
    }
  ]
}
```

### 4.3 Sequential State Chaining Implementation

**File:** `v2-api/tests/get-user-data-extraction.json`
```json
{
  "id": "run-get-user-data-extraction",
  "name": "Verify API Sequential State Chaining",
  "testDomain": "system",
  "steps": [
    {
      "id": "step-1-extract-profile",
      "action": "api-call",
      "target": "T-USER-PROFILE",
      "method": "GET",
      "extract": [
        { "as": "capturedUserId", "path": "$.id", "transform": "number" }
      ],
      "assertions": [
        { "check": "status_code", "expected": 200 }
      ]
    },
    {
      "id": "step-2-inject-post",
      "action": "api-call",
      "target": "T-USER-POSTS",
      "method": "POST",
      "payload": {
        "title": "Chaining Proof",
        "userId": "{{capturedUserId}}"
      },
      "assertions": [
        { "check": "status_code", "expected": 201 },
        { "check": "json_path", "path": "$.userId", "expected": "{{capturedUserId}}" }
      ]
    }
  ]
}
```

---

## 5. Cross-Layer Validation (UI & File System)

The Unified Execution Thread validates end-to-end multi-domain workflows, tracking operations that transition seamlessly across the browser view and local storage tiers in a single run.

### 5.1 Multi-Domain Target Mapping (CTR)

**File:** `v2-filesystem/ctr/ctr.fs.json`
```json
{
  "id": "maestro-unified-targets",
  "description": "Unified Quality Intelligence targets spanning UI and FS domains",
  "domain": "FS, UI",
  "appId": "file-examples", 
  "versionRange": ">= 1.0.0 < 2.0.0",
  "locators": {
    "maestro-export-report-btn.locator": {
      "strategy": "firstMatch",
      "contexts": [
        "downloadPage"
      ],
      "selectors": [
        { 
          "using": "css", 
          "value": "a[href$='.txt']" 
        }
      ]
    }
  },
  "paths": {
    "maestro-downloads-dir": {
      "value": "C:/Users/Lenovo/Downloads/maestro-sandbox",
      "type": "directory"
    }
  }
}
```

### 5.2 Cross-Layer Suite Orchestration

**File:** `v2-filesystem/suites/suite.fs.json`
```json
{
  "schemaVersion": "v2",
  "suiteId": "maestro-fs-quality-suite",
  "suiteName": "Maestro Quality Intelligence FS Validations",
  "resolveFrom": "..",
  "baseUrl": "[https://the-internet.herokuapp.com](https://the-internet.herokuapp.com)",
  "ctr": {
    "path": "ctr/ctr.fs.json"
  },
  "variables": {
    "targetDownloadDir": "C:/Users/Lenovo/Downloads" 
  },
  "tests": [
    {
      "id": "run-dynamic-download",
      "testRef": "tests/dynamic-download.exec.json"
    }
  ]
}
```

### 5.3 End-to-End File Validation Architecture

This workflow cleans the sandbox layout, executes UI interaction elements to trigger an application export, intercepts filenames, and performs access authorization inside the local environment.

**File:** `v2-filesystem/tests/dynamic-download.exec.json`
```json
{
  "id": "tc-download-unknown-pdf",
  "reusable": false,
  "promise": "System correctly exports and routes generated reports to the user's filesystem",
  "testDomain": [
    "UI",
    "FS"
  ],
  "steps": [
    {
      "id": "qi-preflight-clean",
      "promise": "Sterilize the execution environment",
      "action": "fs.cleanDirectory",
      "target": "maestro-downloads-dir"
    },
    {
      "id": "goto-download-page",
      "promise": "Navigate to the export portal",
      "action": "goto",
      "target": "/download"
    },
    {
      "id": "extract-expected-filename",
      "promise": "Identify the target artifact",
      "action": "extract",
      "target": "a[href$='.txt']",
      "property": "attribute:href",
      "extractAs": "expectedFilename"
    },
    {
      "id": "trigger-artifact-download",
      "promise": "Trigger the system export",
      "action": "click",
      "target": "downloadPage.maestro-export-report-btn.locator"
    },
    {
      "type": "include",
      "ref": "../reusables/reusable-fs-download-check.json"
    }
  ]
}
```

**File:** `v2-filesystem/reusables/reusable-fs-download-check.json`
```json
{
  "id": "reusable-fs-download-check",
  "reusable": true,
  "steps": [
    {
      "id": "wait-for-artifact-short",
      "action": "fs.waitForLatestFile",
      "target": "maestro-downloads-dir",
      "value": ".txt",
      "timeoutMs": 10000,
      "extractAs": "dynamicFilePath"
    },
    {
      "id": "verify-artifact-accessibility",
      "action": "fs.checkAccessibility",
      "target": "{{dynamicFilePath}}",
      "value": true
    }
  ]
}
```

---

## 6. Telemetry Reporting & Schema Output

Testergizer maps test data parameters across multiple architecture footprints to form a single, structured sequence log.

### 6.1 Report Artifact Types

*   **HTML Dashboard View** : A human-scannable execution timeline UI. Captures page transition state snapshots immediately prior to any sub-layer handoffs (such as switching from active UI browser commands over to downstream API and File System assertions). Includes automatic media failure tracking via step-by-step trace videos and error screenshots.
*   **Machine-Readable Analytics Feed (`run.json`)** : Deep data intelligence feeds designed directly for integration with refinery engine layers (such as **AweMG**) to parse ongoing platform regression tracking.

### 6.2 Telemetry Structural Schema (`run.json`)

The structural model below illustrates the top-level parameters and tracing metadata generated at runtime.

```json
{
  "schemaVersion": "v1",
  "suiteId": "demosauce-fix-variance-automated-suite",
  "suiteName": "demosauce-fix-variance Quality Intelligence Suite",
  "runId": "e2d36c33-4d96-441c-8cc4-59a1d09f542f",
  "executionEngine": "playwright",
  "validationMode": "strict",
  "executionIntent": "verify",
  "startedAt": "2026-04-05T22:02:33.990Z",
  "endedAt": "2026-04-05T22:02:37.458Z",
  "durationMs": 3468,
  "tests": [
    {
      "instanceId": "order-item-exec_order-item_variant_w0vmun",
      "parentTestId": "order-item-exec",
      "description": "Standard user order item flow",
      "result": "passed",
      "steps": [
        {
          "id": "step_0",
          "action": "goto",
          "target": "/",
          "description": "Maps to application root.",
          "group": { "name": "Login Foundation" }
        }
        /* Sequential steps and physical fallback attempts are logged here */
      ],
      "inputs": {
        "PARAM_USERNAME": "standard_user",
        "PARAM_PASSWORD": "secret_sauce"
      }
    }
  ],
  "summary": {
    "total": 2,
    "passed": 2,
    "failed": 0,
    "valid": 2,
    "invalid": 0
  },
  "suiteStatus": "passed",
  "signalStrength": 100
}
```

> **Note on Core Observability:** Every runtime transaction logged in this structural format is accompanied by synchronous visual execution traces. This telemetry provides the definitive data stream required to confirm system correctness without resorting to speculative debugging.