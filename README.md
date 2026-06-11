# Grafana Stack on Railway (Grafana + Prometheus + Loki + Alloy)

A complete, pre-wired observability stack for Railway with four integrated services:

- **Grafana**: The open-source analytics and visualization platform
- **Prometheus**: Time-series database for metrics collection and alerting
- **Loki**: Horizontally-scalable log aggregation system
- **Alloy**: Grafana's OpenTelemetry collector — the single ingest endpoint for your apps

Instead of running Promtail (logs only) or pointing every app at a different backend, your applications send **all telemetry over OTLP to Alloy**, which routes it to the right place:

```
                        ┌──────────► Loki (logs) ◄──────┐
your apps ──OTLP──► Alloy                               Grafana
  (gRPC :4317 /         └──► Prometheus (metrics) ◄─────┘
   HTTP :4318)                    ▲
                                  └── scrapes /metrics targets too
```

Traces are intentionally out of scope (no Tempo). If you need tracing later, add a Tempo service and a traces pipeline in `alloy/config.alloy`.

## Key Features

- **Pre-configured integration**: Grafana ships with Prometheus and Loki datasources already provisioned.
- **Single OTLP endpoint**: Point any OpenTelemetry SDK at Alloy and logs/metrics land in the right backend automatically.
- **Persistent storage**: All services use volumes so data survives redeploys.
- **Version control**: Pin each service's Docker image independently via the `VERSION` build argument.
- **Customizable**: Each service has its own directory with a `dockerfile` and config file — fork and edit anything.

## Local Development

```sh
docker compose up --build
```

| Service | URL |
|---------|-----|
| Grafana | http://localhost:3000 (admin / yourpassword123) |
| Prometheus | http://localhost:9090 |
| Loki | http://localhost:3100 |
| Alloy UI | http://localhost:12345 |
| OTLP ingest | grpc://localhost:4317, http://localhost:4318 |

## Deploying to Railway

Each top-level directory is one Railway service. For each of `grafana`, `prometheus`, `loki`, and `alloy`:

1. Create a new service from this repository.
2. Set the service's **Root Directory** to the matching directory (e.g. `/alloy`). Railway will build from the `dockerfile` inside it.
3. Attach a **volume** (mount paths below).
4. Set the environment variables below.

### Volumes

| Service | Volume mount path |
|---------|-------------------|
| Grafana | `/var/lib/grafana` |
| Prometheus | `/prometheus` |
| Loki | `/loki` |
| Alloy | `/var/lib/alloy/data` |

### Environment Variables

**Grafana**

| Variable | Description | Example |
|----------|-------------|---------|
| `GF_SECURITY_ADMIN_USER` | Admin username | `admin` |
| `GF_SECURITY_ADMIN_PASSWORD` | Admin password | generate a secret |
| `GF_DEFAULT_INSTANCE_NAME` | Instance name | `Grafana on Railway` |
| `GF_INSTALL_PLUGINS` | Comma-separated plugin list | `grafana-clock-panel` |
| `LOKI_INTERNAL_URL` | Internal Loki URL | `http://${{loki.RAILWAY_PRIVATE_DOMAIN}}:3100` |
| `PROMETHEUS_INTERNAL_URL` | Internal Prometheus URL | `http://${{prometheus.RAILWAY_PRIVATE_DOMAIN}}:9090` |

**Alloy**

| Variable | Description | Example |
|----------|-------------|---------|
| `LOKI_INTERNAL_URL` | Where Alloy pushes logs | `http://${{loki.RAILWAY_PRIVATE_DOMAIN}}:3100` |
| `PROMETHEUS_INTERNAL_URL` | Where Alloy remote-writes metrics | `http://${{prometheus.RAILWAY_PRIVATE_DOMAIN}}:9090` |

**Loki / Prometheus** need no required variables.

All four services support an optional `VERSION` build argument to pin the image tag:

| Service | Default `VERSION` |
|---------|-------------------|
| Grafana | `12.0.2` |
| Prometheus | `v3.4.1` |
| Loki | `3.5` |
| Alloy | `v1.9.2` |

## Connecting Your Applications

### Send logs & metrics via OpenTelemetry (recommended)

In your application's Railway service, reference Alloy's private domain:

```
OTEL_EXPORTER_OTLP_ENDPOINT=http://${{alloy.RAILWAY_PRIVATE_DOMAIN}}:4318
```

Then use any OpenTelemetry SDK (or a logger with an OTLP transport, e.g. LogTape, pino-opentelemetry-transport, the OTel log appenders). Logs appear in Loki labeled with `service_name`; metrics appear in Prometheus.

- HTTP OTLP (port `4318`) paths: `/v1/logs` and `/v1/metrics`
- gRPC OTLP: port `4317`

### Scrape metrics with Prometheus

If your app exposes a `/metrics` endpoint instead, add a scrape job in `prometheus/prometheus.yml`:

```yaml
scrape_configs:
  - job_name: 'my-api'
    static_configs:
      - targets: ['my-api.railway.internal:8080']
```

### Push logs directly to Loki

Anything that speaks the Loki push API can also skip Alloy and write to
`http://<loki-private-domain>:3100/loki/api/v1/push` — for example
[Locomotive](https://railway.com/template/jP9r-f), which forwards Railway
service logs to Loki with no code changes.

## Project Structure

```
├── alloy/         # OTLP collector: receives logs/metrics, routes to Loki/Prometheus
│   ├── config.alloy
│   └── dockerfile
├── grafana/       # Dashboards & visualization, datasources pre-provisioned
│   ├── datasources/datasources.yml
│   └── dockerfile
├── loki/          # Log storage
│   ├── loki.yml
│   └── dockerfile
├── prometheus/    # Metrics storage (remote write receiver enabled for Alloy)
│   ├── prometheus.yml
│   └── dockerfile
└── docker-compose.yml  # local development
```

## Additional Resources

- [Grafana Documentation](https://grafana.com/docs/grafana/latest/)
- [Alloy Documentation](https://grafana.com/docs/alloy/latest/)
- [Loki Documentation](https://grafana.com/docs/loki/latest/)
- [Prometheus Documentation](https://prometheus.io/docs/introduction/overview/)

---

Inspired by [MykalMachon/railway-grafana-stack](https://github.com/MykalMachon/railway-grafana-stack).
