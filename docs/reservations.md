# Prices and reservations: what your assistant must pass on

The legal wording is in Zimun's Terms: Part B Section 8 (2) and (5), and Part C Section 13 (2). The German original is the only binding text: <https://zimun.online/en/tc>. This page describes behaviour only. Zimun's own description is the MCP support page: <https://zimun.online/en/documents/support/mcp>.

- Every hold and booking made over MCP is an **appointment reservation** (see the Terms reference above).
- Every hold and booking answer therefore carries `kind: "reservation"`, `contract: "on_site"` and `notice`. When the service or resource has a fixed price above zero (`price_state: "exact"`) it also carries `price_cents`, `currency` and `price_label`.
- The customer sees no Zimun screen on this route. **Your assistant must show the `notice` text to the customer**, complete and faithful, at the latest together with the booking result. Today the `notice` is German text for every organization: show it as returned, and if you translate it, translate completely.
- Zimun takes no online payment and no card on this route.
- A single booking sends the customer a reservation notice by email, not a booking confirmation. Rescheduling and cancelling also email the customer. Confirming a series sends no email for the booking; reminders for each date, if switched on, still go out.
- Never present a `price_state: "from"` amount as the price.
