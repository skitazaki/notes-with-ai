---
date: "2026-12-16T12:00:00+09:00"
title: "Risk Levels and Access Controls"
weight: 2
prev: "/docs/acc/security-operations/risk-based-access-control/risk-profile"
next: "/docs/acc/security-operations/risk-based-access-control"
---

Risk levels summarize the assessed risk of a particular request so that a policy can select proportionate access and execution controls. They are decision aids: the level is tied to an action, resource, and context, not permanently assigned to an agent.

This page presents one illustrative way to move from inherent risk to residual risk and then to a control decision. The scale and thresholds are examples to calibrate locally, not a universal standard. Explicit policy constraints still apply regardless of an aggregate score.

## Executive Summary

Assess risk in two stages. **Inherent risk** describes potential harm before safeguards. **Residual risk** describes what remains after considering safeguards that are effective for the specific request. Impact and likelihood help structure the assessment, while a simple score can help prioritize review.

If a numeric model is useful, an illustrative 1–5 impact scale multiplied by a 1–5 likelihood scale produces scores from 1 to 25. Example ranges can group those scores into Low, Medium, High, and Critical. Neither the score nor level is a precise probability, an objective measurement, or permission by itself. Calibrate thresholds to the resource, consequences, available evidence, and accepted risk.

Use the resulting level to choose controls for the requested action. A principal may be allowed to read information, require approval to update it, and be denied a separate high-impact operation. Reassess when the action, target, delegation, environment, or safeguards change.

## Core Concepts

### Evaluate inherent and residual risk

**Inherent risk** is assessed before considering safeguards. Consider the nature of the subject and its authority, the data and resource, the requested action, exposure to external or untrusted inputs, and the potential consequences of error or misuse.

Assess **impact** by describing the severity and reach of potential consequences for people, information, systems, finances, operations, or other affected parties. Assess **likelihood** by considering how plausible the harmful event is in the request's actual context, including relevant signals, exposure, and failure modes. Likelihood is an informed estimate; it is rarely a directly observed frequency for a specific future operation.

**Residual risk** is estimated after considering safeguards such as scoped permissions, approval gates, isolation, monitoring, rate limits, rollback, and revocation. Evaluate whether each safeguard applies to the actual execution path and how reliably it changes likelihood or impact. Do not treat a documented but bypassable control as fully effective, and do not assume that safeguards eliminate all risk.

### An illustrative score and scale

One simple prioritization aid is:

`Risk score = Impact × Likelihood`

For this illustration only, rate both impact and likelihood from 1 to 5, with higher values representing greater impact or likelihood. The resulting 1–25 score can be grouped as follows:

| Illustrative score | Illustrative level |
| ------------------ | ------------------ |
| 1–4                | Low                |
| 5–9                | Medium             |
| 10–16              | High               |
| 17–25              | Critical           |

These ranges are not universal thresholds. Teams must define the meaning of each impact and likelihood value, calibrate level boundaries to the resource and risk appetite, and review the results against actual outcomes. Multiplication can create a false sense of precision: different combinations of impact and likelihood can produce the same score while calling for different safeguards.

The score is a prioritization and decision aid, not a probability, a guarantee, or an automatic authorization outcome. A low aggregate score cannot override a prohibited action, missing required safeguard, or mandatory approval.

### Use the profile without double-counting

The seven dimensions in a [risk profile](/docs/acc/security-operations/risk-based-access-control/risk-profile/) provide evidence for different parts of the assessment. Capability and autonomy may affect how an event can occur or how quickly it can propagate. Data and action help describe what is exposed or changed. Impact captures the consequences. Exposure helps characterize relevant paths and inputs. Control informs how effective the safeguards are.

Do not add a dimension mechanically to both impact and likelihood, then count it again as a control adjustment, unless the method defines why those are separate effects. In particular, control describes risk treatment and safeguard effectiveness; it is not another threat value to add blindly to a total.

### Four levels and typical controls

The following mappings are starting points for policy design. They do not classify every action performed by a principal once and for all.

