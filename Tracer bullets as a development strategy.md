---
type: atomic
created: "2026-02-22"
tags:
  - "#software"
  - "#mental-model"
links:
  - "[[The Pragmatic Programmer lit note]]"
  - "[[Feedback loops are the engine of system behavior]]"
---

# Question

What makes tracer bullets different from prototyping?

# Evidence

From [[The Pragmatic Programmer lit note]]: Tracer bullets are end-to-end implementations through all layers of an application — thin but real. A prototype is disposable; tracer bullet code is kept and built upon.

The key advantage is immediate feedback. Instead of building layer by layer (database, then API, then frontend) and hoping they integrate, you build one thin path through everything. You see immediately if your architecture works.

This connects to [[Feedback loops are the engine of system behavior]] — tracer bullets create a tight feedback loop between design decisions and real behavior.

# Conclusion

Use tracer bullets when you need to validate architecture under real conditions. Use prototypes when you need to explore a specific technical question you plan to throw away. The distinction matters because tracer bullet code forms the skeleton of your production system.
