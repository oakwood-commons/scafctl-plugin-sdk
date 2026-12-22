---
description: "Go testing conventions for scafctl-plugin-sdk: table-driven tests, testify/assert, benchmarks, race detection, and coverage. Use when writing or editing Go test files."
applyTo: "**/*_test.go"
---

# Go Testing Conventions

## Framework

- Use standard `go test` with **table-driven tests**
- Use `testify/assert` for assertions
- Place mocks in `mock.go` files

## Race Detection

Always run with the `-race` flag:

~~~bash
go test -race ./...
~~~

## Coverage

~~~bash
go test -cover ./...
~~~

### Coverage Targets

| Code Type | Target |
|-----------|--------|
| Core packages (`plugin/`, `provider/`, `auth/`) | 80%+ |
| Helpers (`schemahelper/`, `testutil/`, `plugintest/`) | 70%+ |
| Generated code (`proto/`) | Exclude |

### Patch Coverage (CRITICAL)

Every PR must have **70%+ patch coverage** (percentage of new/changed lines covered by tests). This is enforced by Codecov.

- When adding new code, write tests for it in the same PR
- Never submit a new file with 0% coverage; at minimum test the happy path and one error path
- If a function is hard to test, extract the core logic into a helper function and test that

## Verification

After any change to Go files, run the full local CI action and confirm it passes:

~~~bash
scafctl run action ci
~~~

This runs `format-check`, `golangci-lint`, unit and `TestIntegration_*` gRPC tests with `-race` and `-shuffle=on`, and `go build ./...`.
Do not consider a change complete until `scafctl run action ci` exits 0.

Full integration and race runs take longer than single-package unit tests. Follow these rules:

1. Run `scafctl run action ci` once when validating a complete set of changes, not on every small edit
2. To run only the gRPC integration suite with `-race`, use `scafctl run action test-integration`
3. For fast iterative development, run targeted unit tests: `go test ./provider/...`

## Benchmarks

Add benchmark tests for performance-sensitive code:

~~~go
func BenchmarkMyFeature(b *testing.B) {
    b.ReportAllocs()
    b.ResetTimer()

    for b.Loop() {
        // benchmark code
    }
}
~~~
