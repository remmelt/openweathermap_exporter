# Openweather exporter for prometheus

Exporter for openweather API

## Quickstart

Create an API key from https://openweathermap.org/.

Build the binary (or use `mise run build`; see `.mise/config.toml` for the pinned toolchain):

```
go build -o openweathermap-exporter ./cmd/openweathermap-exporter
SERVER_PORT=2112 OWM_LOCATION=LONDON,UK  OWM_API_KEY=apikey ./openweathermap-exporter
```

Then add the scraper in prometheus

```
scrape_configs:
  - job_name: 'weather'

    # Scrape is configured for free usage.
    scrape_interval: 60s

    # Port is not yet configurable
    static_configs:
      - targets: ['localhost:2112']
```

## With Docker

The image is a multistage build on a distroless base. Release images are published to `ghcr.io/haraldkoch/openweathermap-exporter`. To build it yourself:

```
docker build --build-arg GO_VERSION=1.27.4 -t ows .
docker run --rm -e SERVER_PORT=2112 -e OWM_LOCATION=LONDON,UK  -e OWM_API_KEY=apikey -p 2112:2112 ows
```
