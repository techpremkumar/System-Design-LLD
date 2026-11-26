# System Design — HLD & LLD

A practical, continuously evolving knowledge base for **High-Level Design (HLD)** and **Low-Level Design (LLD)**. This repository organises system design concepts, architecture fundamentals, implementation principles, trade-offs, and interview preparation notes.

The objective is to understand how to design software that is **scalable, reliable, maintainable, and extensible**—and how to translate those designs into clean code.

---

## Repository roadmap

### High-Level Design (HLD)

| Area | Topics |
| --- | --- |
| [01. Fundamentals](./01-fundamentals/README.md) | System design overview and why it matters |
| [02. HLD vs. LLD](./02-hld-vs-lld/README.md) | Design scope and the relationship between architecture and implementation |
| [03. Scalability](./03-scalability/README.md) | Vertical and horizontal scaling |
| [04. Load Balancing](./04-load-balancing/README.md) | Load balancers, types, and routing algorithms |
| [05. Rate Limiting](./05-rate-limiting/README.md) | Request control and common rate-limiting algorithms |

### Low-Level Design (LLD)

Planned areas for expansion:

- Object-oriented design and UML class diagrams
- SOLID principles and composition
- Design patterns and practical applications
- API and object modelling
- Extensible, testable class design
- LLD case studies and implementation exercises

### Further HLD topics

Planned areas for expansion:

- Requirements and capacity estimation
- API design and communication protocols
- Caching and content delivery networks
- Database selection, indexing, replication, and sharding
- Message queues and event-driven architecture
- Consistency, availability, and fault tolerance
- Observability, security, and deployment architecture

---

## Suggested learning sequence

1. Start with the fundamentals and clarify functional and non-functional requirements.
2. Learn scaling, load balancing, and rate limiting.
3. Study storage, caching, messaging, and distributed-system trade-offs.
4. Practise designing end-to-end systems using HLD.
5. Strengthen object-oriented modelling, SOLID, and design patterns.
6. Implement LLD case studies with clean code and tests.

---

## How each topic should be documented

Use a consistent structure when adding or improving notes:

1. **Concept** — Define the idea in clear terms.
2. **Problem** — Explain the engineering problem it solves.
3. **How it works** — Describe the flow, components, or algorithm.
4. **Example** — Include a practical scenario or code sample.
5. **Trade-offs** — Document advantages, limitations, and alternatives.
6. **Interview notes** — Add relevant questions and design decisions.

Use diagrams where they make request flows or component relationships easier to understand. Keep examples technically accurate and distinguish general principles from implementation-specific behaviour.

---

## Repository conventions

- Use descriptive, lowercase filenames and folders.
- Keep one focused topic per document.
- Prefer Markdown headings, tables, and fenced code blocks.
- Add diagrams and examples when they improve understanding.
- Link every new topic from this README.
- Mark unfinished sections as planned rather than implying they are complete.

---

## Current status

The repository currently contains introductory material on system design, HLD vs. LLD, scalability, load balancing, load-balancer algorithms, and rate limiting. The LLD case studies and additional HLD areas are planned for future additions.

---

## Purpose

Built as an engineering learning resource for software developers and students preparing for system design discussions and software engineering interviews.
