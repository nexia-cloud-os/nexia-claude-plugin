---
name: nexia-organization
description: Resolve Nexia workspace identity, organization membership and authorized legal entity or operating unit targets. Use administration for invitations and access changes.
---

Use user.read without arguments for the connected context. For a resource-specific request find the resource_key with data.catalog only if unknown, then pass it to organization.targets. Preserve each returned entity and unit pair. An empty target list can mean workspace-wide permission. Check the authorized resource result before reporting denial. Never invent an entity or reuse a unit under another entity.

For unspecified business reads cover and label the authorized scope. For a named target resolve ambiguous matches first. If the requested organization is outside scope, stop without substituting another. Distinguish current membership from employment history. Do not infer payroll, reporting lines or permissions from a name or title. Use app.action.catalog only for requested authorized personnel operations.
