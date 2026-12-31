---
'@modelcontextprotocol/codemod': patch
---

Reuse a type-only `z` import from `zod` or `zod/v4` as a value import when wrapping raw schemas with `z.object()`. This avoids a duplicate identifier and keeps other type imports type-only.
