# Contributing to scafctl-plugin-sdk

Thank you for your interest in contributing!

## Development

### Prerequisites

- Go 1.27+
- [scafctl](https://github.com/oakwood-commons/scafctl) (for running repository actions defined in `actions.yaml`)
- [golangci-lint](https://golangci-lint.run/) v2.15.0+
- [protoc](https://grpc.io/docs/protoc-installation/), `protoc-gen-go`, and `protoc-gen-go-grpc` (for proto regeneration)

### Build, Lint, and Test Actions

Repository tasks live in root `actions.yaml` and run with `scafctl run action <name>`:

~~~bash
scafctl run action build             # Compile all packages (go build ./...)
scafctl run action test              # Run unit and integration tests (-race -shuffle=on)
scafctl run action test-integration  # Run gRPC integration tests (-race)
scafctl run action test-cover        # Generate atomic coverage into cover/cover.out
scafctl run action format-check      # Verify gofmt -s formatting
scafctl run action lint              # Run golangci-lint run ./...
scafctl run action lint-fix          # Run golangci-lint run --fix ./...
scafctl run action vulncheck         # Run govulncheck ./...
scafctl run action bench             # Run benchmarks with allocation stats
scafctl run action clean             # Remove dist/, cover/, and coverage.out
scafctl run action ci                # Full local gate: format-check, lint, test, build
~~~

You can also run standard Go toolchain commands directly:

~~~bash
go build ./...
go test -race -shuffle=on -count=1 ./...
~~~

After editing `actions.yaml`, validate the solution definition:

~~~bash
scafctl validate -f actions.yaml
~~~

### Proto Regeneration

The proto definitions live in `plugin/proto/`. To regenerate:

~~~bash
scafctl run action proto
~~~

Or directly with `protoc`:

~~~bash
protoc --go_out=. --go_opt=paths=source_relative \
       --go-grpc_out=. --go-grpc_opt=paths=source_relative \
       plugin/proto/plugin.proto
~~~

## Commits

Use [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/#specification).
All commits must be signed (`-S`) and include DCO sign-off (`-s`).

## Coordination with scafctl

This SDK is the shared contract between scafctl (host) and plugin binaries.
Changes to interfaces or proto definitions must be coordinated with the
[scafctl](https://github.com/oakwood-commons/scafctl) repository.

## License

By contributing, you agree that your contributions will be licensed under the
Apache License 2.0.
