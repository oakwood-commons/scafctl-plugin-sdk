# AGENTS.md

Agent guide for `oakwood-commons/scafctl-plugin-sdk`, the lightweight Go SDK providing shared types, interfaces, gRPC contracts, and contract-testing helpers for `scafctl` provider and auth-handler plugins.

## Commands

Repository tasks live in root `actions.yaml`. Run them with `scafctl run action <name>`:

~~~bash
scafctl run action build             # Compile all packages (go build ./...)
scafctl run action test              # Run unit and integration tests with -race and -shuffle=on
scafctl run action test-integration  # Run TestIntegration_* gRPC tests with -race
scafctl run action test-cover        # Run tests with atomic coverage into cover/cover.out
scafctl run action format-check      # Fail if any Go file needs gofmt -s
scafctl run action lint              # Run golangci-lint run ./...
scafctl run action lint-fix          # Run golangci-lint run --fix ./...
scafctl run action vulncheck         # Run govulncheck ./...
scafctl run action bench             # Run benchmarks with memory allocation stats
scafctl run action proto             # Regenerate protobuf/gRPC bindings from plugin/proto/plugin.proto
scafctl run action clean             # Remove dist/, cover/, coverage.out
scafctl run action ci                # Full local gate: format-check, lint, test, build
~~~

Validate `actions.yaml` after editing it:

~~~bash
scafctl validate -f actions.yaml
~~~

## Package Layout

- `plugin/`: Core plugin framework (`ProviderPlugin`, `AuthHandlerPlugin`, `AuthGroupsProvider`), gRPC servers and clients, `Serve()` / `ServeAuthHandler()`, `HostServiceClient`, and `SecretRef`.
- `plugin/proto/`: `plugin.proto` definition and generated protobuf/gRPC bindings (`*.pb.go`).
- `plugintest/`: Concurrency-safe in-memory `FakeHostService` and `NewFakeHostClient` over `bufconn` for host callback contract tests.
- `provider/`: Provider types (`Descriptor`, `OperationDescriptor`, `Output`, `Capability`), context helpers, and descriptor validation.
- `provider/schemahelper/`: JSON Schema builder helpers (`ObjectSchema`, `StringProp`, `IntProp`, etc.).
- `auth/`: Auth handler types (`Flow`, `Capability`, `Claims`, `Token`, `Status`, `HandlerMetadata`) and profile context helpers.
- `testutil/`: `MockProviderPlugin` for integration tests.
- `examples/`: Runnable example plugins (`echo`, `multicluster`, `staticauth`).
- `actions.yaml`: Root `scafctl` Solution defining local and CI tasks.
- `.github/workflows/ci.yaml`: Calls `oakwood-commons/.github/.github/workflows/go-ci.yml@v1` (`CI / DCO`, `CI / Lint`, `CI / Test`).
- `.github/workflows/release.yml`: Tag-triggered verification and `git-cliff` GitHub Release workflow.
- `.github/workflows/benchmark.yml`: Pull-request `Benchmark Comparison` workflow.

## Key Invariants

- **Minimal dependency footprint**: Keep the SDK lightweight and plugin-side only -- never add CEL, OpenTelemetry, Cobra, secrets backends, or host-only packages.
- **Wire and caller backward compatibility**: Host (`scafctl`) and plugin binaries upgrade independently. Adding methods to `ProviderPlugin` or `AuthHandlerPlugin` is a breaking change, proto field numbers in `plugin/proto/plugin.proto` must never be renumbered, and optional extensions must degrade gracefully (for example gRPC `Unimplemented` fallbacks and legacy `Configure*` fallbacks alongside per-RPC settings/profile context).
- **Logging and stdio framing safety**: Library code must log exclusively via `logr.FromContextOrDiscard(ctx)` (never write directly to stdout/stderr, which corrupts `go-plugin` stdio framing) and must never log secret or token values.
- **Formatting, lint, and vulnerability hygiene**: Keep all Go code `gofmt -s` clean, pass `golangci-lint` (`.golangci.yml`), `go mod tidy` with zero diff, and `govulncheck ./...` with zero reachable vulnerabilities.
- **Testing**: Write table-driven tests using `testify`, keep tests `-race`-clean, and maintain 70%+ patch coverage on new or changed code.

## Commits and PRs

- Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
- Every commit must include both DCO sign-off (`-s`) and a cryptographic signature (`-S`): `git commit -s -S`.
- Keep all code, comments, docs, and examples strictly public open-source content.
- Required pull request checks are `CI / DCO`, `CI / Lint`, and `CI / Test`.
- Follow `REVIEW.md` for code review criteria.
