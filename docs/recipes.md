# Recipes

## Book one appointment
1. `GET .well-known/mcp.json`: stop if `mcp_enabled` is false.
2. `list_services` (and `list_locations` if there are several).
3. Ask for service and date. `get_availability` with `service_id`, `date`, `time_zone`.
4. Offer a few slots. On a choice, `create_hold`.
5. Ask for the customer's email and name. Read the details back.
6. `create_booking` with `hold_id`, contact details and an `idempotency_key`.
7. Show the customer the booking code and the reservation `notice` (always present) ([reservations.md](reservations.md)).

## Look up, reschedule, cancel
`get_booking` first. To move: `get_availability` for the new date, then `reschedule_booking`. Confirm with the customer before `cancel_booking`.

## A repeating plan
In preparation. The series tools are always listed; the server refuses them with 403 when recurring booking is not active, so handle that. When it is active: `create_series_hold` (`service_id`, `pattern`, total `count`, `first_day`, `idempotency_key`), show the dates it returns, then `create_series_booking` with `service_id`, the same plan, `appointment_ids` and `contact_email`.

## When the business has not enabled it
Say so, and point the person to the business's normal booking page.
