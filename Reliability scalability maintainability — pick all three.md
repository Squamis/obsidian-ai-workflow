---
type: atomic
created: "2026-03-21"
tags:
  - "#software"
  - "#mental-model"
links:
  - "[[Designing Data-Intensive Applications lit note]]"
  - "[[Orthogonality reduces risk]]"
  - "[[Systems over goals]]"
---

# Question

Are reliability, scalability, and maintainability actually trade-offs?

# Evidence

From [[Designing Data-Intensive Applications lit note]]: Kleppmann frames these as three independent design goals, not a "pick two" triangle. Each can be pursued without sacrificing the others — IF you design for them from the start.

The key is [[Orthogonality reduces risk]]: when components are independent, you can improve reliability (better error handling in one module) without hurting scalability or maintainability.

And [[Systems over goals]]: these aren't aspirations, they're properties of well-designed systems. You don't "aim for reliability" — you build systems with redundancy, testing, and graceful degradation.

# Conclusion

The three "-ilities" aren't trade-offs — they're orthogonal design concerns. Treating them as a "pick two" triangle is a failure of system design, not an inherent constraint.
