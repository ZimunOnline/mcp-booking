# Errors and limits

Errors on the MCP URL are JSON-RPC error objects: `{"jsonrpc":"2.0","id":1,"error":{"code":403,"message":"..."}}`. The discovery URLs answer `{"detail": "..."}` and the token URL answers in the OAuth form ([access.md](access.md)).

| Situation | Result |
|---|---|
| Unknown organization id | HTTP 404, JSON-RPC error `code` 404, `Organization not found` |
| `Origin` header present and not allowed (clients outside a browser send none) | HTTP 403, `-32600 Origin not allowed` |
| Unsupported `MCP-Protocol-Version` header | HTTP 400, `-32600` |
| A notification (`notifications/*`, no `id`) or a client response | HTTP 202, no body |
| Any other message without an `id`, or a body that is not a JSON object (batches included) | HTTP 400, `-32600 Invalid Request` |
| `params`, `name` or `arguments` of the wrong type | HTTP 200, `-32602 Invalid params` |
| `GET` on the MCP URL | HTTP 405, `Allow: POST` |
| Body is not JSON | HTTP 400, `-32700 Parse error` |
| Unknown tool | HTTP 200, `-32601 Unknown tool` |
| MCP not switched on, or fail-closed on an unreadable organization | HTTP 403, `MCP is disabled for this organization` |
| Read-only mode, write tool called | HTTP 403, `MCP is in read-only mode` |
| Bad token or missing scope | HTTP 401 or 403; on 401 `WWW-Authenticate: Bearer realm="mcp", error="invalid_token", resource_metadata="..."` |
| A booking rule rejects it (slot taken, hold expired, recurring not open, ...) | HTTP 200 with a JSON-RPC error whose `code` is the engine's HTTP status (for example 404, 409) |
| Rate limit | HTTP 429 with `Retry-After`, JSON-RPC error `code` 429, `Rate limit exceeded` |
| Unexpected server error inside a valid organization | HTTP 200, `-32000 Internal error` |

## Rate limits

| Limit | Per minute |
|---|---|
| per IP | 120 |
| per token (anonymous callers: per IP) | 240 |
| per organization (all callers together) | 480 |

These are the defaults in the code. The per-IP limit covers every request to the MCP, discovery and token URLs; the per-token and per-organization limits count only `tools/call`. The token endpoint also allows 8 requests per minute and 60 per hour per IP and organization.

## Notes for assistants

- Confirm service, time and the customer's email with the person before `create_booking`.
- Never invent a customer's email address.
- Re-send the same `idempotency_key` on a retry.
