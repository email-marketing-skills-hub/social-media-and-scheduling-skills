# Social scheduling CSV: neutral review schema

Use UTF-8 and one header row. Use one row per platform/account/format; quote commas, actual newlines and double quotes with a real CSV writer when available. If opening untrusted copy in a spreadsheet, import text columns explicitly as text or escape spreadsheet-formula-like strings in a separate review copy; quoting alone does not prevent formula interpretation. Preserve unmodified caption text for a separately reviewed publishing handoff.

| Column | Meaning |
| --- | --- |
| post_id | Stable unique ID for the destination row. |
| platform, account | Network and plain account label; no credentials. |
| format | Intended format, verified before importing into a scheduler. |
| local_datetime, timezone | ISO local datetime and IANA zone; both blank if the time is unknown or ambiguous. |
| utc_datetime | Equivalent ISO UTC timestamp ending in Z; blank if time is not set. |
| copy, asset, alt_text | Exact draft, approved path or pending asset spec, and relevant alt text. |
| cta_url, utm_content | Destination and stable attribution value where links suit the format. |
| approval_status | draft, needs_review, approved, or blocked. No approval inferred from plan creation. |
| owner, notes | Human reviewer or asset owner; constraints, known issues, or where to put the link. |

For international teams, verify local-to-UTC conversion with time zone data at the event date. If the local wall time is repeated or absent at daylight saving changeover, leave unset or confirm the intended offset before export. Validate account, rights, links, time, format, and approval for each row. If an import template omits the account or time zone, preview in the intended workspace and verify the actual interpretation before proceeding. Never mark draft rows as approved. This review sheet is not a universal scheduler importer.
