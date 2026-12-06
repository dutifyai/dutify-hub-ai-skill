---
name: dutify-hub-api
version: 2026.12.07
description: Use the Dutify Hub HTTP API directly. Discover endpoints via the catalog at https://dutify.ai/api/v1/api-catalog, drill into a tag with /api-catalog/{tag} for full operation + schema detail, then call the endpoint with an X-API-Key header. Use this skill whenever the user wants to query, search, or act on Hub-side resources — call recordings, transcripts, summaries, signed audio/video URLs, workspace integrations, the workspace's custom AI prompt, the user's default workspace for events, sending call action items to Jira/ClickUp/Airtable, or asking Lens (programmatic chat) — even when they don't say "API" explicitly. Workspace Hub keys (dh_live_…) and suite keys (dk_live_…) are product-specific; account personal keys (du_live_…) work with both. For PM/Wiki/Feature-Requests work, use the dutify-api skill instead.
---

# Dutify Hub API

Read [service-qualified catalog discovery](references/catalog.md) for the preferred versioned Hub discovery route and precise legacy fallback rules. Public catalog calls omit credentials. This skill remains independently usable.

For a `dw_live_` workspace integration key, read [integration keys](references/integration-keys.md) first. Verify deployed contract v1; it uses explicit Hub grants and current named-member permissions in one workspace. Issuance is available when contract v1 is deployed. Calendar/account preferences and credential administration are unavailable to this type.

Direct HTTP access to **Dutify Hub** — workspace settings, integrations, members, call recordings + transcripts, the user's default workspace, and Lens chat — via workspace keys (`dh_live_…`) or shared account personal keys (`du_live_…`).

This remains a self-contained Hub skill for existing installations. The `dutify-api` skill now covers Hub, PM, Wiki, and Roadmarq together; installing it is optional for Hub work. Existing `dh_live_` and `dk_live_` workspace credentials remain product-specific, while `du_live_` personal credentials work across granted products.

For MCP setup, read [connector guidance](references/connector.md): Hub tools are served as `hub_*` by the combined Dutify connector at `https://mcp.dutify.ai/`. The separate Hub MCP server (`mcp-hub.dutify.ai`) is retired. These HTTP instructions do not depend on MCP.

## Staying current

This skill wraps a fast-moving API — **make sure you're on the latest before you rely on it.**

- **Version:** `2026.12.07` — also in the frontmatter `version` and the root [`VERSION`](VERSION) file. Format is CalVer `YYYY.MM.DD`, with an optional `.N` suffix for a second release the same day.
- **Canonical source:** https://github.com/dutifyai/dutify-hub-ai-skill — the GitHub repo's `master` is the latest; this is the distribution copy.
- **Check for a newer version before version-sensitive work:**
  - *Git clone:* `git -C <skill-dir> pull --ff-only` — or `git fetch` then compare `git rev-parse HEAD` against `git ls-remote origin HEAD`.
  - *Flat install (no git):* compare your local `VERSION` to the repo's, then re-pull/reinstall if it's newer —
    ```
    curl -s https://raw.githubusercontent.com/dutifyai/dutify-hub-ai-skill/master/VERSION
    ```
- **Maintainers:** on every change ("pump"), bump the frontmatter `version` **and** the `VERSION` file in the same commit. A second change the same day → add/increment the `.N` suffix.

## When to use this skill

Typical signals from the user:

- "list my call recordings", "search calls about X"
- "what's in the call from yesterday?" / "what action items came out of the Acme call?"
- "set the workspace's custom prompt to X" / "what's our current Lens prompt?"
- "set a custom prompt for tomorrow's standup" / "make every occurrence of this series summarise differently"
- "re-summarise this call with different instructions"
- "what integrations are connected to my workspace?"
- "send the action items from this call to our Jira project"
- "set my default workspace for events" / "where do new calendar events route?"
- "ask Lens what we discussed in last week's calls" (programmatic Lens chat)
- "give me a download link for the audio of recording 42"

