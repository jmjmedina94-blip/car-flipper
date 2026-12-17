# Car Flipper

- Keep tenant and role checks on the server and match them in the UI. Owner > admin > BDC rep. Respect `can_view_all_leads` and `can_view_dealer_inventory`. Street cars are admin/owner only. GA Motors inventory is permission-gated and sync-only in the UI.
- Preserve SendGrid’s CarGurus webhook (ADF/XML and HTML) and CSV import. The inbound webhook receives external mail without a user session.
- Railway runs PostgreSQL in production. Local SQLite adapts the same PostgreSQL-style placeholders. Keep upload and database storage private.

## Feature history

See the [original inventory and lead design](docs/history/inventory-and-leads.md) for role permissions, vehicle photos, CarGurus imports and storage. Check the current code for implementation details.
