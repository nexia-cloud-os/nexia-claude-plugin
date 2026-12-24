---
name: nexia-administration
description: Inspect Nexia access, invite users or change permissions on a custom company role. For organization lookup alone use organization tools.
---

Use permission.read only for the caller's visible delegated scope. Missing entries do not prove account-wide denial. Verify the target and existing grants through authorized reads. If effective access or affected users cannot be fully established, state the uncertainty. Never escalate privileges to complete a lookup.

For core.setup.user.invite confirm the exact email and required legal_entity before sending. For company-wide core.setup.role.create and core.setup.role.permissions.change omit legal_entity. Show added and removed keys, unchanged permissions and affected scope before confirmation. A change to a shared role affects its members. Never change the whole role to revoke access for one person. If membership editing is unavailable, explain the limit.

Stop on denial. Never self-approve. Distinguish invitation sent, approval pending and change applied. Check current state before repeating an uncertain operation.
