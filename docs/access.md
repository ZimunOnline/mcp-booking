# Access

## For the business owner (switching it on)

1. Open **Settings → MCP**.
2. Under *Customer booking MCP*, choose the access mode: **Full access** or **Read-only**.
3. Tick the confirmation shown on that page and turn it on. The organization's data processing agreement must already be on record under Settings → Organization → Legal; otherwise the save is refused.
4. Copy the MCP URL from the same page.

Available on every plan. A separate **management MCP** for your own team has its own switch on the same page; this repository documents only the customer booking one.

Read-only mode allows the read tools (`list_services`, `list_locations`, `get_availability`) and `get_booking`, and refuses `create_hold`, `create_booking`, `create_series_hold`, `create_series_booking`, `cancel_booking` and `reschedule_booking` with `403 MCP is in read-only mode`.

A suspended organization, or one pending deletion, is forced to read-only.

## For the assistant's developer

| Step | Call |
|---|---|
| Check status | `GET /o/{org_id}/.well-known/mcp.json` → `mcp_enabled`, `read_only` |
| Get a token (optional) | `POST /o/{org_id}/oauth/token`, `grant_type=client_credentials`, no secret |
| Call a tool | `POST /o/{org_id}/mcp` with `Authorization: Bearer <token>` |

Scopes: `read:services`, `read:availability`, `create:booking`. If you send no `scope`, all three are granted. Tokens last 5 to 15 minutes (default 10), are bound to one organization, and the token endpoint is rate limited (8 per minute, 60 per hour per IP and organization).

The token endpoint takes either `application/x-www-form-urlencoded` (`grant_type` is required) or JSON (`{"scopes": [...], "ttl_seconds": 600}`). It refuses in the OAuth error form `{"error": "..."}`: 400 `invalid_request`, `invalid_scope`, `unsupported_grant_type` or `unauthorized_client` (MCP not switched on), 404 `invalid_target` (unknown organization), 429 when rate limited.

Anonymous use is by design. Like the organization's public booking page, the endpoint needs no login: once the owner has switched the customer MCP on, anyone can browse services and availability and book. A token is optional for every tool; if you send one, it must be valid, issued for this organization, and carry the scope the tool needs (`create:booking` for every tool other than the three read tools). The owner's switch is the access control, and turning it off closes the endpoint.
