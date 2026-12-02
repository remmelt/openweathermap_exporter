# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Prometheus exporter that polls the OpenWeatherMap "current weather" API for one location and exposes the result as gauges at `/metrics`. All code is in `cmd/openweathermap-exporter/main.go`. The layout (`cmd/<name>/` for the binary, `internal/` for library code) and the tooling are copied from the sibling repo `../tplink-plug-exporter`. Keep the two in step.

## Commands

The toolchain (Go, golangci-lint, govulncheck, actionlint, zizmor, lefthook, ...) is pinned in `.mise/config.toml` and locked in `.mise/mise.lock`. CI installs it with `--locked`, so after changing a tool version run `mise lock` and commit the lock file.

```bash
mise install          # install pinned tools (also installs lefthook git hooks)
mise run build        # go build ./...
mise run lint         # golangci-lint run (config: .golangci.yml)
mise run test         # go test -race ... -coverprofile cover.out
go test -run TestName ./cmd/openweathermap-exporter   # single test
mise run vulncheck    # govulncheck ./...
mise exec -- actionlint && mise exec -- zizmor .github/workflows   # workflow lint, as CI does

go build -o openweathermap-exporter ./cmd/openweathermap-exporter
OWM_API_KEY=... OWM_LOCATION=London,UK SERVER_PORT=2112 ./openweathermap-exporter
curl -s localhost:2112/metrics | grep openweathermap
```

CI also fails if `go mod tidy` changes `go.mod`/`go.sum`.

There are no tests yet. The first poll happens only after one `pollingInterval` (30s), because `time.Tick` does not fire right away. Until then the `openweathermap_*` series are absent.

## Architecture

- **Config**: the `Config` struct is parsed from the environment with `github.com/caarlos0/env` (v3, the import path has no `/vN` suffix). `OWM_API_KEY` is required, `OWM_LOCATION` defaults to `Amsterdam,NL`, and `SERVER_PORT` defaults to `2112`. `pollingInterval` (30s) and `requestTimeout` (10s) are unexported fields hard-coded in the global `cfg`, so they can't be set from the environment.
- **Polling**: `loadMetrics(ctx, location)` starts a goroutine. On each tick it builds a new `http.Client` and an `owm.NewCurrent("C", "en", ...)` client (metric units), calls `CurrentByName`, and sets each gauge. Errors go to the returned channel, which `main` drains and logs. Polling continues after errors, and the gauges keep their last values.
- **Metrics**: package-level `GaugeVec`s created with `promauto`, which registers them automatically, so don't call `prometheus.Register` as well. They use the `namespace` constant and are labelled `locationLabel`. To add a metric, declare it in the `var` block and set it in the `loadMetrics` loop.
- `dewpoint_temperature_celsius` is not provided by the API. The exporter derives it with the simple approximation `T - (100 - RH)/5`.
- `rain` comes from `w.Rain.ThreeH` (3-hour accumulation).

## Build, release and CI

- `Dockerfile`: a multi-stage build that copies only `go.mod`/`go.sum`, `cmd/openweathermap-exporter/`, compresses the binary with UPX, and runs on `distroless/static:nonroot`. `GO_VERSION` is a required build arg (CI passes `mise config get tools.go`). If you add an `internal/` tree, add `COPY internal/ internal/` back to the Dockerfile.
- `.github/workflows/ci.yaml`: lint, test plus tidiness check, govulncheck, a GoReleaser snapshot and workflow lint, gated by a single "Build Success" job.
- `release-please.yaml`: release-please (config in `release-please-config.json` and `.release-please-manifest.json`) opens release PRs and writes `CHANGELOG.md` from Conventional Commits. Use `feat:` / `fix:` / `chore:` style commit messages. Tags have a `v` prefix (`include-v-in-tag: true`), as Go module versions require.
- `release.yaml`: on push to `main` and on release, builds and pushes a signed multi-arch image to `ghcr.io/<repo>`. On a published release it also runs `goreleaser.yaml` (config: `.goreleaser.yaml`) to attach binaries and SBOMs.
- `renovate.yaml` triggers the org-level Renovate workflow in `haraldkoch/.github`. Renovate config is in `.renovaterc.json5`. The release and renovate workflows need the `BOT_CLIENT_ID` / `BOT_APP_PRIVATE_KEY` secrets and the `BOT_USERNAME` variable.
