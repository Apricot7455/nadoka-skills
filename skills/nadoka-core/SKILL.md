---
name: nadoka-core
description: Work in nadoka. Projects and Spaces through MCP. Use when locating, reading, creating or updating a Space, attaching files, continuing a person's or agent's work, or recovering and verifying a save.
---

# nadoka. operations

A Project defines access and groups Spaces. A Space is a persistent canvas with a revision. Blocks, files and authored UI have stable identities. Continue within the Space and objects the user chose.

1. Resolve the target. Use an explicit Project or Space ID when the user gives one. Otherwise list authorized candidates and ask if more than one plausible target remains. Read the target Space once for its current data, revision and capabilities. Read additional material only if it could change the result.
2. Choose the smallest operation that satisfies the request. Use advertised MCP tools and current schemas. Keep independent Project facts, Space content, arrangement and asset/UI versions distinct. Use the focused [workflows](references/workflows.md) for creation, files or continued work.
3. Apply one narrow batch where supported. Keep unaffected content, IDs, presentation, local task marks and user positions. Use the current revision and one stable operation ID per payload. Keep evidence and attribution attached to the objects they describe.
4. Confirm the receipt and read the authoritative object again. For lost replies, resend the identical request. For a revision conflict, reread and reconcile against the user's intent before issuing a new operation. For access or partial failure, see [recovery](references/recovery.md).

For app code, choose a user operation and its expected result before writing. Follow [verify an app](references/verify-app.md) when the connection offers `preview_app`. Test the change on the isolated copy at both widths. For a stateful edit, reopen the copy and check the new value. Fix the issue and repeat the failing path before using the exact reviewed draft. A returned image alone cannot confirm a write.

After creation returns a Space ID, use that ID for refinements and preview recovery. One successful read at the final revision confirms the saved content. Use previews to answer visual questions separately. Render the needed views and repeat only after a relevant change or a diagnosed transient failure.

For long work, use advertised work reporting when appropriate and attach its ID to applicable saves. Send only meaningful transitions and mark the outcome after confirmation. Use prior work as context and verify material claims against the current Space and its sources.

- [Product model and access](references/product-model.md) for object lifecycles and capability checks.
- [Tool guide](references/tools.md) for tool selection, important inputs, results and common recovery paths.

For a visual composition, independently use nadoka-visual when available. Core's read, patch and verification workflow applies with either skill configuration.
