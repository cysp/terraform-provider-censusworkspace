# Development

Use the official golangci-lint release matching `.golangci-lint-version` for local and CI checks.

```sh
golangci-lint config verify
golangci-lint run
golangci-lint fmt --diff
go test ./...
```

`golangci-lint fmt` applies formatting changes. The separate format check also covers files excluded from the normal build.

The [govulncheck workflow](.github/workflows/govulncheck.yml) runs on pull requests
and pushes to `main`. Run it on demand with `gh workflow run govulncheck.yml`,
or run its pinned `go run` command at the repository root for a local scan.
