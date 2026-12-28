---
name: nexia-signatures
description: Inspect, prepare, send, resend, reissue or cancel Nexia electronic signature requests, including batches. Never sign for another person.
---

Use direct tools as listed. If signature.request.status appears inside signature.operations.read, first get its schema with mcp.operation.describe. For *.operations.* calls, set exactly one key inside arguments. Use the operation name as that key and its input object as the value. Never add a separate operation field. For changes in these groups keep client_request_id and any outer scope fields outside arguments. Never switch routes to bypass a denial.

Use signature.request.list for unknown sent IDs, signature.request.status for progress and allowed actions, signature.request.timeline for events and signature.signed_document.read for completed documents. Stop on denial. For an unsent draft use signature.request.read. Check signature.request.current before creating a one-time draft with signature.request.prepare. Confirm draft creation or rendering before writing. Use signature.request.preview for the saved revision. Review the saved revision and confirm recipients in order, channel, authentication and expiry before signature.request.send.

For signature.request.resend verify the participant and original channel. For an expired request check eligibility for signature.request.reissue and confirm the frozen document, recipients and new expiry. Confirm cancellation separately. On uncertain delivery inspect status without sending again.

For a batch, use signature.request_batch.preview on the saved selection. Obtain explicit confirmation of the exact preview, recipients, channels and expiry before signature.request_batch.approve. Reuse the creation operation_id and returned previewed_selection_revision and semantic_hash. If selection changes, preview again. Check signature.request_batch.read and report counts by status. Retry only confirmed failed IDs after review via signature.request_batch.retry_failed.