## Topic map — load only what you need

This SKILL.md covers the orientation. Each focused reference below is loaded on demand:

| Reference | When to read |
|---|---|
| [auth.md](references/auth.md) | API-key headers, scopes, workspace boundaries, and discovery |
| [errors.md](references/errors.md) | Hub error envelope shape, common codes (401/403/404/`WORKSPACE_OUT_OF_SCOPE`), what `validOptions` looks like when present |
| [calls.md](references/calls.md) | `/usercall/...` — list, search, get, count, delete; integer ID vs UUID distinction; the `send_to_jira/clickup/airtable` "selection" endpoints with their per-vendor body shapes |
| [recordings.md](references/recordings.md) | `/recording/...` — progress, reprocess, regenerate-summary, signed audio/media/preview URLs; expiry semantics; integer recording IDs |
| [lens-chat.md](references/lens-chat.md) | `/lens/chat` — programmatic equivalent of Hub's Slack/Teams bot. The `ConversationalRagRequest` body, history shape, and the Hub-side short-circuit that lets API-key callers skip `tenantUuid`/`channelUuid` |
| [settings.md](references/settings.md) | `/v1/workspaces/{id}/settings/...` (workspace-settings) AND `/user/settings/default-workspace` (per-user). The "API keys can only set defaultWorkspace to their bound workspace" constraint |
| [prompts.md](references/prompts.md) | Custom prompts at all four levels — workspace, series, occurrence, call. How the levels combine (series + occurrence BOTH apply), scopes, finding `eventId` / `seriesMasterId` via `/v1/calendar/events`, when each takes effect; versions of the AI outputs are per participant instruction set (workspace + series/occurrence + notes + note template), never aggregated |
| [integrations.md](references/integrations.md) | `GET /v1/workspaces/{id}/integrations` — read-only listing of connected vendor toolkits (Slack, Jira, ClickUp, Airtable, Notion, Gmail, GCal, GitHub, ...). Why connect/OAuth flows are JWT-only |
| [workspace.md](references/workspace.md) | `/v1/workspaces` listing (returns ONLY the bound workspace for API-key callers); `/v1/workspaces/{id}/members` |

When in doubt, fetch the catalog tag detail first — it's the deployed contract.

## Core idea: discover, then call

Hub exposes its OpenAPI catalog at the same path shape PM uses. Always start there — never assume an endpoint shape from memory, because the catalog is what's actually deployed.

Three steps for any task:

1. **List tags** — `GET https://dutify.ai/api/v1/api-catalog`. Returns Hub's tags with descriptions and operation counts. Pick the tag closest to what the user wants.
2. **Get tag detail** — `GET https://dutify.ai/api/v1/api-catalog/{tag}`. URL-encode tag names with spaces (`Workspace Settings` → `Workspace%20Settings`). Returns `{tag, description, service, baseUrl, operations[], schemas{}}` — operations have `method`, `path`, `summary`, `description`, `parameters`, `requestBody`, `responses`; schemas resolve `$ref` values.
3. **Call the endpoint.** Send `X-API-Key: <key>` (and `X-Dutify-Workspace` for personal keys) and (for write endpoints) `Content-Type: application/json`.

There's also `GET /api-catalog/detailed` if you want the full thing in one shot, but it's larger — prefer the per-tag endpoint when you know which tag.

### Footgun: catalog `path` is host-absolute

The catalog's `path` field is **absolute from the host root** — it already includes the `/api` prefix that's in `baseUrl`. So `path` looks like `/api/v1/workspaces/{id}/settings/custom-prompt` and `baseUrl` is `https://dutify.ai/api`; naive `{baseUrl}{path}` concatenation produces a duplicate prefix and 404s. Either use `https://dutify.ai` + `path`, or strip the duplicated prefix from `path` before concatenating with `baseUrl`. The `baseUrl` field is mostly informational.

## What the catalog covers

