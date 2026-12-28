---
name: nexia-processes
description: Inspect Nexia workflow runs, start or cancel an execution, handle assigned tasks or draft a process definition. Use approvals for a filed approval decision.
---

Use direct tools as listed. If process.instance.read appears inside process.operations.read, first get its schema with mcp.operation.describe. For *.operations.* calls, set exactly one key inside arguments. Use the operation name as that key and its input object as the value. Never add a separate operation field. For changes in these groups keep client_request_id and any outer scope fields outside arguments. Never switch routes to bypass a denial.

For an execution use process.instances.list only if the run is unknown. Pass its verified id as processInstance to process.instance.read. When grouped, call process.operations.read with input like {"arguments":{"process.instance.read":{"processInstance":123}}}, replacing 123 with the actual run ID. Report visible steps, owners and blockers from execution history. For design use process.catalog and process.document.read. Clarify triggers, owners, decisions and exceptions before process.compose. A draft does not publish or start a process.

Confirm each change against the exact version and target. For process.instance.start use a published executable process and its start event. If waiting for a form, collect the returned fields for process.instance.start_form.submit instead of starting again. For process.instance.cancel review child runs and the reason first.

Use process.user_task.read before acting. Check actions and form. Never guess a missing state_version or field key. For process.user_task.reassign choose from process.user_task.reassign_targets and include the reason. For process.user_task.complete use the assigned task's current state_version and exact form keys with evidenced values. On conflict reread and reconfirm. On timeout inspect state. Never restart an uncertain execution. Stop on denial.
