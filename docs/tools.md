# Tools

Call with `tools/call`:

```json
{"jsonrpc":"2.0","id":1,"method":"tools/call",
 "params":{"name":"get_availability",
           "arguments":{"service_id":"...","date":"YYYY-MM-DD","time_zone":"Europe/Berlin"}}}
```

Times are a local date-time plus an explicit IANA time zone, for example `YYYY-MM-DDT10:00:00` and `Europe/Berlin`. Do not send UTC offsets. Names and descriptions below are those returned by `tools/list`; run `tools/list` for the authoritative current schema.

| Tool | Scope | Required arguments |
|---|---|---|
| `list_services` | `read:services` | none |
| `list_locations` | `read:services` | none |
| `get_availability` | `read:availability` | `service_id`, `date` (YYYY-MM-DD), `time_zone`; optional `location_id`, `max_slots` |
| `create_hold` | `create:booking` | `service_id`, `start_local`, `time_zone`; optional `location_id` |
| `create_booking` | `create:booking` | `hold_id`, `contact_email`, `idempotency_key`; optional `contact_name`, `contact_phone_number` |
| `get_booking` | `create:booking` | `booking_id`, `contact_email` |
| `cancel_booking` | `create:booking` | `booking_id`, `contact_email`, `idempotency_key` |
| `reschedule_booking` | `create:booking` | `booking_id`, `contact_email`, `start_local`, `time_zone`, `idempotency_key` |
| `create_series_hold` | `create:booking` | `service_id`, `pattern`, `count`, `first_day`, `idempotency_key`; optional `time_zone`, `location_id`, `team_member_id` |
| `create_series_booking` | `create:booking` | `service_id`, `pattern`, `count`, `first_day`, `idempotency_key`, `appointment_ids`, `contact_email`; optional `contact_name`, `contact_phone_number` |

`booking_id` is the booking code the customer receives. Together with `contact_email` it is the proof of ownership for look-up, cancel and reschedule.

## `list_services`

Each service carries `price_state`: `exact` (`price_cents` is the fixed price), `from` (a starting price; the final price can be higher) or `none`. Never present a `from` amount as the price. See [reservations.md](reservations.md).

## `create_hold` and `create_booking`

A hold reserves a slot while the customer decides. Send `create_booking` with the `hold_id`. The server requires an idempotency key for `create_booking`, `cancel_booking` and `reschedule_booking`, either as the `idempotency_key` argument or as an `Idempotency-Key` HTTP header, although `tools/list` marks the argument optional. Reuse the same key when retrying: within 24 hours and from the same token (or the same IP when anonymous) one key books once; the same key with a different payload is refused with JSON-RPC error code 409 (HTTP 200). With no key at all the call fails with JSON-RPC error 400 `Idempotency-Key is required`.

## Repeating appointments (series)

`create_series_hold` holds every date of a repeating plan or none of them. You give the pattern, the **total** number of appointments and the earliest day; the server generates the dates, you never send a date list.

- `pattern.kind = "weekly"` with `interval_weeks` (1 to 8), or `"monthly"` with `ordinal` (1 to 4, or -1 for the last such weekday).
- `pattern.slots` is a list of `{weekday, local_time}`; Monday is 0. A monthly pattern takes exactly one slot.

`create_series_booking` takes the `appointment_ids` from the hold answer, echoing the same `pattern`, `count`, `first_day` and `idempotency_key`.

Both series tools are always listed. Recurring booking is in preparation. The server checks whether it is active for the service and the plan, and refuses with JSON-RPC error code 403 (HTTP 200) `Recurring booking is not available for this service` when it is not. Do not assume it works: call it and handle the refusal.

## Response shape

A tool answer is a standard MCP result: `result.content[0].text` holds the JSON as text, and the same object is in `result.structuredContent` as `{"tool": "...", "data": {...}}`. Each slot from `get_availability` has `start_utc`, `end_utc`, `start_local`, `end_local`, `time_zone` and `location_id`. `end_utc` is the end of the service itself, without any pause after it; the `end_time` in booking, reschedule, cancel and look-up answers means the same.
