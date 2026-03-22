---
type: atomic
created: "2026-03-21"
tags:
  - "#software"
  - "#mental-model"
links:
  - "[[Designing Data-Intensive Applications lit note]]"
  - "[[Second-order thinking separates good from great decisions]]"
---

# Question

Why is CAP theorem commonly misunderstood?

# Evidence

From [[Designing Data-Intensive Applications lit note]]: CAP says during a network partition, you must choose between consistency and availability. But partitions are rare — most of the time you get all three.

The real insight is about trade-off awareness, not permanent sacrifice. You don't "pick CP or AP" for your whole system — you make different trade-offs for different operations. User login needs consistency; a news feed can tolerate staleness.

This requires [[Second-order thinking separates good from great decisions]]: the first-order reading of CAP ("pick two") is misleading. The second-order reading is about context-dependent trade-offs.

# Conclusion

CAP theorem is a tool for thinking about trade-offs in specific failure scenarios, not a permanent classification of your database. Different parts of your system can and should make different choices.
