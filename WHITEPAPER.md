**Operational Pathways and the Project Tree:  
The Missing Per-User Execution Layer for Sovereign Multi-Agent Operating Systems**

**Author**  
Chaz J. Peterson  
9thRealm / Omnifusion AI  

**Version**  
1.0 — July 27, 2026  

**Affiliation**  
Independent Research — Sovereign Multi-Agent Systems  

---

### Abstract

Current multi-agent systems and agentic frameworks have made substantial progress on the technical substrate: model routing, tool use, memory architectures, planning loops, inter-agent communication, and hierarchical orchestration. What remains largely unaddressed is the user-specific execution layer that sits above that substrate. Without a durable, structured representation of the actual projects, businesses, revenue streams, and operational constraints that define a particular human operator’s world, even the most sophisticated multi-agent systems remain generic. They require constant re-prompting, suffer from repeated context reconstruction, and are difficult to transfer from one user to another.

This paper introduces two complementary constructs that close this gap: **Operational Pathways** and the **Project Tree**. Operational Pathways is a fixed, version-controlled operational runbook that every agent is required to consult before taking significant action. The Project Tree is a hierarchical, living map of a user’s real-world projects and businesses. Together they establish a clean separation between the fixed technical operating system and the personalized execution layer.

We describe the design principles, the concrete architecture used in a production multi-agent system, the template-based onboarding process that makes the system productizable, and the practical benefits observed when agents operate with an explicit Project Tree rather than relying solely on conversational context or ad-hoc memory. We argue that this layer is a necessary prerequisite for turning sovereign multi-agent systems from research prototypes into reliable, repeatable, installable products.

**Keywords**: multi-agent systems, agentic operating systems, operational pathways, project tree, user-specific execution layer, sovereign AI, system architecture, agent specialization

---

### 1. Introduction

The rapid development of multi-agent systems has focused almost exclusively on increasing technical capability. Modern frameworks now support concurrent agents, sophisticated tool use, persistent and hierarchical memory, reflection loops, and complex orchestration patterns. These advances are real and valuable. However, a practical problem has persisted across nearly every system the author has examined or built: the agents still lack a durable, structured understanding of *what* they are actually supposed to be working on for a specific human user.

In day-to-day operation, agents are typically given a powerful technical substrate and then repeatedly re-informed through conversation or short-lived context windows about the user’s current priorities, businesses, projects, and constraints. This approach is fragile. Context is lost between sessions. Agents reconstruct the same organizational understanding over and over. Transferring the system from one user to another requires extensive manual re-prompting. Over longer time horizons the system drifts as different agents form slightly different informal models of the user’s work.

The central claim of this paper is that a useful multi-agent operating system requires two distinct architectural layers:

1. A fixed technical substrate (the operating system itself).
2. A living, user-specific execution layer that maps the real projects, businesses, and operational reality of a particular human operator.

We call the second layer the combination of **Operational Pathways** and the **Project Tree**.

This separation of concerns is simple in concept yet surprisingly rare in current practice. Most systems collapse the two layers together or leave the user-specific layer entirely implicit. The result is systems that are powerful in demonstration and fragile in sustained, real-world use.

The remainder of this paper develops the design, architecture, implementation, and observed consequences of making the user-specific execution layer first-class.

---

### 2. Background and Related Work

The majority of published work and open-source frameworks in the multi-agent domain concentrate on the technical substrate. Representative systems provide mechanisms for agent spawning, role assignment, tool calling, short-term and long-term memory, planning, and inter-agent communication. Hierarchical patterns appear frequently, most often in the form of manager agents that delegate to specialist agents. These hierarchies describe relationships *between agents*, not relationships between the user’s actual projects.

Related ideas exist in adjacent domains. Organizational charts and OKR systems attempt to capture structure in human organizations. Project portfolio management tools maintain lists and hierarchies of initiatives. Knowledge graphs are used for enterprise search and retrieval. Configuration management databases track infrastructure components. None of these have been systematically elevated into a first-class, version-controlled, agent-mandatory component of a multi-agent operating system.

