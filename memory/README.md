# memory

The long-term memory the assistant queries for home-specific facts that aren't in device state — who owns which car, where the spare key lives, trash day. The [primary prompt](../prompts/primary-prompt/) requires the model to call the memory retrieval tool before answering any home-specific question, so this service is what backs that rule.

Three containers, wired together by [docker-compose.yml](docker-compose.yml):

| Container | Image | Role |
| --- | --- | --- |
| `memory-mcp` | `ghcr.io/doobidoo/mcp-memory-service` | The memory store itself — an MCP server over a `sqlite-vec` vector database. |
| `mealie-mcp` | `ghcr.io/loidolt/mealie-agent-mcp` | Recipes, meal plans, and shopping lists from Mealie — a curated MCP server, internal-only on the Docker network. |
| `mcp-proxy` | `ghcr.io/tbxark/mcp-proxy` | Sits in front of both servers and filters their tool lists down to read-only before Home Assistant ever sees it. |

## Why the proxy

The memory service exposes a large set of tools — not just search, but write, delete, and a number of others unrelated to what the voice assistant needs. The proxy's job is the `toolFilter`: it lets the model see **only** `memory_search` and hides everything else.

That matters most for the write path. Writing a memory is something you want to do deliberately and verify — a fact the assistant stores incorrectly gets recalled wrong forever. So memories are written by hand through a separate LLM interface, where the text can be checked before it's saved, rather than exposed to the voice assistant, which would have to guess when a passing remark is worth persisting. Filtering to search-only takes that decision off the voice path entirely: the assistant can recall facts but can never mutate the store.

## memory-mcp

Runs the memory service in HTTP mode so the proxy can reach it over the network rather than stdio.

- **`MCP_STREAMABLE_HTTP_MODE=1`, `MCP_SSE_HOST=0.0.0.0`, `MCP_SSE_PORT=8000`** — serve over HTTP on port 8000 (published as `14002` on the host for debugging; the proxy reaches it internally on `8000`).
- **`MCP_OAUTH_ENABLED=false`** — no auth; the service is only reachable on the Docker network and the host LAN.
- **`MCP_MEMORY_STORAGE_BACKEND=sqlite_vec`** with **`MCP_MEMORY_SQLITE_PATH=/data/memory.db`** — a single-file vector DB. `./memory` is mounted to `/data`, so the database persists across restarts.
- **`MCP_MEMORY_SQLITE_PRAGMAS=journal_mode=WAL,busy_timeout=15000`** — WAL mode and a 15-second busy timeout to survive concurrent reads/writes without locking errors.

## mealie-mcp

A [loidolt/mealie-agent-mcp](https://github.com/loidolt/mealie-agent-mcp) server: 20 curated tools for Mealie v3 (search/read recipes, meal plans, shopping lists). It speaks streamable HTTP natively, so no supergateway bridge is needed.

- **`MEALIE_URL`** — the Mealie base URL (`http://192.168.1.173:9000`, no `/api` suffix; the server appends API paths itself).
- **`env_file: .env`** — the only secret, `MEALIE_API_TOKEN`, lives in `memory/.env`, which is gitignored. Copy `.env.example` to `.env` and paste the token from Mealie → Settings → API Tokens. Never commit it.
- **`MEALIE_MCP_AUTH_MODE=none`** — no auth on the MCP endpoint. Safe because the container publishes **no port**: it's reachable only from `mcp-proxy` on the Docker network, never from the LAN. If you ever publish it, switch to `bearer` and reference the token in proxy.json.
- **`MEALIE_MCP_TRANSPORT=http`, `MEALIE_MCP_HOST=0.0.0.0`** — serve streamable HTTP on `:8000/mcp` for the proxy.
- Health probe: `curl http://192.168.1.20:8000/healthz` won't work (no published port); from the server, `docker exec mealie-mcp wget -qO- http://127.0.0.1:8000/healthz` or check the proxy.

## mcp-proxy

Reads [proxy.json](proxy.json) and republishes both servers at its own address (port `9090` internally, published as `14000` on the host) with the tool filters applied.

- **`mcpProxy.baseURL`** — the public address the proxy advertises. Set this to whatever URL Home Assistant will use to reach the proxy (a reverse-proxied hostname, or `http://<host>:14000` on the LAN).
- **`mcpServers.memory.url`** — points at the memory container on the Docker network (`http://memory-mcp:8000/mcp`).
- **`mcpServers.mealie.url`** — points at the mealie container (`http://mealie-mcp:8000/mcp`).
- **`toolFilter`** — each server entry has its own allow list; that's the whole point of the proxy. Memory exposes only `memory_search`. Mealie exposes the read tools (`search_recipes`, `get_recipe`, `list_shopping_lists` — for list IDs — and `parse_ingredients`, which normalizes raw ingredient text with Mealie's own parser) plus the write tools it's allowed to use: `create_recipe`, `create_recipe_from_url`, `add_shopping_list_items`, `add_recipe_to_shopping_list`, `set_shopping_list_items_checked`. Every entry's allow list must be non-empty. Deliberately withheld: `update_recipe` (replaces whole lists), `delete_meal_plan_entry` and `remove_shopping_list_items` (destructive), and all meal-plan tools. Add tool names here if you decide you want more.

## Running it

```
cp .env.example .env   # first time only, then paste your Mealie API token into .env
docker compose up -d
```

All containers restart automatically. The memory DB lives in `./memory/memory.db`; back that file up to preserve stored facts. The root [.gitignore](../.gitignore) excludes `.env` and the DB from git.

## Connecting it to Home Assistant

1. Add the [Model Context Protocol](https://www.home-assistant.io/integrations/mcp/) integration (Settings → Devices & Services → Add Integration → Model Context Protocol). This is the **client** integration — it lets HA consume an external MCP server. (Don't confuse it with *MCP Server*, which points the other way, exposing Home Assistant's own tools to outside clients.)
2. Give it the proxy's endpoint — the `baseURL` from [proxy.json](proxy.json) (or `http://<host>:14000`).
3. After the integration is set up, **enable it for your conversation agent**: open the LLM/conversation integration's options and add the server to its list of exposed tools/services. Until you do this the model can't see the tools, even though the integration is connected.

Once exposed, the tools show up to the model as **`mcp-proxy__memory_search`**, **`mcp-proxy__search_recipes`**, and **`mcp-proxy__get_recipe`** — Home Assistant always prefixes tool names with the MCP server's name (slugified from `mcpProxy.name` in proxy.json, which is `"MCP Proxy"`), so the prompts must reference them with the prefix. The proxy itself does no renaming; upstream tool names pass through unchanged.
