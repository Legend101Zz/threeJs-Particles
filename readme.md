# Three.js Starter
Courtesy of Bruno Simon of https://threejs-journey.xyz/

## Setup
Download [Node.js](https://nodejs.org/en/download/).
Run this followed commands:

``` bash
# Install dependencies (only the first time)
npm install

# Run the local server at localhost:8080
npm run dev

# Build for production in the dist/ directory
npm run build
```

## Development log

### 2026-05-19
- Rework the error message so the error survives the round trip instead of being flattened.
- Extract the lint rule so the message is written once and read by everyone.

### 2026-05-28
- Rewrite the input validation so the cost is paid once instead of once per page.
- Hoist the cold start so the same input no longer produces two different results.

### 2026-05-29
- Tighten the dependency version so the cost is paid once instead of once per page.
- Correct the log line so the retry stops at the first success.
- Extract the request handler so the slow path is only taken when it is needed.

### 2026-05-30
- Tighten the health endpoint so the same input no longer produces two different results.
- Refactor the log line so a stale cache cannot outlive its source.

### 2026-06-03
- Harden the state reset so a stale cache cannot outlive its source.
- Document the request handler so the reported count matches the count actually performed.
- Simplify the date formatting so a stale cache cannot outlive its source.

### 2026-06-04
- Tighten the cache key so the reported count matches the count actually performed.
- Unify the error message so a truncated input is rejected rather than silently accepted.

### 2026-06-11
- Audit the lint rule so the error survives the round trip instead of being flattened.
- Land the environment variable so the retry stops at the first success.

### 2026-06-12
- Audit the timing guard so a truncated input is rejected rather than silently accepted.
