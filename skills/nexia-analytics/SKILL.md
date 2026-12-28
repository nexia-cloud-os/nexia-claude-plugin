---
name: nexia-analytics
description: Run, revise, share, schedule or export a saved Nexia report, or design a dashboard. Use records for one-off calculations from business rows.
---

Use direct tools as listed. If report.read appears inside report.operations.read, first get its schema with mcp.operation.describe. For *.operations.* calls, set exactly one key inside arguments. Use the operation name as that key and its input object as the value. Never add a separate operation field. For changes in these groups keep client_request_id and any outer scope fields outside arguments. Never switch routes to bypass a denial.

Find an unknown report with report.list, then inspect report.read for revision and scope. For report.revision.query pass report and revision IDs and one authorized entity per call in organization_target.legal_entity_public_ids. Cover the requested scope. Preserve units, periods and missing coverage. Never sum overlapping groups or average averages.

Preview a metric using dashboard.composition.catalog and dashboard.composition.preview. For dashboard.compose select a registered recipe or choose widgets from dashboard.widgets. Label the result unsaved. Confirm the previewed filters and measure before report.save creates a report or its next revision.

Before any change confirm its exact scope and effects. Before report.share.replace read existing grants, resolve recipients with report.share.subjects and show the complete resulting list. Preserve unrelated grants. Sharing a report does not grant source access. For report.schedule.manage or report.export.manage confirm the pinned revision, legal entity, destination and any timing or time zone. Check report.schedule.read or report.export.read before retrying. Report queued, failed and completed outcomes separately. Stop on denial.
