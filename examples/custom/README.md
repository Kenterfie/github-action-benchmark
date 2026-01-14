# Custom Benchmark Example

This example demonstrates how to use the `custom` tool type with the github-action-benchmark action.

## Using the "custom" type

The `custom` tool type allows you to define per-benchmark configuration, including:
- **Direction**: Whether bigger or smaller values are better (via `isBiggerBetter` field)
- **Thresholds**: Optional min/max thresholds for each benchmark

This is useful when you have benchmarks with mixed directions (e.g., some measuring throughput where bigger is better, and some measuring latency where smaller is better).

## Running this example

1. Create a JSON file with your benchmark results (e.g., `benchmark-results.json`):

```json
[
    {
        "name": "API Throughput",
        "unit": "req/s",
        "value": 150,
        "isBiggerBetter": true,
        "minThreshold": 100,
        "maxThreshold": 200,
        "range": "±5"
    },
    {
        "name": "Response Time",
        "unit": "ms",
        "value": 45,
        "isBiggerBetter": false,
        "maxThreshold": 100,
        "extra": "p99 latency"
    },
    {
        "name": "Memory Usage",
        "unit": "MB",
        "value": 512,
        "isBiggerBetter": false,
        "range": "±10"
    }
]
```

2. In your GitHub workflow, use the action with the `custom` tool:

```yaml
- name: Run benchmarks
  run: |
    # Your benchmark script here
    node benchmark.js > benchmark-results.json

- name: Store benchmark result
  uses: benchmark-action/github-action-benchmark@v1
  with:
    name: My Project Benchmarks
    tool: 'custom'
    output-file-path: benchmark-results.json
    github-token: ${{ secrets.GITHUB_TOKEN }}
    auto-push: true
```

## Field Descriptions

### Required fields:
- `name`: The name of the benchmark
- `value`: The numeric benchmark result
- `unit`: The unit of measurement (e.g., "req/s", "ms", "MB")

### Optional fields:
- `isBiggerBetter` (boolean): Whether bigger values are better. Defaults to `false` if not specified.
  - `true`: Higher values indicate better performance (e.g., throughput, requests/sec)
  - `false`: Lower values indicate better performance (e.g., latency, memory usage)
  
- `minThreshold` (number): Minimum acceptable value. Can be used for alerting on values below this threshold.

- `maxThreshold` (number): Maximum acceptable value. Can be used for alerting on values above this threshold.

- `range` (string): Represents the variance/standard deviation of the measurement (e.g., "±5", "3%")

- `extra` (string): Additional context information displayed in tooltips on the benchmark chart. Supports newlines.

## Advantages over legacy custom types

The `custom` type is more flexible than the legacy `customBiggerIsBetter` and `customSmallerIsBetter` types:

- **Mixed Directions**: Handle benchmarks with different directions in a single JSON file
- **Per-benchmark Configuration**: Each benchmark can have its own settings
- **Thresholds**: Define min/max thresholds on a per-benchmark basis

For simple cases where all benchmarks have the same direction, you can still use the legacy types.

