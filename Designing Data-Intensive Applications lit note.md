---
type: literature
title: Designing Data-Intensive Applications
author: Martin Kleppmann
source: book
date-read: 2026-03
tags:
  - "#lit"
  - "#book"
  - "#reading"
---

# Chapters
1. Reliable, Scalable, and Maintainable Applications
2. Data Models and Query Languages
3. Storage and Retrieval
4. Encoding and Evolution
5. Replication
6. Partitioning
7. Transactions
8. The Trouble with Distributed Systems

# Notes on the text itself

-- "An application has to meet various requirements in order to be useful. There are functional requirements and nonfunctional requirements (reliability, scalability, maintainability)." (Ch.1) -- Framing the -ilities as first-class design concerns, not afterthoughts.

-- "The limits of my language mean the limits of my world." (Ch.2, quoting Wittgenstein) -- Data models shape how we think about problems. Choosing the wrong model constrains what you can express.

-- "If a machine can do the same work for you, let it." (Ch.3) -- On indexing: the point of a database is to avoid reading everything. Same principle applies to note-taking systems.

# Major takeaways

- The three design goals: reliability, scalability, maintainability
- Data models constrain your thinking — choose carefully
- Replication and partitioning are fundamentally about trade-offs, not solutions
- [[Data models shape how you think]]
- [[Reliability scalability maintainability — pick all three]]
- [[CAP theorem is about trade-offs not choices]]

# To Process
- [[Data models shape how you think]]
- [[Reliability scalability maintainability — pick all three]]
- [[CAP theorem is about trade-offs not choices]]
- Connection to [[Thinking in Systems by Donella Meadows lit note]] — distributed systems are complex adaptive systems
