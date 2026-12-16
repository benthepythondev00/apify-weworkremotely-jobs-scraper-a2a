# We Work Remotely Jobs Scraper A2A Agent

A self-hostable [Agent-to-Agent (A2A) protocol v1.0](https://a2a-protocol.org/latest/) Agent Card and JSON-RPC 2.0 server for the public [We Work Remotely Jobs Scraper Apify Actor](https://apify.com/benthepythondev/weworkremotely-jobs-scraper). AI agents discover the card at `/.well-known/agent-card.json`, read its skills, and send tasks to `POST /a2a`. The server runs the Apify Actor, maps the response to A2A task artifacts, and returns live We Work Remotely remote job rows or a deterministic hiring summary.

We Work Remotely (WWR) is one of the largest remote-only job boards. The Actor reads WWR's public category feeds, filters jobs by keyword, and optionally opens each job page and company profile over plain HTTP. Each job row carries title, company, region, category, job type, salary when the employer shows it, apply-before date, allowed countries, skills, description and URL, plus optional company logo, website, location and About text.

Everything uses the Python standard library (Python 3.9 or newer). There are no third-party dependencies.

## What is in this repository

| File | Purpose |
| --- | --- |
| `server.py` | A2A v1.0 HTTP server: `GET /.well-known/agent-card.json`, `GET /.well-known/agents.json`, `POST /a2a` (JSON-RPC 2.0), `GET /health`. |
| `agent-card.json` | Committed A2A v1.0 Agent Card for the We Work Remotely agent. |
| `agents.json` | `agents.json` catalog entry (array format) with the agent's two capabilities and JSON Schemas. |
| `data/weworkremotely-jobs-scraper-actor.json` | Snapshot of the live Apify Store metadata used to build the card. |
| `scripts/generate_card.py` | Regenerates the card, catalog and snapshot from the public Apify Store API (`--write`, `--check`). |
| `tests/test_server.py` | Offline test suite: card schema, JSON-RPC methods, task lifecycle, cancellation, auth, and a local mock of the Apify API. |
| `Dockerfile` | Container entry point for the server. |

## Quick start

```bash
git clone https://github.com/benthepythondev00/apify-weworkremotely-jobs-scraper-a2a.git
cd apify-weworkremotely-jobs-scraper-a2a
python3 -m unittest discover -s tests -v

export APIFY_TOKEN=<your Apify API token>
export A2A_PUBLIC_URL=https://your-agent-host.example
python3 server.py --host 127.0.0.1 --port 8787
```

`GET /health` returns `{"status": "healthy"}`. The Agent Card is served at
`http://127.0.0.1:8787/.well-known/agent-card.json`.

Environment variables:

| Variable | Required | Purpose |
| --- | --- | --- |
| `APIFY_TOKEN` | yes for searches | Apify API token used to run `benthepythondev/weworkremotely-jobs-scraper`. |
| `A2A_PUBLIC_URL` | recommended | Public HTTPS origin baked into the served card and catalog URLs. |
| `A2A_BEARER_TOKEN` | when exposed publicly | When set, `POST /a2a` requires `Authorization: Bearer <token>` and the served card declares the bearer scheme. |
| `APIFY_BASE_URL` | no | Override the Apify API base (default `https://api.apify.com`). |
| `A2A_ACTOR_ID` | no | Override the Actor id (default `benthepythondev~weworkremotely-jobs-scraper`). |
| `A2A_RUN_TIMEOUT` | no | Seconds to wait for one Actor run (default `240`). |

The committed `agent-card.json` and `agents.json` use the RFC 2606 reserved host
`https://apify-weworkremotely-jobs-scraper-a2a.example.com` as the deployment placeholder. The server replaces that origin at request time with `A2A_PUBLIC_URL` (or the request `Host` header), so the card served at `/.well-known/agent-card.json` always advertises the real endpoint. If you deploy the server at `https://agent.example.org`, set `A2A_PUBLIC_URL=https://agent.example.org` and the served interface URL becomes `https://agent.example.org/a2a`.

## Agent Card

The card at `GET /.well-known/agent-card.json` follows the A2A v1.0 AgentCard shape:

- `supportedInterfaces`: one JSON-RPC interface (`protocolBinding: "JSONRPC"`, `protocolVersion: "1.0"`) at `/a2a`.
- `provider`: `benthepythondev`, `https://apify.com/benthepythondev`.
- `documentationUrl` and skill links: the live product page on apify.com.
- `capabilities`: `streaming`, `pushNotifications` and `extendedAgentCard` are `false`.
- `skills`: `weworkremotely.search_jobs` and `weworkremotely.hiring_summary`.
- Caching headers: `Cache-Control: public, max-age=3600` and an `ETag` (conditional `If-None-Match` returns 304).

The same server serves `GET /.well-known/agents.json`, an array-based multi-agent catalog entry with each capability's `input_schema` and `output_schema` (see [agents.json spec](https://www.a2a-registry.org/resources/agents-json-spec)).

## Skills

### `weworkremotely.search_jobs`

Searches We Work Remotely by keyword and category or exact category URL and returns normalized job rows. The input maps directly to the Apify Actor input:

| Field | Type | Default | Notes |
| --- | --- | --- | --- |
| `keywords` | array of strings | none | Up to 50 words matched (case-insensitive) against title, company and description. Empty keeps every job in the chosen categories. |
| `categories` | array of strings | `["programming"]` when no `categoryUrls` are given | Shortcuts: `all`, `programming`, `back-end`, `front-end`, `full-stack`, `devops`, `design`, `customer-support`, `sales`, `marketing`, `management-and-finance`, `product`, `all-other`. `all` reads every WWR category (about 500 jobs, duplicates removed). |
| `categoryUrls` | array of strings | none | Up to 50 We Work Remotely category feed URLs (http or https on weworkremotely.com), used in addition to any categories. |
| `maxResults` | integer | `10` | 1 to 500 jobs per category feed, after the keyword filter. |
| `includeDetails` | boolean | `true` | Read each job page for job type, salary, apply-before date, allowed countries and skills. |
| `includeCompany` | boolean | `false` | Read each company's WWR profile once for logo, website, location and About text. |

Output artifact: JSON with `skill`, `input`, `count`, `items` (job rows with fields such as `title`, `company`, `company_url`, `headquarters`, `location`, `is_remote`, `published_at`, `url`, `description`, `source_url`, `region`, `category`, `job_type`, `salary`, `apply_before`, `countries`, `skills`, `company_profile_url`, `company_logo`, `company_website`, `company_about` and `company_location`) and the `runId`, `datasetId` and `source` (the apify.com product URL), plus a plain-text summary part.

### `weworkremotely.hiring_summary`

Runs the same search and computes aggregates from the returned rows only:

- `job_count`, `company_count`, `worldwide_count`, `geo_locked_count`
- `salary_posted_count`, `with_description_count`, `with_apply_before_count`
- `with_company_website_count`, `with_company_about_count`
- counts by `category`, `region` and `job_type`
- `top_companies` (top 10 by job count), `top_skills` (top 15) and `top_countries` (top 15)

No figure is estimated or invented. Rows from an empty run are marked `{"status": "no_results"}` by the Actor and are left out of the counts.

## JSON-RPC endpoint

Send JSON-RPC 2.0 requests to `POST /a2a` with the A2A `A2A-Version: 1.0` header. Methods implemented:
`SendMessage`, `GetTask`, `ListTasks`, `CancelTask`. Unsupported capabilities return the A2A error codes:
`-32004` for streaming and extended card requests, `-32003` for push notification configuration, `-32001` for unknown tasks, `-32002` for canceling a finished task, `-32009` for an unsupported `A2A-Version`.

Search example:

```bash
curl -s -X POST http://127.0.0.1:8787/a2a \
  -H 'Content-Type: application/json' \
  -H 'A2A-Version: 1.0' \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "SendMessage",
    "params": {
      "message": {
        "messageId": "msg-1",
        "role": "ROLE_USER",
        "parts": [
          {"data": {"categories": ["all"], "keywords": ["python"], "maxResults": 25, "includeCompany": true}}
        ]
      }
    }
  }'
```

The response is `{"result": {"task": {...}}}` with `status.state` set to `TASK_STATE_COMPLETED` and the rows in `artifacts[0].parts[0].data`. A plain-text part also works: `"Search We Work Remotely for python jobs"` maps to `keywords=["python"]` with the default `programming` category, `"Get design jobs with company profiles, maxResults 5"` maps to `categories=["design"]`, `includeCompany=true` and `maxResults=5`, and `'Search "machine learning" jobs across all categories, 30 results'` maps to `keywords=["machine learning"]`, `categories=["all"]`, `maxResults=30`. Add `configuration.returnImmediately: true` to return the task before the Actor finishes, then poll `GetTask` or call `CancelTask`.

Summary example: include `"skill": "weworkremotely.hiring_summary"` in the data part, or write a request such as `"Summarize remote hiring by category and region for python jobs"` or `"Breakdown of top companies and skills for design jobs"`.

A task is kept in process memory (last 500 tasks) and is not persisted across restarts. Use `historyLength` and `includeArtifacts` on `GetTask` and `ListTasks` to control response size.

## Deploying

Run behind an HTTPS reverse proxy and set `A2A_PUBLIC_URL` to the public origin. Set `A2A_BEARER_TOKEN` whenever the endpoint is reachable from the public internet, because every successful search runs the paid Apify Actor on the server's Apify account.

```bash
docker build -t weworkremotely-a2a .
docker run --rm -p 8787:8787 \
  -e APIFY_TOKEN=<your Apify token> \
  -e A2A_PUBLIC_URL=https://your-agent-host.example \
  -e A2A_BEARER_TOKEN=<random token> \
  weworkremotely-a2a
```

## Registry discovery

- Agent Card: `https://<your-host>/.well-known/agent-card.json`
- Multi-agent catalog: `https://<your-host>/.well-known/agents.json`
- Public A2A registries can index the card URL once the server is reachable; the A2A protocol discovery guide lists well-known URI and registry mechanisms: https://a2a-protocol.org/latest/topics/agent-discovery/

## Keeping the card current

```bash
python3 scripts/generate_card.py --check   # compares live Apify Store metadata with the committed files
python3 scripts/generate_card.py --write   # refreshes data/weworkremotely-jobs-scraper-actor.json, agent-card.json and agents.json
```

The generator reads the public Apify Store API and needs no key. `--check` exits non-zero if the Actor title, description, version, icon, categories, pricing model or example input drifts from the committed snapshot.

## Pricing and terms

The We Work Remotely Jobs Scraper Actor is pay-per-event on Apify; the live prices, limits and terms are on the product page:
https://apify.com/benthepythondev/weworkremotely-jobs-scraper

This project is an independent A2A wrapper around the public Apify Actor. It is not endorsed by Apify or by We Work Remotely. The Actor page on apify.com is the authoritative source for pricing and terms. Jobs come from publicly visible We Work Remotely category feeds and job pages; handle any personal data under applicable data-protection law and We Work Remotely's terms.

## License

MIT. See `LICENSE`.
