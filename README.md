# SRE Agent Forwarder

A small, self-contained Go agent that connects your private monitoring stack to
the SRE Agent platform over a single **outbound** WebSocket. The platform never
connects in to your network, the forwarder dials out and proxies
allow-listed requests (Prometheus, Loki, Grafana, …) back through the tunnel.

> Releases and the container image are published here automatically from the
> main application's CI. The source lives in the SRE Agent monorepo.

## Install

### Docker or Kubernetes (recommended)

```bash
docker run --rm \
  -e SRE_SERVER_URL="wss://sreagent.app/agent/websocket" \
  -e SRE_API_KEY="sre_ak_..." \
  -e SRE_AGENT_NAME="prod-forwarder" \
  -e SRE_ALLOWED_TARGETS="http://prometheus:9090,http://loki:3100,http://grafana:3000" \
  ghcr.io/segfaultpw/sre-agent-forwarder:latest
```

Pin a version instead of `:latest` for production:
`ghcr.io/segfaultpw/sre-agent-forwarder:0.1.0`.

### Binary

Download the binary for your OS/arch from the
[latest release](https://github.com/segfaultpw/sre-agent-forwarder/releases/latest)
(verify against `checksums.txt`), then:

```bash
chmod +x sre-agent-forwarder_*_linux_amd64
./sre-agent-forwarder_*_linux_amd64 --config config.yaml
./sre-agent-forwarder_*_linux_amd64 --version
```

## Configuration

Configure via a YAML file (`--config`) and/or environment variables. **Env
vars override the file**, so you can ship a base config and override secrets at
runtime.

| Setting              | Env var               | Required | Notes                                           |
| -------------------- | --------------------- | -------- | ----------------------------------------------- |
| `server_url`         | `SRE_SERVER_URL`      | yes      | `wss://…/agent/websocket`                       |
| `api_key`            | `SRE_API_KEY`         | yes      | from Settings → API Keys                        |
| `agent_name`         | `SRE_AGENT_NAME`      | yes      | unique per agent                                |
| `mode`               | `SRE_MODE`            | no       | `tunnel` \| `forwarder` \| `both`               |
| `allowed_targets`    | `SRE_ALLOWED_TARGETS` | no       | comma-separated URL prefixes; empty = allow all |
| `log_level`          | `SRE_LOG_LEVEL`       | no       | `debug` \| `info` \| `warn` \| `error`          |
| `labels`             | -                     | no       | map, file only (organize/filter agents)         |
| `heartbeat_interval` | -                     | no       | default `15s`                                   |
| `reconnect_interval` | -                     | no       | default `5s`, backs off to 60s                  |

Example `config.yaml`:

```yaml
server_url: "wss://sreagent.app/agent/websocket"
api_key: "sre_ak_your_key_here"
agent_name: "production-agent"
mode: tunnel
labels:
  env: production
  region: us-east-1
allowed_targets:
  - "http://prometheus:9090"
  - "http://loki:3100"
log_level: info
```

> **Security:** set `allowed_targets` in production. With it empty the agent
> will proxy to any URL the platform asks for; the allow-list scopes the
> forwarder to exactly the backends you intend to expose.

## How it works

1. Dials `server_url` and authenticates with `api_key`, announcing its
   `agent_name`, `mode`, `labels`, and `allowed_targets`.
2. Keeps the connection alive with heartbeats; reconnects with backoff.
3. On a `proxy_request`, forwards the HTTP call to the (allow-listed) target
   and streams the response back over the tunnel.

## Verifying the image

```bash
docker pull ghcr.io/segfaultpw/sre-agent-forwarder:latest
docker run --rm ghcr.io/segfaultpw/sre-agent-forwarder:latest --version
```
