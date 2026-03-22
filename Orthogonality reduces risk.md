---
type: atomic
created: "2026-02-25"
tags:
  - "#software"
  - "#mental-model"
links:
  - "[[The Pragmatic Programmer lit note]]"
---

# Question

Why does orthogonality reduce risk in software systems?

# Evidence

From [[The Pragmatic Programmer lit note]]: Orthogonal components are independent — changing one doesn't affect others. This gives you:
- Localized bugs (a failure in one component doesn't cascade)
- Easier testing (test each component in isolation)
- Simpler reasoning (understand one piece without understanding everything)

Non-orthogonal systems are fragile because changes propagate unpredictably. You fix a bug in the payment module and the notification system breaks.

# Conclusion

Design for orthogonality by minimizing coupling between components. Each module should have a single, well-defined responsibility and communicate through narrow interfaces. The cost is slightly more upfront design; the payoff is dramatically lower maintenance burden.
