# Netspelunker

Reproducible private infrastructure engineering focused on declarative operations, private multi-tenant access, recoverability, failure isolation, and repeatable environments.

## What Netspelunker Is

Netspelunker is a hands-on infrastructure engineering ecosystem for designing and operating a small production-oriented private platform without confusing logical separation with physical high availability.

The project treats infrastructure as a reproducible system: durable desired state is versioned, platform changes are reviewed, tenant access is scoped, recovery responsibilities are separated from workloads, and runtime readiness requires evidence rather than configuration alone.

## The Problem

A private platform can become difficult to recover when configuration exists only on individual machines, management depends on the same platform being managed, backups share the same failure domain, tenants share implicit trust, or operational knowledge survives only as one-off manual procedures. It can also drift toward a single shared access path that every tenant depends on, or toward isolated systems that nobody can observe together.

Netspelunker addresses those problems by making infrastructure state, access boundaries, responsibilities, recovery assumptions, and validation boundaries explicit and repeatable.

## The Approach

The ecosystem separates management, infrastructure, applications, development, and recovery responsibilities so that each can evolve without becoming the only way to restore the others.

Tenant access is private by default and bounded by the tenant it serves. Reconciliation authority is scoped to the source that owns a resource, so an application repository can manage its approved resources and nothing platform-wide. Central visibility brings platform and tenant signals into one operational view while administrative control stays with the responsible layer.

Declarative configuration and GitOps are used where they improve reproducibility, while runtime validation remains separate from source-level validation.

## Core Capabilities

- Private multi-tenant access with separate authentication and reachability boundaries.
- Scoped GitOps reconciliation, with each source limited to its approved resources.
- Declarative infrastructure and desired-state management.
- Independent management and recovery responsibilities.
- Central operational visibility across platform and tenant responsibilities.
- Failure-domain-aware storage and backup planning.
- Reproducible development and administration environments.
- Repository-local validation paired with runtime readiness checks.
- Recovery-oriented documentation and explicit operational boundaries.

## Example Use Cases

- Onboard a tenant with private access and an independent repository without redesigning the platform or widening another tenant's reachability.
- Reconcile platform services from version-controlled desired state while an application source cannot grant itself platform privilege.
- Rebuild infrastructure from reviewed configuration after a host or platform failure.
- Administer degraded infrastructure through a management path independent of the workload platform.
- Diagnose platform and tenant health from a central view without exposing operational endpoints.
- Separate development tooling from production recovery responsibilities.
- Validate backups and recovery procedures without treating a successful backup job as proof of recoverability.
- Evolve a private platform using documentation, review, automation, and failure-domain disciplines commonly applied to production infrastructure.

## High-Level Architecture

![Conceptual architecture with separate boxes for operator, private access, independent management and recovery, versioned desired state, compute platform, isolated tenant applications, central observability, and backup and recovery](assets/architecture.svg)

This is a **Conceptual Architecture**. It communicates engineering responsibilities without exposing internal hosts, addresses, exact access paths, routing, recovery entrypoints, node layout, or other operational details. Its source is `profile/assets/architecture.svg`.

## Engineering Principles

### Access is private and scoped by tenant

Each tenant has its own reachability and authentication boundary. A tenant that is authorized for one application does not gain implicit access to another tenant or to platform administration.

### Reconciliation authority is bounded

GitOps is used to converge reviewed desired state, but the authority of each source is limited. An application repository cannot create platform-wide privilege, adopt another tenant's resources, or approve its own expansion.

### Recovery must not depend on the workload platform

Management and recovery responsibilities are separated from the systems they are expected to repair so a platform outage does not automatically remove the primary recovery path.

### Desired state should be reconstructable

Durable infrastructure configuration belongs in version control and should be capable of rebuilding the intended state without relying on undocumented manual changes.

### Failure domains must be explicit

Logical isolation is not presented as physical redundancy. Storage, backup, and recovery decisions are evaluated against the failure domains that actually exist.

### Validation and runtime evidence are different

Passing repository checks proves that source-level expectations are satisfied. It does not prove that physical hosts, networks, orchestration, storage, backups, or restores are operational.

### Visibility is central, control remains distributed

Platform and tenant health are observed together, while administration stays with the layer that owns the resource. Central visibility does not create a shared administrative identity or a common path for every tenant.

### Durable knowledge and execution state are separate

Architecture and operating contracts remain in durable documentation. Temporary blockers, assignments, migrations, and implementation checkpoints belong in project tracking rather than permanent architecture documents.

## Technologies & Engineering Areas

Netspelunker demonstrates work across areas including:

- Kubernetes and container orchestration;
- Talos Linux;
- GitOps and Flux;
- infrastructure as code and declarative configuration;
- virtualization and platform engineering;
- private multi-tenant access design;
- networking and service exposure;
- persistent storage and backup design;
- central observability and operational visibility;
- CI/CD and automated validation;
- Linux systems administration;
- recovery planning and failure-domain analysis.

Technology names are included to communicate engineering breadth. Operational versions, exact routing, internal service combinations, private access mechanisms, and sensitive deployment details are intentionally omitted from the public product surface.

## Responsibilities

Netspelunker is organized around durable responsibilities rather than a list of private repositories:

- private access and identity boundaries for separate tenants;
- a compute platform and declarative desired state with scoped reconciliation;
- independent management and recovery capabilities;
- centralized observability and operational visibility;
- shared documentation and validation conventions.

The implementation repositories are intentionally private. This public organization profile explains the engineering problems, system responsibilities, and design philosophy without exposing their operational topology.
