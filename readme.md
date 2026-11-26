# System Design — HLD & LLD

A structured engineering knowledge base covering **High-Level Design (HLD)** and **Low-Level Design (LLD)**, with practical examples, architecture concepts, design trade-offs, and interview-oriented notes.

The goal of this repository is to build a strong foundation for designing **scalable, reliable, maintainable, and extensible software systems**.

---

## Contents

### 1. System Design Fundamentals
- What is System Design?
- Why System Design matters
- HLD vs. LLD
- Functional and non-functional requirements
- Scalability, availability, reliability, and maintainability

### 2. High-Level Design (HLD)
| Topic | Description |
| --- | --- |
| [HLD vs LLD](./2.%20HLD%20vs%20LLD) | Understand design scope and system architecture |
| [Scaling](./3.Scalling) | Vertical and horizontal scaling |
| [Load Balancer](./4.load%20Balancer) | Traffic distribution and high availability |
| [Types of Load Balancer](./Types%20of%20Load%20balancer) | Hardware, software, and Layer 4 concepts |
| [Load Balancer Algorithms](./6.Load%20Balancer%20Algorithms) | Round Robin, Least Connections, IP Hash, and more |
| [Rate Limiting and Algorithms](./7.Rate%20limiter%20and%20%20Algorithms) | Protect services using common rate-limiting strategies |

### 3. Low-Level Design (LLD)
Planned learning areas:
- Object-oriented design principles
- SOLID principles
- UML and class diagrams
- Design patterns
- Interfaces, abstractions, and composition
- Extensible class and API design
- Object modelling and design exercises

---

## Learning Path

1. Understand system design fundamentals and requirements.
2. Learn scalability, load balancing, and traffic management.
3. Study caching, databases, messaging, and distributed-system concepts.
4. Practise HLD case studies and architecture trade-offs.
5. Learn object modelling, SOLID, and design patterns.
6. Implement LLD problems with clean, testable code.

---

## How to Study Each Concept

For every topic, aim to document:

1. **Definition** — What is it?
2. **Problem** — Why do we need it?
3. **Architecture** — How does it work?
4. **Example** — A practical use case.
5. **Trade-offs** — Advantages, limitations, and alternatives.
6. **Interview perspective** — Common questions and design decisions.

---

## Repository Structure

```text
System-Design-LLD/
├── README.md
├── 01-fundamentals/
├── 02-hld/
│   ├── scaling
│   ├── load-balancing
│   ├── load-balancer-algorithms
│   └── rate-limiting
├── 03-distributed-systems/
├── 04-databases-and-storage/
├── 05-caching-and-messaging/
├── 06-lld/
│   ├── solid-principles
│   ├── uml-and-class-diagrams
│   ├── design-patterns
│   └── case-studies
└── 07-interview-practice/
```

*The structure above is the recommended target layout; existing notes are linked above and have not been moved.*

---

## Who Is This For?

- Developers learning system design
- Students preparing for software engineering interviews
- Engineers revising HLD and LLD fundamentals
- Anyone interested in scalable backend architecture and clean object-oriented design

---

## Progress

This repository is continuously evolving. Topics are added and refined as concepts are studied and practical examples are developed.

---

## Contributing to Your Own Learning

When adding a new topic:
- Use a clear, descriptive filename.
- Keep explanations concise and technically accurate.
- Include diagrams or code examples where they add value.
- Document limitations and trade-offs.
- Link the topic from this README.

---

**Built as a practical learning resource for software engineering and system design.**