Memory systems and skill libraries are the closest analogues within the AI literature. While they allow agents to retain facts and procedures, they do not provide a coherent hierarchical map of the organizations, product lines, content channels, and revenue streams the agents are intended to serve. As a result, agents may remember individual details while still lacking a stable model of the overall landscape of work.

The present work does not claim priority on any single low-level technique. It claims that the explicit architectural separation between a fixed technical operating system and a living, hierarchical, user-specific Project Tree has been under-emphasized and is necessary for reliable long-horizon operation and for productization.

---

### 3. Problem Statement

When the user-specific layer remains implicit, several failure modes appear consistently:

- **Repeated context reconstruction**. Agents spend tokens and time re-deriving the user’s project landscape from conversation history or scattered memory entries.
- **Weak specialization**. Without a clear map of which projects exist and how they relate, agents cannot cleanly specialize or route work.
- **Poor transferability**. Moving the system from one human operator to another requires extensive manual re-contextualization.
- **Operational drift**. Over time, different agents or different sessions form slightly inconsistent models of priorities and structure.
- **Auditability gaps**. It becomes difficult to answer basic questions such as “What is this system currently responsible for?” or “Which projects fall under which division?”

These problems compound as the number of agents, nodes, and time horizons increase. They are not primarily failures of model capability; they are failures of architectural completeness.

---

### 4. Core Contribution

We propose a deliberate separation of concerns.

**Fixed Technical Substrate**  
This layer contains the multi-agent operating system itself: ranked agent hierarchy, memory substrates, safety and authority gates, structured handoff and checkpoint protocols, tool access patterns, and operational constraints that should remain stable across users. The goal is that this layer can be installed and run with minimal modification for different human operators.

**Living Execution Layer**  
This layer consists of two complementary artifacts:

1. **Operational Pathways**  
   A version-controlled operational runbook. Every agent is instructed to consult it before significant action. It records access methods, standing constraints, current state summaries, known failure modes and their resolutions, and procedural knowledge that should not be re-derived in every session.

2. **Project Tree**  
   A hierarchical, human-readable and agent-readable map of the user’s actual projects and businesses. The root of the tree is the parent company or primary identity. Top-level divisions group related work (for example Media, Health, Innovation, Finance, Commerce, Services). Individual projects, product lines, content channels, and supporting assets sit beneath those divisions.

The Project Tree is intentionally user-specific. Operational Pathways is largely shared infrastructure but may contain user-specific standing constraints. The two documents together give agents a stable, explicit model of both *how* the system operates and *what* it is operating on.

---

### 5. Architecture

#### 5.1 Fixed Technical Hierarchy
The reference implementation maintains a strict ranked hierarchy of agents together with specialized roles, persistent memory, safety gates, and structured handoff protocols. These components are designed to be independent of any particular user’s project landscape. Changes to the technical substrate can therefore be rolled out without rewriting the user’s Project Tree, and a new user can adopt the substrate without inheriting another user’s projects.

#### 5.2 Project Tree Structure
The Project Tree follows a simple hierarchical form:

```
Parent Company (Root)
├── Division
│   ├── Project / Business
│   ├── Project / Business
│   └── ...
├── Division
│   └── ...
└── ...
```

In the reference system the root is the parent company. Top-level divisions currently include Media, Health, Innovation, Finance, Commerce, and Services. Each division contains nested projects. Supporting private assets (for example character consistency files that must remain anonymous) are nested under the relevant public-facing project rather than living at the root.

The tree is stored as a version-controlled Markdown document. This choice prioritizes human readability, ease of editing, and straightforward parsing by agents over more complex graph database representations.

#### 5.3 Operational Pathways
Operational Pathways functions as the system’s mandatory runbook. It is deliberately kept dense and high-signal. Typical contents include:

- Concrete access methods for each surface and node
- Standing constraints and non-negotiable rules
- Current state notes
- Known gotchas and their resolutions
- Procedural knowledge that has already been paid for in earlier failures

Agents are instructed to treat the document as authoritative for operational questions rather than attempting to rediscover the same information through exploration or conversation.

#### 5.4 Discovery Mechanism
A single, well-defined pointer (recorded inside Operational Pathways) tells agents where the current live Project Tree resides. Because both documents are version-controlled, changes are auditable and reversible.

