# Zimun booking MCP

Documentation for the customer booking [MCP](https://modelcontextprotocol.io) server of [Zimun](https://zimun.online), an appointment scheduling platform. An AI assistant can use it for one business at a time: list services and locations, find free slots, hold a slot, and book, look up, reschedule or cancel an appointment.

Registry name: `online.zimun/booking`

## One endpoint per business

There is no shared endpoint. The business is part of the URL:

```
https://zimun.online/o/{org_id}/mcp
```

Transport: JSON-RPC 2.0 over HTTPS (POST). MCP protocol versions `2025-11-25`, `2025-06-18` and `2024-11-05`. Once the owner has switched MCP on under **Settings → MCP** (DPA on record, undertaking ticked), the exact URL appears there with a Copy button.

Companion URLs, same prefix: `/.well-known/mcp.json` (status), `/.well-known/oauth-authorization-server`, `/oauth/token`. The path-inserted forms `/.well-known/oauth-authorization-server/o/{org_id}` and `/.well-known/oauth-protected-resource/o/{org_id}/mcp` are served too.

## Availability

The customer booking MCP is part of **every plan, including Free**. It is **off until the business owner switches it on** (Settings → MCP). Switching it on needs a confirmation checkbox on that page, and the business's data processing agreement must be on record (Settings → Organization → Legal). See [docs/access.md](docs/access.md).

When it is off, `tools/call` is refused with HTTP 403 and the JSON-RPC error `MCP is disabled for this organization`, and the token endpoint answers HTTP 400 `unauthorized_client`. `initialize` and `tools/list` still answer. You can check without authenticating:

```bash
curl -s https://zimun.online/o/{org_id}/.well-known/mcp.json
```

## Tools

`list_services` · `list_locations` · `get_availability` · `create_hold` · `create_booking` · `get_booking` · `cancel_booking` · `reschedule_booking` · `create_series_hold` · `create_series_booking`

Reference: [docs/tools.md](docs/tools.md). Flows: [docs/recipes.md](docs/recipes.md). What an assistant must show the customer (prices, reservation notice): [docs/reservations.md](docs/reservations.md). Errors and limits: [docs/errors-and-limits.md](docs/errors-and-limits.md).

## Machine-readable

- [`server.json`](server.json): registry manifest (URL template, variable `org_id`)
- [`llms.txt`](llms.txt): short index for assistants

## Related

- Booking API (direct HTTP, for building your own client): <https://github.com/ZimunOnline/api-booking>
- Zimun's own documentation: <https://zimun.online/en/documents/support/mcp>

## Zimun

- Website: <https://zimun.online>
- Terms and Conditions: <https://zimun.online/en/tc>
- Privacy Policy: <https://zimun.online/en/privacy>
- Impressum (provider details): <https://zimun.online/en/impressum>

## Licence

MIT, see [`LICENSE`](LICENSE). This covers the text and the examples in this repository, not Zimun's service, its Terms or its trademarks.
