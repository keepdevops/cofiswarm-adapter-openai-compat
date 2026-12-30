# cofiswarm-adapter-openai-compat

OpenAI-compatible HTTP front door for Cofiswarm: serves `/v1/chat/completions` and related endpoints as a self-supporting Go module in the larger Cofiswarm stack.

**Part of [Cofiswarm](https://keepdevops.github.io/cofiswarm-desktop/).** Author: Bret Kuhne, Coficube LLC.

## What it does

`cofiswarm-adapter-openai-compat` is a small Go binary that:

1. Loads a YAML adapter config (listen address, dispatch URL, slot-manager URL, upstream type).
2. Serves an HTTP API:
   - `GET /healthz` → `ok`
   - `GET /v1/info` → JSON of the loaded config
   - `POST /v1/chat/completions` → **stub response** today (does not call an upstream model or forward to dispatch)
3. Optionally announces presence on the Cofiswarm observer bus:
   - NATS via `COFISWARM_NATS_URL` (default off)
   - ZMQ bridge via `COFISWARM_BRIDGE_URL` (default off)
4. Shuts down on SIGINT/SIGTERM (goodbye on the bus if connected, then HTTP drain).

Intended production path (not implemented yet): `POST /v1/chat/completions` → `cofiswarm-dispatch`. The stub response includes `stub: true` and the configured `dispatch_url`.

## How it fits in Cofiswarm

Cofiswarm Go repos are self-supporting modules of a larger Go application. This module is the Type 2 / OpenAI-compatible **client surface**: external OpenAI-style clients talk to this adapter; the adapter is meant to hand work to `cofiswarm-dispatch` and related services (`slot_manager_url` is configured for that stack). Config and state follow the shared XDG layout used across Cofiswarm components (`$XDG_CONFIG_HOME/cofiswarm/...`).

## Requirements

- Go **1.25.0** or newer (see `go.mod`)
- Network access to download module deps on first build (`gopkg.in/yaml.v3`, `github.com/keepdevops/cofiswarm-observer-sdk`)
- A readable adapter YAML (see Configuration)

Optional (presence only; HTTP API runs without them):

- A NATS server if you set `COFISWARM_NATS_URL`
- A Cofiswarm zmq-bridge if you set `COFISWARM_BRIDGE_URL`

## Install / build

```bash
git clone https://github.com/keepdevops/cofiswarm-adapter-openai-compat.git
cd cofiswarm-adapter-openai-compat
make build
# equivalent: go build -o bin/cofiswarm-adapter-openai-compat ./cmd/cofiswarm-adapter-openai-compat
```

Binary: `bin/cofiswarm-adapter-openai-compat`.

## Usage

Point at the bundled standalone config (or your own YAML):

```bash
./bin/cofiswarm-adapter-openai-compat \
  -config test/standalone/config/cofiswarm/adapter-openai-compat/adapter-openai-compat.yaml
```

Or rely on XDG / env (see Configuration):

```bash
source test/scripts/env.sh   # points XDG_* at test/standalone/
./bin/cofiswarm-adapter-openai-compat
```

Verified against a running process on `:8031`:

```bash
curl -sS http://127.0.0.1:8031/healthz
# ok

curl -sS http://127.0.0.1:8031/v1/info
# JSON of loaded config fields

curl -sS -X POST http://127.0.0.1:8031/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"test","messages":[{"role":"user","content":"hi"}]}'
# {"adapter":"adapter-openai-compat","bytes":...,"dispatch_url":"http://127.0.0.1:8010","note":"forward to cofiswarm-dispatch in production","stub":true}

# Non-POST methods are rejected:
curl -sS -o /dev/null -w '%{http_code}\n' -X GET http://127.0.0.1:8031/v1/chat/completions
# 405
```

Stop with Ctrl-C (SIGINT) or SIGTERM.

### Tests

```bash
make test
# runs: build, ./test/scripts/assert-layout.sh, ./test/scripts/test-adapter-config-gate.sh

go test ./...
# unit tests for NATS route handlers in internal/bus
```

## Configuration

### Flags

| Flag | Meaning |
|------|---------|
| `-config` | Path to adapter YAML. If empty, see resolution order below. |

### Config file resolution

1. `-config` if set
2. Else `$COFISWARM_ADAPTER_CONFIG` if set
3. Else `$XDG_CONFIG_HOME/cofiswarm/adapter-openai-compat/adapter-openai-compat.yaml`  
   (if `XDG_CONFIG_HOME` unset: `~/.config/cofiswarm/adapter-openai-compat/adapter-openai-compat.yaml`)

Missing config is fatal (`log.Fatal`).

### YAML fields

Example (`test/standalone/config/cofiswarm/adapter-openai-compat/adapter-openai-compat.yaml`):

```yaml
adapter: adapter-openai-compat
listen: ":8031"
dispatch_url: http://127.0.0.1:8010
slot_manager_url: http://127.0.0.1:8013
upstream_type: openai_compat
```

| Field | Role in code today |
|-------|--------------------|
| `adapter` | Echoed in stub chat response and `/v1/info` |
| `listen` | HTTP listen address |
| `dispatch_url` | Echoed in stub chat response; **not called** |
| `slot_manager_url` | Loaded and exposed on `/v1/info` only; **not called** |
| `upstream_type` | Loaded and exposed on `/v1/info` only |

### Environment

| Variable | Effect |
|----------|--------|
| `COFISWARM_ADAPTER_CONFIG` | Override default config path when `-config` is omitted |
| `XDG_CONFIG_HOME` / `XDG_DATA_HOME` / `XDG_STATE_HOME` | Roots for config/data/state under `…/cofiswarm` (helpers in `internal/xdgpath`) |
| `COFISWARM_NATS_URL` | If set, connect and announce NATS presence / serve `swarm.observer.adapter.openai-compat.{info,health}` (failure logs and continues without presence) |
| `COFISWARM_BRIDGE_URL` | If set, start broker-free presence via observer-sdk `buspresence` |

`test/scripts/env.sh` sets `XDG_*` (and related roots) under `test/standalone/` so local runs do not touch real `~/.config`.

## Status / limitations

- **`POST /v1/chat/completions` is a stub.** It reads the body only to report `bytes`, returns `stub: true`, and does not forward to `dispatch_url` or any model upstream. `spec/README.md` notes the dispatch path as stubbed.
- **`dispatch_url` and `slot_manager_url` are configuration only** in this repo; no HTTP client calls them.
- **`/v1/info` JSON uses Go struct field names** (`Adapter`, `Listen`, …) because the config struct has YAML tags but no JSON tags.
- **NATS / bridge presence** is implemented and default-off; HTTP works without either. Live presence against a real NATS or bridge was not exercised in the commands documented above.
- Layout / config-gate tests check directory skeleton and that the standalone YAML contains `dispatch_url` / `slot_manager_url`; they do not start the server or hit HTTP.

## License

Apache License 2.0. See [LICENSE](LICENSE). Copyright 2026 Bret Kuhne, Coficube LLC.