---

### 6. Implementation

In the reference system the following placement is used:

- The core repository contains a clean template at a designated templates location.
- The live user-specific Project Tree is maintained in a clear, discoverable location within the user’s instance of the system.
- Operational Pathways contains an explicit pointer to the current Project Tree.
- Agents receive standing instructions to consult both documents before major actions.

The template-based approach allows a new installation to bootstrap rapidly. A user (or an onboarding agent) then populates the tree with their actual organizational structure. Subsequent maintenance occurs through ordinary version control practices. Commit messages record the rationale for structural changes, providing an audit trail.

This design keeps the technical operating system clean and reusable while still giving each human operator a fully customized execution layer.

---

### 7. Observations and Benefits

After the Project Tree was introduced and consultation of Operational Pathways was enforced, several practical effects were observed:

- Noticeable reduction in repeated reconstruction of organizational context.
- Cleaner specialization of agents toward particular branches of the tree.
- Improved ability to bring additional nodes online without extensive re-prompting.
- Clearer answers to basic operational questions about scope and responsibility.
- A viable path to productization: a new user can install the fixed substrate and then generate or populate their own Project Tree.

The separation also made it possible to evolve the technical substrate independently of any particular user’s project landscape. Changes to agent hierarchy, memory systems, or safety gates no longer risked corrupting or invalidating the map of the user’s work.

---

### 8. Discussion

The Project Tree can be understood as a specialized hierarchical knowledge representation optimized for operational execution rather than open-ended retrieval. It is deliberately constrained to the user’s actual work. This constraint is a feature: it prevents the map from dissolving into a general knowledge graph that agents must constantly filter.

Operational Pathways serves a role analogous to a traditional system runbook or operations manual, elevated to a first-class, agent-mandatory artifact. Its value lies less in any single piece of information than in the guarantee that agents will not waste capacity re-deriving settled operational knowledge.

We believe the relative neglect of this layer in the broader literature stems from a research focus on general capability rather than on the practical problem of directing that capability toward one human’s ongoing, real-world work across long time horizons.

---

### 9. Limitations

The current design still relies on human or assisted curation of the Project Tree. Fully automatic discovery, maintenance, and pruning of the tree remain future work. The quality of agent behavior remains bounded by the completeness and accuracy of the tree itself.

The approach also assumes a relatively stable set of top-level divisions. Extremely fluid or rapidly shifting organizational structures may eventually require more dynamic or multi-view representations.

Finally, the benefits described are observational rather than the result of controlled ablation studies. More rigorous measurement is left to future work.

---

### 10. Future Work

Several directions appear promising:

- Assisted and eventually automated construction and maintenance of the Project Tree.
- Privacy-preserving analysis of structural patterns across multiple users’ trees.
- Tighter integration between the Project Tree and structured checkpoint / handoff systems.
- Visual interfaces that render the live Project Tree together with current agent activity.
- Formal or semi-formal verification that agents are complying with Operational Pathways constraints.

---

### 11. Conclusion

Technical capability alone is insufficient for useful long-horizon multi-agent systems. Agents require a durable, structured understanding of the specific projects and operational reality they are meant to serve. Operational Pathways and the Project Tree supply this missing layer. By cleanly separating the fixed technical operating system from the living, user-specific execution map, sovereign multi-agent systems become both more reliable in daily use and more productizable across different human operators.

The design is simple, implementable with ordinary version control, and has already demonstrated practical benefits in a working system. We release it in the hope that other practitioners will adopt, critique, and extend these constructs.

---

**References**

This version of the paper is grounded primarily in firsthand architecture and operational experience. Formal external citations will be added in subsequent revisions where background claims draw on specific published work. No external text or unique formulations have been incorporated without attribution.

---

**Appendix A — Reference Project Tree Structure**

The live Project Tree used in the reference implementation follows the hierarchical form described in Section 5.2. The concrete instance is maintained under version control in the accompanying repository and is intentionally excluded from this document to preserve the separation between the general architecture and any single user’s private operational details.

---

**End of Version 1.0**
