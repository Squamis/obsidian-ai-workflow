---
type: atomic
created: "2026-02-20"
tags:
  - "#software"
  - "#mental-model"
links:
  - "[[The Pragmatic Programmer lit note]]"
---

# Question

What does DRY (Don't Repeat Yourself) actually mean?

# Evidence

From [[The Pragmatic Programmer lit note]]: "Every piece of knowledge must have a single, unambiguous, authoritative representation within a system."

The common misunderstanding is that DRY means "don't have similar-looking code." But two functions can be identical in structure while representing completely different domain concepts. Merging them would create coupling where none should exist.

The real violation is when the same business rule or piece of domain knowledge exists in two places that can get out of sync.

# Conclusion

DRY is about knowledge duplication, not code duplication. Before refactoring "duplicate" code, ask: do these represent the same piece of knowledge, or do they just happen to look alike right now? If they represent different concepts, let them evolve independently.
