# AGENTS.md — visal_vehicle_booking_system

Instructions for AI coding agents working in this repository (Flask backend in `backend/`,
React frontend in `frontend/`).

## Engineering rules

Lessons from the 2026-12-09 audit of Vaarde HRMS (`vaarde-hrms-backend` #216–#297), shared with the
HRMS backend, frontend, Platform Console and Vaarde Fleet. On the frontend, never treat hidden UI as a
security check. Check new code against these.

**Security and access**
- Scope every query and lookup to what the caller may see (their own bookings unless they are an admin).
- Check permissions on every path to the data: reports, exports, imports, sorting, PATCH and test endpoints too.
- Nobody approves their own request or takes over a higher-privileged account.
- Tokens have one purpose, a short life, single use, and are stored hashed.
- Compare emails and staff IDs case-insensitively, backed by a unique constraint.
- Put bounds on every number, file size, path and URL from a client.
- Mask personal data in logs and error reports.
- Patch vulnerable dependencies promptly.

**Correctness**
- Enforce booking state transitions (e.g. pending → approved → completed); never let a step be skipped.
- A change and its audit entry commit in one transaction; helper functions do not commit on their own.
- Lock rows in the same order everywhere, to avoid deadlocks.
- Back critical rules (e.g. no double-booked vehicle) with constraints and row locks, not only a prior check.
- Previews, edits and final results use the same calculation function.
- Money, if any, uses `Decimal`, never `float`.
- Never overwrite data that past records depend on; version it instead.
- Respect start and end times, time zones and date boundaries.
- Return clear errors (`backend/app/exceptions.py`), never raw exception text or a 500.

**Performance and operations**
- No N+1 queries: batch-load, and index foreign keys used in filters.
- Keep slow work (bulk email, large imports) out of the request where possible.
- Sort paged lists by a unique tie-breaker (e.g. `id`).
- Escape `%` and `_` in `LIKE` filters.
- Keep statement/lock timeouts and pool limits set.
- Staging never touches the production database.
- Keep models and migrations in sync; every schema change gets a migration with a working downgrade.

**Code health**
- Keep business logic out of route handlers; extract duplicated code instead of copying it.
- Give each domain term one meaning and use it the same way in code, endpoints, docs and UI.
