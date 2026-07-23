---
sidebar_position: 18
title: "Monitor Hermes with InfluxDB & Grafana"
description: "Deploy InfluxDB 3 Core and Grafana with Docker, verified against current InfluxData/Grafana docs, and wire Hermes' observer hooks into a self-hosted metrics dashboard"
---

# Monitor Hermes with InfluxDB & Grafana

This guide deploys a self-hosted metrics stack — [InfluxDB 3 Core](https://docs.influxdata.com/influxdb3/core/) (time-series storage) and [Grafana](https://grafana.com/docs/grafana/latest/) (dashboards) — and wires it into Hermes' [observer hooks](https://github.com/NousResearch/hermes-agent/blob/main/docs/observability/README.md) so you can chart token usage, tool-call latency, and error rates over time, with no third-party SaaS involved.

:::info Where this fits
Hermes already ships bundled hook-based observability plugins — **Langfuse** for trace-style debugging and **NeMo Relay** for trajectory export. InfluxDB + Grafana is a different job: numeric time-series *metrics* with your own retention, aggregation, and dashboards. See [Hermes Observer Hooks](https://github.com/NousResearch/hermes-agent/blob/main/docs/observability/README.md) for the underlying hook contract both approaches build on.
:::

## Prerequisites

- Docker Engine + the Docker Compose plugin (`docker compose version`)
- Hermes Agent installed
- About 15 minutes

## Step 1: Deploy InfluxDB 3 Core and Grafana

Create `docker-compose.monitoring.yml` (a separate file from Hermes' own `docker-compose.yml` — this stack is optional infrastructure, not part of the gateway):

```yaml
name: hermes-monitoring
services:
  influxdb3-core:
    image: influxdb:3-core
    container_name: influxdb3-core
    restart: unless-stopped
    ports:
      - "8181:8181"
    command:
      - influxdb3
      - serve
      - --node-id=node0
      - --object-store=file
      - --data-dir=/var/lib/influxdb3/data
      - --plugin-dir=/var/lib/influxdb3/plugins
    volumes:
      - influxdb3-data:/var/lib/influxdb3/data
      - influxdb3-plugins:/var/lib/influxdb3/plugins

  grafana:
    image: grafana/grafana
    container_name: grafana
    restart: unless-stopped
    ports:
      - "3000:3000"
    volumes:
      - grafana-storage:/var/lib/grafana

volumes:
  influxdb3-data:
  influxdb3-plugins:
  grafana-storage:
```

Notes verified against current InfluxData/Grafana docs (July 2026):

- `influxdb:3-core` is InfluxData's official, current OSS image for InfluxDB 3 Core (the successor to the 1.x/2.x line). `3-core` always resolves to the latest 3.x release — InfluxData's own docs flag that starting **September 15, 2026** the plain `latest` tag on the `influxdb` image switches to point at 3 Core, so pin a specific release (e.g. `influxdb:3.10-core`) if you need reproducible upgrades.
- `grafana/grafana-oss` is no longer updated as of Grafana 12.4.0 — use `grafana/grafana` (still the free OSS edition) instead.

Bring the stack up:

```bash
docker compose -f docker-compose.monitoring.yml up -d
docker compose -f docker-compose.monitoring.yml ps
```

Grafana is now on `http://localhost:3000` (default login `admin` / `admin`, which it will ask you to change) and InfluxDB's HTTP API is on `http://localhost:8181`.

Because Hermes' own `docker-compose.yml` runs the `gateway` and `dashboard` services with `network_mode: host`, a Hermes plugin running inside those containers can reach InfluxDB at `http://localhost:8181` too, with no extra Docker networking needed.

## Step 2: Create a database and an admin token

InfluxDB 3 Core has no auth enforced until you create your first admin token. Create one, then use it to create a database for Hermes' metrics:

```bash
# Creates and prints an admin token — InfluxDB shows the raw token exactly once
docker exec influxdb3-core influxdb3 create token --admin --format json
```

Copy the `token` value from the output, then use it for subsequent CLI calls via the `INFLUXDB3_AUTH_TOKEN` environment variable:

```bash
export INFLUXDB3_AUTH_TOKEN="<paste the token here>"

docker exec -e INFLUXDB3_AUTH_TOKEN="$INFLUXDB3_AUTH_TOKEN" \
  influxdb3-core influxdb3 create database hermes_metrics
```

Store the token somewhere durable (a password manager, or `~/.hermes/.env` as shown in Step 5) — InfluxDB does not let you retrieve it again later.

## Step 3: Verify with a manual write and query

```bash
# Write one point using line protocol
curl -v "http://localhost:8181/api/v3/write_lp?db=hermes_metrics" \
  --header "Authorization: Bearer $INFLUXDB3_AUTH_TOKEN" \
  --data-raw "smoke_test,source=curl value=1"

# Read it back with SQL
curl --get "http://localhost:8181/api/v3/query_sql" \
  --header "Authorization: Bearer $INFLUXDB3_AUTH_TOKEN" \
  --data-urlencode "db=hermes_metrics" \
  --data-urlencode "q=SELECT * FROM smoke_test"
```

A `204` on the write and a JSON row back from the query confirm InfluxDB is healthy and reachable.

## Step 4: Add InfluxDB as a Grafana data source

1. In Grafana: **Connections → Add new connection**, search for **InfluxDB**, click **Add new data source**.
2. **Query language**: select **SQL** (InfluxDB 3's native query language — Grafana talks to it via Flight SQL under the hood, you don't configure that part separately).
3. **URL**: `http://localhost:8181` (or `http://influxdb3-core:8181` if Grafana and InfluxDB share a Docker network instead of the host).
4. Under **Database settings**: set **Database** to `hermes_metrics`, and **Token** to the admin token from Step 2 (or a narrower-scoped resource token — see `influxdb3 create token` in the [token reference](https://docs.influxdata.com/influxdb3/core/admin/tokens/) if you want read-only credentials for Grafana).
5. Since this stack has no TLS in front of it, open **Advanced database settings** and enable **Insecure Connection**.
6. **Save & test** — Grafana should report success.

## Step 5: Push Hermes telemetry into InfluxDB

Hermes' [observer hook contract](https://github.com/NousResearch/hermes-agent/blob/main/docs/observability/README.md) is what the bundled Langfuse and NeMo Relay plugins use. Per Hermes' plugin policy, integrations with a third-party product (InfluxDB is one) ship as **standalone plugins** in `~/.hermes/plugins/`, not merged into the core plugin tree — see the [Build a Hermes Plugin guide](/guides/build-a-hermes-plugin) for the full plugin surface. Here's a minimal one that writes a metric point on every tool call and every completed LLM turn.

```bash
pip install influxdb3-python
mkdir -p ~/.hermes/plugins/influxdb_metrics
```

`~/.hermes/plugins/influxdb_metrics/plugin.yaml`:

```yaml
name: influxdb_metrics
version: 1.0.0
description: Push Hermes turn and tool-call metrics into InfluxDB 3 for Grafana dashboards
provides_hooks:
  - post_llm_call
  - post_tool_call
requires_env:
  - name: INFLUXDB_URL
    description: "InfluxDB 3 Core HTTP host, e.g. http://localhost:8181"
  - name: INFLUXDB_TOKEN
    description: "InfluxDB admin or resource token"
    secret: true
  - name: INFLUXDB_DATABASE
    description: "Target database, e.g. hermes_metrics"
```

`~/.hermes/plugins/influxdb_metrics/__init__.py`:

```python
import os

from influxdb_client_3 import InfluxDBClient3, Point
from plugins.plugin_utils import lazy_singleton


@lazy_singleton
def _get_client():
    return InfluxDBClient3(
        host=os.environ["INFLUXDB_URL"],
        token=os.environ["INFLUXDB_TOKEN"],
        database=os.environ["INFLUXDB_DATABASE"],
    )


def _on_post_llm_call(**kwargs):
    point = (
        Point("hermes_turn")
        .tag("model", kwargs.get("model") or "unknown")
        .tag("platform", kwargs.get("platform") or "unknown")
        .field("session_id", kwargs.get("session_id") or "")
        .field("turn_id", kwargs.get("turn_id") or "")
    )
    try:
        _get_client().write(point)
    except Exception:
        pass  # keep the agent loop unaffected if InfluxDB is unreachable


def _on_post_tool_call(**kwargs):
    point = (
        Point("hermes_tool_call")
        .tag("tool_name", kwargs.get("tool_name") or "unknown")
        .tag("status", kwargs.get("status") or "unknown")
        .field("duration_ms", float(kwargs.get("duration_ms") or 0))
        .field("session_id", kwargs.get("session_id") or "")
    )
    try:
        _get_client().write(point)
    except Exception:
        pass


def register(ctx):
    ctx.register_hook("post_llm_call", _on_post_llm_call)
    ctx.register_hook("post_tool_call", _on_post_tool_call)
```

`kwargs` field names (`model`, `platform`, `session_id`, `turn_id`, `tool_name`, `status`, `duration_ms`) come straight from the payloads documented in [Hermes Observer Hooks](https://github.com/NousResearch/hermes-agent/blob/main/docs/observability/README.md#turn-scoped-llm-hooks). This example writes synchronously per event to keep the plugin simple; for high call volume, batch writes instead of writing on every hook invocation (the observability contract's [Performance](https://github.com/NousResearch/hermes-agent/blob/main/docs/observability/README.md#performance) section has the same guidance for any telemetry plugin).

Set the required env vars and enable the plugin:

```bash
cat >> ~/.hermes/.env <<'EOF'
INFLUXDB_URL=http://localhost:8181
INFLUXDB_TOKEN=your-influxdb-token
INFLUXDB_DATABASE=hermes_metrics
EOF

hermes plugins list                   # confirm it shows up as influxdb_metrics
hermes plugins enable influxdb_metrics
hermes chat -q "hello"                # generates a turn + at least one tool call
```

Then confirm data landed:

```bash
curl --get "http://localhost:8181/api/v3/query_sql" \
  --header "Authorization: Bearer $INFLUXDB3_AUTH_TOKEN" \
  --data-urlencode "db=hermes_metrics" \
  --data-urlencode "q=SELECT * FROM hermes_tool_call ORDER BY time DESC LIMIT 5"
```

## Step 6: Build a Grafana dashboard

InfluxDB 3's SQL mode is standard SQL over Apache DataFusion — use `DATE_BIN` for time-bucketed aggregates rather than InfluxQL-style `GROUP BY time()`. In a new Grafana panel (Query language: SQL), for example:

```sql
-- Tool calls per 5-minute bucket, by tool
SELECT
  DATE_BIN(INTERVAL '5 minutes', time) AS time,
  tool_name,
  COUNT(*) AS calls
FROM hermes_tool_call
WHERE $__timeFilter(time)
GROUP BY 1, tool_name
ORDER BY 1
```

```sql
-- p95-ish tool latency per 5-minute bucket
SELECT
  DATE_BIN(INTERVAL '5 minutes', time) AS time,
  tool_name,
  AVG(duration_ms) AS avg_duration_ms
FROM hermes_tool_call
WHERE $__timeFilter(time)
GROUP BY 1, tool_name
ORDER BY 1
```

```sql
-- Error rate by tool
SELECT
  tool_name,
  status,
  COUNT(*) AS n
FROM hermes_tool_call
WHERE $__timeFilter(time)
GROUP BY tool_name, status
```

`$__timeFilter(time)` is Grafana's macro for scoping a query to the dashboard's selected time range — it expands automatically when the panel runs.

## Sources

Commands and field names in this guide were checked against:

- [Install InfluxDB 3 Core](https://docs.influxdata.com/influxdb3/core/install/) / [`influxdb` Docker image](https://hub.docker.com/_/influxdb)
- [Create an admin token — InfluxDB 3 Core](https://docs.influxdata.com/influxdb3/core/admin/tokens/admin/create/)
- [`influxdb3 create database`](https://docs.influxdata.com/influxdb3/core/reference/cli/influxdb3/create/database/)
- [Write data — InfluxDB 3 Core API](https://docs.influxdata.com/influxdb3/core/api/write-data/)
- [Use SQL and the InfluxDB v3 HTTP query API](https://docs.influxdata.com/influxdb3/core/query-data/execute-queries/influxdb-v3-api/)
- [SQL time and date functions — `DATE_BIN`](https://docs.influxdata.com/influxdb3/core/reference/sql/functions/time-and-date/)
- [Python client library for InfluxDB 3](https://docs.influxdata.com/influxdb3/core/reference/client-libraries/v3/python/) / [`influxdb3-python`](https://github.com/InfluxCommunity/influxdb3-python)
- [Run Grafana Docker image](https://grafana.com/docs/grafana/latest/setup-grafana/installation/docker/)
- [Configure the InfluxDB data source](https://grafana.com/docs/grafana/latest/datasources/influxdb/configure/)
- [Grafana Unleashes Official InfluxDB V3 Data Source](https://www.influxdata.com/blog/official-influxdb-v3-data-source-grafana-released/)
