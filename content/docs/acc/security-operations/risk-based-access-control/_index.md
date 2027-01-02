---
date: "2026-12-14T12:00:00+09:00"
title: "Risk-Based Access Control"
weight: 0
prev: "/docs/acc/security-operations"
next: "/docs/acc/security-operations/risk-based-access-control/risk-profile"
---

Risk-based access control makes authorization sensitive to the risk of a specific action in its current context. A decision considers who or what is requesting access and what permission is requested, then evaluates the potential harm and the safeguards that apply to that request.

Here, **risk-based access control** means using risk assessment to inform an authorization decision. It is distinct from **Role-Based Access Control (RBAC)**, where permissions are assigned to roles and roles to principals. The shared acronym can cause confusion, so this page spells out both meanings.

### Terminology and system boundary

In this page, **AI model** means the computational model that processes input and produces outputs. The word *model* can also refer to an operating model, conceptual model, or other non-AI construct; references to the AI component are therefore written as **AI model** where the distinction matters. An AI model is not, by itself, the complete agent or the identity under which an action is authorized.

An **AI agent** is a software system that uses an AI model to pursue a task, determine or sequence steps, and, when configured to do so, invoke tools. The **runtime** is the execution environment in which the agent operates and where technical boundaries such as isolation, credentials, and resource access are applied. A **tool** is an interface through which the agent can request an operation from another system; making a tool available does not by itself authorize every operation exposed by that tool.

A **principal** is the identity recognized by the authorization system as requesting or performing an action. It may represent a person, service, or agent. In an agent workflow, the AI model is generally a component used by the agent, while the agent's execution identity is the principal evaluated for access. If the agent acts on behalf of a person or another principal, that delegation and its limits must also be considered.

Keep **capability** separate from **permission**. Capability describes what a component or configured system can technically do; permission describes what policy authorizes a principal to do with a particular resource and under stated conditions. A model may have the capability to generate code, for example, while the runtime prevents execution and the principal has no permission to modify a repository. **Autonomy** describes the discretion the agent has in selecting or carrying out steps; it does not independently grant permission.

## Executive Summary

Risk assessment complements an authorization model; it does not replace identity, entitlement, policy, or enforcement. A role or other entitlement can establish what a principal may generally request. Attributes, relationships, and explicit policy then determine whether the particular request is allowed. Risk can inform that decision, for example by requiring additional approval, narrowing scope, or denying an action whose potential impact exceeds accepted limits.

The relevant risk is not a permanent label attached to a user or agent. It changes with the requested action, target resource, user intent and delegation, environment, session, and available safeguards. Risk scores can help compare or route decisions, but they are estimates that depend on assumptions and evidence. They are not objective measurements or substitutes for policy, accountability, and human judgment.

## Core Concepts

### Identity, entitlement, capability, and decision

These concepts answer different questions:

- **Identity** identifies the principal making a request, such as a person, service, or AI agent. In delegated work, the executing principal and the person on whose behalf it acts may differ.
- **Entitlement** is a standing or administratively granted permission structure, such as a role, group membership, or policy grant.
- **Capability** is bounded authority to perform an operation, often limited to a resource, action, time window, or task.
- **Authorization decision** applies policy to a particular request and returns an outcome such as allow, deny, or allow with obligations.
- **Risk assessment** estimates potential harm and uncertainty for that request and its circumstances. It supplies decision input; it does not itself grant permission.

A principal can have an entitlement and still be denied a particular action. Conversely, a low risk estimate does not create an entitlement or override an explicit prohibition.

### Risk belongs to the request and its context

Useful assessments distinguish three related views:

- **Agent-level risk** describes baseline characteristics and the operating envelope of an agent or other principal: for example, the tools it can reach, its isolation, and how its credentials and actions are audited. It informs the starting assumptions, but cannot determine every action's risk.
- **Task/action-level risk** concerns the specific operation, its target, scope, reversibility, and possible impact. Reading a public page and changing a production access policy are different actions even when requested by the same principal.
- **Contextual risk** reflects current conditions such as the requesting user and delegation, resource sensitivity, device or workload state, session, location where relevant, and unusual surrounding signals.

The effective assessment combines the views that matter to the request. A single static “high-risk agent” label loses the distinctions between a safe bounded task and a sensitive operation, while a low baseline label can hide a dangerous action.

For a structured description of a principal's baseline characteristics and operating envelope, see [Risk Profiles for Access Decisions](/docs/acc/security-operations/risk-based-access-control/risk-profile/).

### From profile to enforcement

At a conceptual level, a risk-sensitive authorization decision follows a repeated sequence:

1. Identify the executing principal, the requested action and resource, and any relevant delegation or current context.
2. Use the principal's risk profile and operating safeguards as background; neither one decides the request on its own.
3. Assess the potential harm of the specific action before safeguards, then estimate the remaining risk based on safeguards that are effective for this request.
4. Combine that assessment with entitlements and explicit policy constraints. The policy can allow the request, deny it, or allow it with obligations such as narrower scope or additional approval.
5. Enforce the decision close to the operation's actual side effect, then record and monitor the outcome.

