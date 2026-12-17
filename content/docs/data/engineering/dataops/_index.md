---
date: "2026-12-14T00:00:00+09:00"
title: "DataOps"
weight: 5
prev: "/docs/data/engineering/observability"
next: "/docs/data/engineering"
---

DataOps is an approach to delivering and operating data products and analytical capabilities through collaboration, automation, continuous validation, and learning. It links two related cycles: a **Delivery cycle** that moves a data change through ingestion, transformation, validation, deployment, delivery, and monitoring; and an **Improvement cycle** that uses operational evidence and feedback from data users to decide what should change next. Delivery creates evidence for improvement, and improvement shapes the next delivery. The cycles have different purposes but operate as one system.

DataOps is not a product, a particular architecture, or another name for CI/CD. Tools and automation support the work, but the approach also depends on clear ownership, frequent collaboration among the people who produce and use data, and feedback that changes what teams build and operate. Definitions and principle sets vary across the field, as discussed in a [review of DataOps definitions and lifecycle coverage](https://personales.upv.es/thinkmind/DATA_ANALYTICS/DATA_ANALYTICS_2021/data_analytics_2021_3_50_60037.html). The six principles below are an explanatory model for this documentation, not a standardized taxonomy. They draw on recurring themes such as collaboration, iteration, quality, and reflection in the [DataOps Manifesto](https://dataopsmanifesto.org/en/).

## Problems DataOps Addresses

Data delivery often crosses teams and platforms, with handoffs between people who build, operate, and use data. A pipeline can succeed technically while delivering data too late, with unclear meaning, or in a form that does not support a real decision. Manual releases and undocumented transformations make changes difficult to reproduce. Limited testing lets defects reach consumers, while weak lineage and monitoring make it hard to identify who is affected when something changes.

Common problems include:

- Repeated manual work and knowledge concentrated in a few individuals
- Development, platform operations, and data use separated into slow handoffs
- Changes released without adequate checks for data quality or compatibility
- Downstream consumers surprised by schema, meaning, or availability changes
- Failures detected late, with little context for diagnosis or recovery
- Results that cannot be reproduced because code, configuration, or inputs are not traceable
- Few reliable ways for data users to report unmet needs and see improvements

These problems reinforce one another. Slow handoffs make changes harder to coordinate; weak checks and incomplete change history make releases risky; limited operational evidence and user feedback make it harder to choose what to fix next. DataOps addresses them as a connected delivery and operating system. Improving deployment speed alone does not solve them: a faster release that breaks a shared definition or delivers unsuitable data is not a better outcome.

## Core Principles

The problems above point to six mutually reinforcing practices. First, teams coordinate work and remove avoidable manual effort. They then verify and retain enough history to make changes trustworthy. Finally, they use operational evidence and user feedback to decide what to improve. This is a practical synthesis, not a claim that one official set of DataOps principles exists.

### Collaboration

Data providers, engineers, analysts, data scientists, platform and operations engineers, data owners, business teams, and other data users share expectations and constraints throughout delivery. Collaboration includes the people affected by a dataset or analytical product, not only the people building its pipeline. Agreeing on purpose, meaning, quality, freshness, access, and support before a change reduces avoidable rework.

### Automation

Automate repeatable checks and actions such as builds, tests, environment setup, deployment, metadata capture, and recovery steps where automation is safe. Automation makes routine work consistent and frees people to investigate exceptions and improve the system. It does not remove the need for accountable decisions about definitions, access, or acceptable risk.

### Continuous Testing

Validate data and its delivery at multiple points: source assumptions, schema and contract compatibility, transformation behavior, quality expectations, access policies, and production outcomes. Tests should provide timely, actionable feedback. The checks should reflect intended use; no finite test suite proves that data is fit for every possible purpose.

### Traceable Change and Reproducibility

Track the code and configuration that define pipelines, tests, infrastructure, and data products. Where the platform allows it, record relevant schema, reference data, inputs, dependencies, and execution context as well. This history supports review, comparison, and controlled release; together, these records make a result explainable and repeatable, and help teams verify a successful release or diagnose and recover from a failure. Version control is one important part of reproducibility, while reproducibility also depends on inputs and runtime context.

### Observability

Collect signals about pipeline execution and the resulting data, including freshness, volume, schema, quality checks, latency, and failures. Connect those signals to ownership, dependencies, and expected service so that teams can understand what happened, who may be affected, and what response is appropriate. Monitoring detects known conditions; observability uses related signals and context to investigate unfamiliar ones.

### Continuous Improvement

Use operational evidence and feedback from data users to choose improvements. Feedback may concern usability, unclear definitions, quality, freshness, coverage, access constraints, or new needs. Teams acknowledge and prioritize that input, make a change, share it with affected users, and check its effect. Observability supplies evidence about what is happening; continuous improvement uses that evidence, along with user experience, to decide what should happen next. The Improvement cycle below describes this decision and learning loop.

## Two Interlocking Cycles

The two cycles turn the principles into a working story. The **Delivery cycle** asks how to move a data change into use reliably. The **Improvement cycle** asks what should change, based on how the data performed and how people used it. Observability makes the delivery evidence available; the Improvement cycle interprets that evidence with user feedback and directs a new iteration to the stage that needs attention.

![DataOps lifecycle showing the six-stage Delivery cycle from Ingest through Monitor and the Improvement cycle that connects monitoring, user feedback, and operational learning to the next iteration and targeted changes to Transform and Validate](dataops-lifecycle.webp "DataOps Lifecycle")

### Delivery Cycle

The Delivery cycle carries a data change through six stages:

1. **Ingest** acquires data with its source, permissions, and delivery expectations understood.
2. **Transform** applies versioned logic to shape the data for intended use.
3. **Validate** checks data, interfaces, and policy expectations before and after release.
4. **Deploy** promotes tested changes through controlled environments.
5. **Deliver** makes data discoverable and usable by its intended consumers, with meaning and support expectations documented.
6. **Monitor** observes pipeline behavior and the resulting data, including freshness, quality, and reliability.

This cycle produces a working data capability and evidence about how it performed. Monitoring closes the current delivery iteration and supplies operational signals to the Improvement cycle. The next delivery iteration begins when a prioritized change is introduced at the stage that needs it.

### Improvement Cycle

The Improvement cycle turns evidence from monitoring and experience from data users into a prioritized change, then checks whether that change helped. Feedback can concern usability, unclear meaning, quality, freshness, coverage, access constraints, or new needs. Incidents, repeated questions, and usage patterns also reveal where the current service falls short.

The improvement should enter delivery at the appropriate point. A new source or changed acquisition expectation may call for **Ingest**; revised business logic belongs in **Transform**; a changed quality expectation or contract may require updates to **Validate**. Teams then carry the selected change through the Delivery cycle, communicate it to affected users, and use the resulting operational and usage evidence to assess its effect. The Improvement cycle can also conclude that no change is warranted.

This lifecycle complements the more detailed engineering activities in [Data Ingestion](../ingestion/) and [Data Processing](../processing/), as well as [Data Orchestration](../orchestration/) and [Data Observability](../observability/).

## Engineering Practices

The practices below are building blocks. A team selects and adapts them to its risk, delivery needs, and platform rather than adopting every technique as a fixed checklist.

| Practice               | Contribution to DataOps                                                                       | Principle supported                                      | Cycle supported          |
| ---------------------- | --------------------------------------------------------------------------------------------- | -------------------------------------------------------- | ------------------------ |
| CI/CD for data         | Builds, checks, and promotes pipeline and analytical changes in a repeatable way              | Automation; Continuous Testing                           | Delivery                 |
| Data testing           | Checks delivery assumptions and outputs; results can inform revised tests and criteria        | Continuous Testing; Continuous Improvement               | Delivery and Improvement |
| Data contracts         | Defines producer-consumer expectations that can be revised from user and operational feedback | Collaboration; Continuous Improvement                    | Delivery and Improvement |
| Schema evolution       | Changes interfaces in a controlled way and makes compatibility or migration decisions visible | Continuous Testing; Traceable Change and Reproducibility | Delivery                 |
| Data observability     | Captures delivery signals that help teams understand behavior and evaluate improvements       | Observability; Continuous Improvement                    | Delivery and Improvement |
| Workflow orchestration | Coordinates dependencies, execution, retries, and recovery across workloads                   | Automation; Observability                                | Delivery                 |
| Infrastructure as Code | Reviews and reproduces platform and environment configuration                                 | Automation; Traceable Change and Reproducibility         | Delivery                 |
| Data versioning        | Records data history to reproduce deliveries, compare changes, or recover prior results       | Traceable Change and Reproducibility                     | Delivery and Improvement |

These practices overlap with [Data Engineering](../), which builds and operates the pipelines and platform capabilities. DataOps describes a broader way to coordinate and improve data delivery and operation; it does not replace engineering implementation or established data management responsibilities.

## Operating Model

DataOps is cross-functional across both cycles. Roles vary by organization, and one person may hold several of them, but the work needs clear accountability for delivering changes and for deciding how evidence and user feedback should shape improvement.

- **Data engineers** implement and operate the Delivery cycle, including ingestion, transformation, validation, and release.
- **Data scientists and analysts** explain analytical needs, evaluate whether outputs answer the intended questions, and contribute feedback about coverage and usability.
- **Data owners and domain experts** clarify meaning, intended use, quality expectations, access constraints, and the priority of proposed improvements.
- **Platform and operations engineers** provide reliable environments and delivery capabilities, monitor behavior, and contribute incident and recovery evidence to the Improvement cycle.
- **Business teams and other data users** describe decisions and workflows that data should support, report problems encountered in practice, and confirm whether improvements help.

Teams agree on ownership, service expectations, escalation paths, and how changes are communicated. Shared responsibility does not mean that accountability is vague: each data product and operational capability needs identifiable owners and decision makers.

## Measuring the Two Cycles

Measures from the Delivery cycle show how the current data service performs. Evidence from the Improvement cycle helps teams decide what to change and whether the change improved outcomes. Neither should be optimized in isolation.

| Cycle       | Dimension                 | Example signals                                                  | Questions to ask                                                      |
| ----------- | ------------------------- | ---------------------------------------------------------------- | --------------------------------------------------------------------- |
| Delivery    | Flow                      | Change lead time, release frequency, deployment failures         | Can teams deliver useful changes safely and predictably?              |
| Delivery    | Data and service outcomes | Test failures, freshness, successful runs, availability          | Does the delivered capability meet its agreed expectations?           |
| Improvement | Operational learning      | Time to detect, diagnose, and recover; recurring incident themes | What change would reduce impact or prevent a repeated problem?        |
| Improvement | User value and experience | Adoption, repeated questions, feedback themes, unmet needs       | Can intended users find, understand, and use the data for their work? |

Interpret signals with context. A higher release frequency is not useful if defects or consumer disruption rise; a freshness target is meaningful only in relation to the decisions it supports. The Improvement cycle reviews delivery measures alongside incidents, usage, and direct user feedback, prioritizes a response, and then checks the effect in a later delivery iteration. Teams communicate what improved and what remains unresolved.

## Relationship with Related Disciplines

DataOps works across neighboring disciplines and draws on their outputs without absorbing their full scope.

- **DevOps** improves collaboration and controlled delivery between software development and operations. DataOps applies related ideas to data pipelines and analytical products, with additional attention to data quality, meaning, lineage, and consumers.
- **Data Engineering** designs, implements, and operates data platforms and pipelines. It supplies much of the technical foundation for DataOps.
- [**Data Management**](/docs/data/management/) maintains data quality, lifecycle, accessibility, and usability. DataOps delivery practices help put those expectations into operation.
- [**Data Governance**](/docs/data/governance/) establishes policies, decision rights, accountability, and controls. DataOps workflows can automate applicable checks and make operational evidence available.
- **Metadata** describes meaning, location, ownership, dependencies, and state. DataOps uses metadata for change impact, observability, discovery, and feedback; see [DevOps/DataOps integration in Metadata](/docs/data/metadata/#devopsdataops-integration).
- [**Data Mesh**](/docs/data/architecture/data-mesh/) is an approach to data architecture and organizational ownership that treats domain data as products and provides shared platform capabilities. DataOps practices can support domain teams and shared platform operations, but Data Mesh and DataOps address different questions.

These distinctions are complementary: engineering builds and operates capabilities, management and governance define and maintain expectations, metadata makes assets and their context understandable, and DataOps links the Delivery cycle with an Improvement cycle informed by operations and data users.

## Summary

DataOps connects coordinated, automated, and tested delivery with traceable changes, operational evidence, and learning from data users. The Delivery cycle moves a change from ingestion through monitoring; the Improvement cycle uses that evidence and feedback to choose and evaluate the next change. Together, the six principles and two cycles help teams deliver data capabilities reliably and keep them aligned with the needs of the people who use them.
