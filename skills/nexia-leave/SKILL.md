---
name: nexia-leave
description: Check only the connected user's own Nexia leave balance or personal attendance for a period. For policy wording use published knowledge. This skill never submits or approves leave.
---

Use user.read without arguments for the connected work context. Resolve multiple matching contexts before querying. For a relative period use the applicable local calendar and state the dates. Discover the personal operation with app.action.catalog using subject_population=self and a focused semantic_query covering the needed values. Do not assume an app key or fall back to a team search.

Use the same result's action key, operation, catalog_sha256 and scope in app.action.read. Match the returned schema, including the selected work_context_ref only when requested. Refresh stale discovery once. If unavailable or denied, explain the limit without inferring a zero balance.

Report period, units, available balance and pending deductions only when returned. Avoid deducting pending days twice. Distinguish missing attendance entries from confirmed absences. Never infer another person's records from the caller's access.
