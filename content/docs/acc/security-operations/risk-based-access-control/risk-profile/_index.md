---
date: "2026-12-16T12:00:00+09:00"
title: "Risk Profiles for Access Decisions"
weight: 1
prev: "/docs/acc/security-operations/risk-based-access-control"
next: "/docs/acc/security-operations/risk-based-access-control/risk-levels-and-controls"
---

A risk profile describes the characteristics and operating envelope of a configured system operating under a principal that matter when evaluating access requests. It helps decision makers understand what a person, service, or agent can reach and do, how independently it can act, what information it handles, and which safeguards are available.

For clarity, the **principal** is the identity recognized by the authorization system (for example, a person, service, or agent). The **configured system** is the deployed arrangement operating under that identity: it may include an AI model, agent software, prompts and instructions, runtime, tools, integrations, permissions, and data connections. The principal and configured system are related but not interchangeable: the principal answers *who is acting*, while the configured system describes *what is deployed and how it is set up*. This profile describes the configured system and its operating boundary in relation to the principal; it does not treat the model alone as the actor or as proof of effective access.

A profile is context for authorization, not an authorization decision or a universal risk score. It describes a principal and its configured environment; each requested action still needs evaluation against its target, purpose, and current context. The same agent may safely read one resource, need approval to update another, and be prohibited from a separate operation.

## Executive Summary

Use seven complementary dimensions to describe a configured system: capability, autonomy, data, action, impact, exposure, and control. Together they make assumptions visible and support a more complete review than a model name or a single risk label can provide.

The dimensions describe different things. Capability concerns what the configured system can do; autonomy concerns how much discretion it has. Data describes information and handling requirements; action describes operations the principal can perform. Impact describes potential consequences, exposure describes interaction with people, systems, and untrusted inputs, and control describes the safeguards that constrain and observe behavior.

The dimensions should not be collapsed into one number without a defined method. Ordinal descriptions can help compare profiles over time, but a level in one dimension is not automatically comparable to the same level in another. Risk evaluation and control decisions also depend on the particular action, resource, and context.

## Core Concepts

### Scope the profile to the configured system

Assess the system as it is configured and operated, including the model or software, prompts and instructions, tools, runtime, permissions, integrations, and relevant data connections. A model name, benchmark, or advertised capability does not establish what a deployed system can actually do. Conversely, narrow permissions may limit a capable model's practical reach.

Record enough context for another reviewer to interpret the profile: the principal and deployment being described, the environment and scope, the evidence used, and when the profile was last reviewed. Update it when tools, permissions, data sources, runtime safeguards, or autonomy change.

### The seven dimensions

#### Capability

Capability describes what the configured system can actually do. Consider reasoning and planning, retrieval, code execution, tool use, multi-step workflows, self-correction, and coordination with other systems or agents. Base the description on enabled functions and reachable resources rather than a model's theoretical potential.

Capability is not permission. A system may be technically able to produce code while its runtime prevents code execution; an exposed tool may be callable while authorization still denies a particular operation.

#### Autonomy

Autonomy describes the discretion the system has while pursuing a task. It can range from responding to a direct instruction, to preparing a recommendation, to acting only after approval, to bounded execution within pre-defined limits, or to sustained goal-directed behavior.

Autonomy is not the same as capability. A system with broad reasoning and tool-use capability may operate under close supervision. A simple automation may have little reasoning capability yet still execute a consequential operation without a person reviewing each action.

#### Data

Data describes the sensitivity and handling requirements of information the principal can access, derive, retain, or disclose. Consider data classification, tenant boundaries, retention, permitted use, and whether the system can combine sources to infer more than any source reveals alone.

Classification is evidence for a decision, not the decision itself. Authorization also depends on who is requesting access, for what purpose, to which resource, and through which action and context.

#### Action

Action describes the operations the principal can perform. Distinguish reading, analyzing, generating, writing, executing, deleting, committing, approving, and delegating. Consider the target, scope, reversibility, and whether the operation causes an external transaction or changes another principal's authority.

Ordinary writes are not equivalent to commits, approvals, or transactions. Delegation deserves explicit attention because it can extend effective authority beyond the original principal or task.

#### Impact

