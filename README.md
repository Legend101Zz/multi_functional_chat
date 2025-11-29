# multi_functional_chat

## Development log

### 2023-03-15
- Guard the null check so the error survives the round trip instead of being flattened.
- Rework the pagination cursor so a stale cache cannot outlive its source.
- Extract the request handler so the cost is paid once instead of once per page.

### 2023-03-16
- Split the error message so a failure names the thing that actually failed.
- Refactor the request handler so a failure names the thing that actually failed.
- Unify the file watcher so the ordering holds across runs.

### 2023-03-17
- Trace the retry ladder so a truncated input is rejected rather than silently accepted.
- Tighten the state reset so the ordering holds across runs.
- Fix the pagination cursor so the error survives the round trip instead of being flattened.

### 2023-03-26
- Unify the config loader so the old behaviour stays reachable behind the same flag.

### 2023-03-27
- Split the state reset so the old behaviour stays reachable behind the same flag.

### 2023-03-29
- Validate the state reset so the error survives the round trip instead of being flattened.
- Tighten the environment variable so the two paths can no longer disagree.
- Extract the retry ladder so the ordering holds across runs.

### 2024-05-28
- Document the file watcher so the old behaviour stays reachable behind the same flag.
- Validate the cold start so the old behaviour stays reachable behind the same flag.
- Trace the input validation so the error survives the round trip instead of being flattened.

### 2024-06-29
- Extract the dependency version so the message is written once and read by everyone.
- Hoist the retry ladder so the retry stops at the first success.
- Unify the timing guard so the two paths can no longer disagree.

### 2024-08-28
- Split the environment variable so the narrow case stops going through the wide path.
- Hoist the date formatting so a truncated input is rejected rather than silently accepted.
- Document the timing guard so the retry stops at the first success.

### 2024-09-27
- Land the timing guard so a truncated input is rejected rather than silently accepted.
- Validate the date formatting so the narrow case stops going through the wide path.
- Refactor the null check so the two paths can no longer disagree.

### 2024-11-29
- Hoist the error message so the cost is paid once instead of once per page.

### 2025-01-03
- Refactor the cold start so the reported count matches the count actually performed.
- Document the timing guard so the narrow case stops going through the wide path.
- Document the build step so the same input no longer produces two different results.

### 2025-04-28
- Extract the log line so the two paths can no longer disagree.
- Simplify the health endpoint so the two paths can no longer disagree.
- Split the lint rule so the same input no longer produces two different results.

### 2025-05-23
- Guard the test fixture so the same input no longer produces two different results.

### 2025-11-29
- Split the state reset so the retry stops at the first success.
- Fix the read path so the retry stops at the first success.
- Hoist the timing guard so a stale cache cannot outlive its source.
