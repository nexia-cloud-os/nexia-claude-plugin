---
name: nexia-processes
description: Inspect Nexia workflow runs, start or cancel an execution, handle assigned tasks or draft a process definition. Use approvals for a filed approval decision.
---

Use the current tool list. If process.instance.read appears inside process.operations.read, call that group with only "process.instance.read" inside arguments, mapped to its input object. Apply the same rule to other grouped operations. For grouped changes keep client_request_id and any outer scope fields outside arguments. Use direct tools as listed. Check mcp.operation.describe when available if inputs are unclear. Never switch routes to bypass a denial.

For an execution use process.instances.list only if the run is unknown. Pass its id as processInstance to process.instance.read. Report visible steps, owners and blockers from execution history. For design use process.catalog and process.document.read. Clarify triggers, owners, decisions and exceptions before process.compose. A draft does not publish or start a process.

Confirm each change against the exact version and target. For process.instance.start use a published executable process and its start event. If waiting for a form, collect the returned fields for process.instance.start_form.submit instead of starting again. For process.instance.cancel review child runs and the reason first.

Use process.user_task.read before acting. For process.user_task.reassign choose from process.user_task.reassign_targets and include the reason. For process.user_task.complete use the assigned task's current state_version and exact form keys with evidenced values. On conflict reread and reconfirm. On timeout inspect state. Never restart an uncertain execution. Stop on denial.