| Level        | Typical access and execution controls                                                                                                              |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Low**      | Permit routine actions within a defined scope. Keep ordinary audit logging and revocation available.                                               |
| **Medium**   | Constrain execution with narrower resources, actions, volumes, time windows, or budgets. Strengthen logging and review.                            |
| **High**     | Require human approval for designated sensitive actions. Use explicit allowlists, separation of duties where appropriate, and enhanced monitoring. |
| **Critical** | Deny by default or require a narrowly governed exception. Prohibit autonomous execution for designated high-consequence actions.                   |

Select controls for the operation and resource, not just the principal's profile. For example, an agent can read a permitted record under a defined scope, require approval before updating it, and be denied permission to execute a separate irreversible transaction.

### Decision examples

These examples illustrate how action, impact, context, and safeguards may shape an outcome. They are not universal classifications or numeric ratings.

| Request                                                               | Factors to consider                                                                                           | Illustrative decision pattern                                                                                                                                   |
| --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Read-only summary of public or internal information                   | Data sensitivity, permitted purpose, source scope, disclosure path, and read-only enforcement                 | Allow within the authorized scope, with ordinary logging. Reassess if sources or disclosure destinations change.                                                |
| Cross-source analysis involving confidential data                     | Combined sensitivity, subject and purpose, scope of connected sources, derived information, and output review | Allow with constraints such as approved sources, narrow task scope, output checks, and stronger logging; require approval where policy or context calls for it. |
| Update a customer or business record                                  | Requested fields, validation, reversibility, affected parties, delegation, and approval path                  | Constrain the write to specified fields and records; require approval or independent validation for sensitive changes.                                          |
| Execute an externally consequential or difficult-to-reverse operation | Potential harm, authority being exercised, context trustworthiness, recovery options, and control coverage    | Deny autonomous execution by default for designated actions, or require a narrowly scoped, accountable exception with explicit approval and safeguards.         |

The same principal can receive different outcomes for different actions. The table describes reasoning patterns, not fixed labels for assistants, agents, data classes, or transactions.

## Policy and Operations

### Apply hard constraints and overrides

Some conditions must not be neutralized by a favorable aggregate score. Examples include prohibited data disclosure or transfer, privileged or irreversible operations, missing required auditability or enforcement, invalid or excessive delegation, and suspicious or untrusted execution context.

Represent these as explicit policy rules. Define whether the result is deny, mandatory approval, or a controlled exception; identify who can approve an exception, its allowed scope and duration, and the evidence and safeguards required. Log the reason and review the exception. An override should never silently turn a denial into an allow.

### Reassess when runtime context changes

Authorization is specific to the current request. Reevaluate when relevant conditions change, such as the requesting or delegated user, resource sensitivity, action scope, device or workload state, session, network path, surrounding signals, or the effectiveness of a safeguard. Missing or stale evidence should not automatically count as low risk.

Enforce the decision near the actual side effect, log the policy inputs and outcome, and monitor whether safeguards work as intended. This keeps a risk level from becoming a permanent permission attached to an agent or role.

### A practical decision sequence

1. Identify the executing principal, delegated subject, action, resource, and current context.
2. Establish applicable entitlements and hard policy constraints.
3. Assess inherent impact and likelihood using relevant profile evidence, then consider the effectiveness of safeguards to estimate residual risk.
4. Assign an illustrative risk level only if the assessment method and calibrated thresholds support it; document uncertainty and rationale.
5. Select a policy outcome: allow, allow with constraints, require approval, or deny. Do not let an aggregate score override a hard constraint.
6. Enforce the outcome at execution, record the decision, and reassess when material context or control effectiveness changes.

For the conceptual model, see [Risk-Based Access Control](/docs/acc/security-operations/risk-based-access-control/). The profile dimensions used as assessment evidence are described in [Risk Profiles for Access Decisions](/docs/acc/security-operations/risk-based-access-control/risk-profile/). Related guidance includes [Authorization Models & Policy Systems](/docs/acc/authorization-systems/authorization-models/) and [AI Agents & Autonomous Authorization](/docs/acc/ai-emerging-systems/ai-agents/).