Impact describes the potential consequences of error, misuse, or compromise. Consider effects on people, information, systems, finances, service continuity, and affected parties. The same action can have different consequences depending on the resource and the surrounding business or safety context.

Impact describes potential consequences; it does not say how likely an event is. Keep that distinction when a later risk evaluation considers both impact and likelihood.

#### Exposure

Exposure describes how broadly the principal interacts with external users, networks, services, tools, and untrusted inputs. Consider which interfaces are reachable, which parties can influence inputs, how many systems can be contacted, and whether actions can cross trust boundaries.

Exposure is not simply a count of integrations. A narrowly scoped connection to an untrusted source can matter more than several isolated, well-controlled internal interfaces.

#### Control

Control describes safeguards available to constrain, observe, interrupt, reverse, and audit behavior. Examples include scoped permissions, isolation, approval gates, rate limits, monitoring, rollback, revocation, and separation of duties.

Describe both the safeguard and its effectiveness for the configured path. A control that exists on paper but can be bypassed, is not applied to the relevant operation, or cannot be verified should not be treated as fully effective. Control is a risk-treatment factor, not an additional threat to add blindly to a score.

### Describe dimensions without false precision

Teams can use qualitative descriptions or a consistent ordinal scale when it helps them communicate. For example, a scale from 1 to 5 may indicate increasing breadth or discretion within one dimension. State what each level means for that dimension and record the supporting evidence.

Do not assume that a level of 4 for autonomy equals a level of 4 for data sensitivity, or that adding the seven values produces a meaningful total. Dimensions have different meanings and units. A profile organizes relevant facts; a separate risk evaluation must explain how those facts affect a particular decision.

### Compare profiles through examples

The examples below show how dimensions work together. They are not fixed risk classifications; actual decisions depend on configuration, requested operation, resource, and context.

| Configured principal                                              | Profile characteristics to examine                                                                                                                                                                                                | Why one dimension is insufficient                                                                                                           |
| ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Read-only assistant summarizing internal documents                | Retrieval and summarization capability; direct response to user instructions; internal data scope; read and analyze actions; possible impact of inaccurate summaries; source and user exposure; read-only permissions and logging | Read-only access limits writes, but data sensitivity, source scope, and disclosure controls still matter.                                   |
| Agent searching across data sources and preparing recommendations | Cross-source retrieval; delegated or multi-step work; sensitivity and combination of sources; read, analyze, and generate actions; influence of recommendations; number of connected systems; source-specific access and review   | A recommendation may not change a record directly, yet it can expose combined information or influence a consequential human decision.      |
| Agent that updates business records or performs external actions  | Tool and workflow capability; degree of autonomy; data handled; write, execute, or transaction actions; affected people and operations; external interfaces; approvals, limits, rollback, and audit                               | The action and its reversibility can change the decision even when the principal and its baseline profile stay the same.                    |
| Highly capable agent with narrow tools and strong supervision     | Broad reasoning or planning capability; bounded task autonomy; limited data and action scope; potential impact if limits fail; restricted exposure; short-lived authority, approval, isolation, and monitoring                    | High capability does not by itself establish high operational risk when effective safeguards limit reach; safeguards still need validation. |

## Implementation and Operations

### Maintain a useful profile

For each principal or configured system, document the seven dimensions in language reviewers can verify. Link claims to observable configuration or evidence where practical, and distinguish confirmed properties from assumptions. Note the operational boundary: what is intentionally reachable, which actions are unavailable, and where a policy decision is still required.

Revisit the profile when model or software versions, prompts, tools, integrations, permissions, data access, runtime controls, or autonomy change. Also review it after incidents or when monitoring shows that assumptions no longer hold. A profile should inform reviews without replacing request-level authorization or ongoing control testing.

For how a profile contributes to a specific access decision, see [Risk-Based Access Control](/docs/acc/security-operations/risk-based-access-control/). For related concepts, see [Authorization Models & Policy Systems](/docs/acc/authorization-systems/authorization-models/), [Workload, Machine, and Non-Human Identity](/docs/acc/identity-foundations/nonhuman-identity/), [AI Agents & Autonomous Authorization](/docs/acc/ai-emerging-systems/ai-agents/), and [Classification and Handling](/docs/data/security/classification-and-handling/).