The Hub catalog at `https://dutify.ai/api/v1/api-catalog` covers ONLY Hub. (PM/Wiki/Feature-Requests are aggregated separately at `https://dutify.ai/mp/api/v1/api-catalog` — covered by the `dutify-api` skill.)

| Tag | Scope | What lives there |
|---|---|---|
| `Workspaces` | `workspaces:read`, `members:read` | List workspaces, list members, member ops |
| `Workspace Settings` | `workspace-settings:read/write` | Custom AI prompt, preferred integration target |
| `Integrations` | `integrations:read` | List connected vendor toolkits |
| `Recordings` | `recordings:read/write` | Recording progress, reprocess, regenerate summary, signed audio/media/preview URLs |
| `Calls` | `recordings:read/write` | UserCall list/get/search/count/delete, send-to-Jira/ClickUp/Airtable |
| `Calendar` | `calendar:read`, `recordings:write` | The caller's calendar events, and the per-occurrence / per-series custom prompt (proxied to calendar-events-api) |
| `AI Coworker` | `lens:chat` | Programmatic Lens chat (full pipeline against the workspace's knowledge) and the workspace's remaining AI Coworker usage. URL-encode as `AI%20Coworker` (there is no `Lens` tag) |
| `Reference Data` | (public) | The catalog endpoints themselves |

User-level settings (`get/set_default_workspace`) live under `Workspaces` in the catalog but use a separate `user-settings:*` scope — see [settings.md](references/settings.md).

## Auth model — quick

Send `X-API-Key` on data requests. Existing `dh_live_…` workspace keys remain bound to one workspace. Account personal keys (`du_live_…`) work with both Hub and the suite and inherit the user's current permissions, narrowed by key scopes and workspace policy.

For a personal key, first discover accessible workspaces with `GET https://dutify.ai/api/v1/personal-api-keys/workspaces`, without a workspace header. Set `X-Dutify-Workspace` to the selected canonical UUID (`id`) on each data request. Resolve ambiguity before writes; never guess a workspace or silently fall back to a different one after denial. Read [personal-keys.md](references/personal-keys.md) for discovery, scopes, limits, and account management. Read [auth.md](references/auth.md) for existing workspace-key behavior.

## Hub vs Lite-API conventions (different from PM)

Hub is **not** organized into "lite" vs "non-lite" tags like PM is. There's only one set of endpoints; they generally take **identifiers** (UUIDs / integer IDs), not names:

- Workspace identifiers are UUIDs (e.g. `00000000-0000-0000-0000-000000000000`).
- Recording IDs are **integers** (`Long`).
- Call IDs are also integers; call **UUIDs** (used by `send-to-*` endpoints) are strings — get them from `GET /usercall/{id}.uuid`.
- Integration system names (e.g. `JIRA`, `CLICKUP`, `AIRTABLE`) are enum values — case matters; pull the catalog of valid values from `GET /v1/workspaces/{id}/integrations`.

When the user only knows a workspace name or a call by description, you'll need to list first and resolve.

## Pagination

UserCalls list/search use **page + size** (NOT cursor pagination like PM). Defaults vary; the catalog `parameters` block has the authoritative numbers. To know how many total results exist for a search, hit the matching `/count` endpoint. There's no `cursor`, no `nextCursor`. With a non-empty `query` the search order is unspecified and pages can repeat or skip rows; there is no date filter, and recurring meetings share a name. See [calls.md](references/calls.md) before picking "the" call or quoting one.

## Calling pattern (Python)

Pseudocode that works in any language with an HTTP client. **Don't trust the field names below verbatim — get them from the catalog tag detail.**

```python
import requests, urllib.parse, os

API_KEY = os.environ["DUTIFY_HUB_API_KEY"]
WORKSPACE_ID = os.environ["DUTIFY_HUB_WORKSPACE_ID"]   # selected canonical workspace UUID
CATALOG = "https://dutify.ai/api/v1/api-catalog"
HEADERS = {"X-API-Key": API_KEY}
if API_KEY.startswith("du_live_"):
    HEADERS["X-Dutify-Workspace"] = WORKSPACE_ID

# 1. (optional) Discover the right tag
tags = requests.get(CATALOG).json()

# 2. Drill in to confirm the endpoint contract
detail = requests.get(f"{CATALOG}/Calls").json()

# 3. Call the endpoint. Note: 'path' from the catalog is host-absolute,
#    so prefix with https://dutify.ai (NOT baseUrl).
resp = requests.get(
    "https://dutify.ai/api/usercall/search",
    headers=HEADERS,
    params={"query": "acme", "page": 0, "size": 20},
)
resp.raise_for_status()
calls = resp.json()
for c in calls:
    print(c["id"], c["call"]["name"], c["call"]["startTime"])
```

If the host language already has an HTTP idiom (Node `fetch`, `curl`, `axios`, `httpx`), use that — the structure is the same.

## Putting it together — a worked example

"Find action items from yesterday's Acme call and push them to Jira project ENG":

1. `GET /api/v1/workspaces` → returns one entry; read `workspaces[0].id` for the bound workspace UUID.
2. `GET /api/usercall/search/count?query=Acme`, then page through `GET /api/usercall/search?query=Acme&page=N&size=50` until you have them all (de-duplicate by `id`: with a query the order is unspecified and pages can repeat or skip rows). Keep the calls whose `call.startTime` falls on yesterday in the user's time zone (`startTime` is UTC); if more than one matches, or you found fewer calls than the count (an incomplete scan), list `call.name` and `call.startTime` and ask the user which one. Pick the **outer** integer `id` for follow-up gets, and the **nested** `call.callUuid` for the action push (yes, two different identifiers — see [calls.md](references/calls.md)).
3. `GET /api/usercall/{id}` (outer id) → confirm it's the right call. Read `call.recordings[0].summary` and `call.recordings[0].actionItems` (markdown strings, not arrays) to verify there's something worth pushing.
4. `GET /api/v1/workspaces/{wsId}/integrations` → confirm Jira is connected. **Note**: this endpoint only returns `{integrationSystem, status}` — the `cloudId` / `projectId` you need for the push is NOT here. The user has to supply it (from Jira's URL or out-of-band config).
5. `POST /api/usercall/selection/jira` with body `{"callUUID": "<call.callUuid>", "cloudId": "<from user>", "projectIds": ["ENG"]}` (note: `projectIds` is an **array** of one or more Jira project ids, not a single string — the DTO is `Set<String>`).
6. The response is `true` when Hub **accepts** the request, NOT when Jira receives it. To confirm landing, refetch the call and check that the top-level `jiraProjectId` field is populated.

If any step fails, branch on the body's `errorCode` and show its `message` — see [errors.md](references/errors.md) for the contract.

## When to use the Dutify MCP connector instead

The combined Dutify MCP connector (`https://mcp.dutify.ai/`, alias `/unified`) wraps the same Hub API surface as named MCP tools with a `hub_` prefix (`hub_list_calls`, `hub_lens_chat`, …), alongside PM, Wiki and Roadmarq tools. It accepts your existing `dh_live_` key (Hub tools only). The separate Hub MCP server at `mcp-hub.dutify.ai` is retired; move any connection that still points there. Don't use `https://mcp.dutify.ai/mcp` for Hub: it is the Suite-only route and rejects `dh_live_` keys. See [connector.md](references/connector.md). Use the MCP when:

- You're a host that speaks MCP and the user wired the server in (Claude Desktop, Claude Code with mcp_servers.json, etc.)
- You want pre-baked argument schemas + per-tool descriptions
- You want the workspace-name → UUID resolver done for free per request

Use this skill (direct HTTP) when:

- You're writing a script / one-shot automation outside an MCP-speaking host
- You want maximum control (custom retry logic, batching, custom auth flows)
- You're using a less-common HTTP idiom (curl, `xh`, Postman) where MCP isn't an option

Both consume the same Hub. Both honour the same key + scope model.
