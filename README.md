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
