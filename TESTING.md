# Test report

Tested by **Chaitanya Dhamdhere** on 2026-12-02, from this repository's own code.

| | |
|---|---|
| Machine | macOS 27.2.1, Apple Silicon (arm64) |
| Toolchain | Node v24.14.0, Go go1.26.3, Python 3.12 (uv), npm 11.9.0 |
| Overall | **All tests passed** |

## Results

| Step | Result | Time | Command |
|---|---|---|---|
| install | PASS | 13s | `npm ci --no-audit --no-fund` |
| test | PASS | 6s | `npm test 2>&1 \| tail -20` |

## What this means

`npm ci` and `npm test` pass; the suite finishes with its coverage report (tools, middleware, utilities).

## Output

<details><summary>install — PASS</summary>

```text
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
added 365 packages in 12s
```

</details>

<details><summary>test — PASS</summary>

```text
  deployer.js                          |   80.58 |    60.34 |   85.71 |   80.58 | ...90-897,899-904 
  helpers.js                           |   96.47 |    89.83 |     100 |   96.47 | ...76-277,311-312 
  source-processor.js                  |     100 |    88.88 |     100 |     100 | 69                
  universal-maker.js                   |   92.81 |    70.58 |     100 |   92.81 | ...47-148,150-151 
 cloud-run-mcp/lib/middleware          |     100 |      100 |     100 |     100 |                   
  oauth.js                             |     100 |      100 |     100 |     100 |                   
 cloud-run-mcp/lib/util                |   91.11 |    84.09 |     100 |   91.11 |                   
  archive.js                           |   86.53 |     87.5 |     100 |   86.53 | ...73,84-85,98-99 
  artifacts.js                         |   89.41 |    66.66 |     100 |   89.41 | ...54-155,182-188 
  helpers.js                           |   94.07 |    87.71 |     100 |   94.07 | ...52-257,261-262 
 cloud-run-mcp/tools                   |   79.36 |    55.35 |    92.3 |   79.36 |                   
  register-tools.js                    |   78.75 |     53.7 |     100 |   78.75 | ...94-597,622-630 
  tools.js                             |    87.5 |      100 |      50 |    87.5 | 42-47             
---------------------------------------|---------|----------|---------|---------|-------------------
```

</details>


## Agent Stack guide check

`@google-cloud/cloud-run-mcp` exists on npm (1.13.0); the MCP config matches the README; it ships a gemini-extension.json.