Monitoring can reveal changed context, missing evidence, or ineffective safeguards. Reassess when those conditions change so that a previous decision does not silently authorize a different request. This sequence describes where risk assessment informs authorization; it does not prescribe a universal score, threshold, or mapping from risk level to control.

### How it relates to authorization models

Risk-based authorization is a cross-cutting decision practice, not a competing access-control model.

- **RBAC (Role-Based Access Control)** assigns permissions through roles. Roles can express stable baseline entitlements, but roles alone do not capture the risk of each action in changing circumstances.
- **ABAC (Attribute-Based Access Control)** evaluates attributes of the subject, resource, action, and environment. Those attributes can provide evidence for risk assessment, but ABAC and risk assessment are not synonyms: an attribute-based policy may make no explicit risk judgment.
- **PBAC (Policy-Based Access Control)** expresses decisions through policy. A policy can use risk assessments alongside permissions and constraints; a risk score alone is not a policy.
- **Least privilege** limits authority to what is needed and for how long. It reduces exposure and potential impact, while risk assessment helps decide whether the remaining requested operation is acceptable now.
- **Zero Trust** calls for explicit, context-aware evaluation rather than implicit trust based on network location or prior access. Risk-sensitive decisions can support that approach, but neither a score nor a one-time assessment is Zero Trust by itself.

The canonical overview of these models is [Authorization Models & Policy Systems](/docs/acc/authorization-systems/authorization-models/). Risk evaluation adds a decision input to such systems; it should preserve their explicit permission semantics.

### Inherent risk, safeguards, and residual risk

**Inherent risk** is the potential harm associated with an action before considering safeguards. A broad data export, privilege change, or irreversible production operation can have high inherent risk because of its impact and scope.

**Safeguards** reduce the likelihood or impact of harm. Examples include narrow capabilities, isolation, transaction limits, independent approval, validation, rollback, and monitoring. Their presence matters only to the extent that they are effective for the specific action and enforced on the actual execution path.

**Residual risk** is the risk that remains after considering those safeguards. It is still an estimate and should include uncertainty, missing evidence, and control weaknesses. A precise-looking number does not make unlike risks directly comparable or establish a universal threshold. Policies should define how evidence and uncertainty affect decisions, especially for sensitive operations.

### Hard constraints and overrides

Some decisions should not be traded against a favorable score. Explicit policy constraints can prohibit certain operations, require separation of duties, impose legal or safety boundaries, or mandate approval regardless of assessed risk. Define which controls are mandatory, who may approve exceptions, what evidence is required, and how exceptions expire and are reviewed.

An override should not silently convert a deny into an allow. Record the reason, approving authority, scope, duration, and applicable safeguards so that the exception remains accountable and reviewable.

For examples of how assessed risk levels can shape access and execution controls, see [Risk Levels and Access Controls](/docs/acc/security-operations/risk-based-access-control/risk-levels-and-controls/).

## Implementation and Operations

### Applying the model

When designing a risk-sensitive authorization path:

1. Identify the executing principal, delegated subject where applicable, requested action, and target resource.
2. Establish the principal's entitlements and any task-scoped capabilities.
3. Identify action impact, current context, relevant signals, and uncertainty; do not infer action risk from agent identity alone.
4. Apply explicit prohibitions and mandatory approval rules before using risk as a decision aid.
5. Evaluate safeguards and their effectiveness, then apply the policy outcome at the point of execution.
6. Log the decision inputs, policy version, outcome, obligations, and override details needed for review, while minimizing unnecessary sensitive data.
7. Monitor outcomes and control effectiveness, and revise profiles and policy when evidence changes.

For AI agents, [AI Agents & Autonomous Authorization](/docs/acc/ai-emerging-systems/ai-agents/) explains delegated identities, bounded tools, approval boundaries, and enforcement points. Risk assessment complements those controls; it does not replace task scope or explicit delegation.

### Limitations and accountability

Risk estimates can be incomplete, biased, stale, or difficult to compare across resources and actions. Signals may be unavailable or manipulated; a missing signal is not necessarily evidence of low risk. Complex scoring can also obscure the policy reason for a decision and make review harder.

Keep the decision explainable in terms of the request, applicable policy, evidence, safeguards, and uncertainty. Define who owns the assessment, who can change thresholds or override a decision, and how outcomes are reviewed. Use human judgment where consequences or uncertainty warrant it, while keeping the final authorization accountable to explicit policy.

Risk-based access control is most useful when it makes policy more responsive without making permission opaque: assess the specific action in context, apply safeguards and hard constraints, enforce the resulting decision, and learn from monitored outcomes.
