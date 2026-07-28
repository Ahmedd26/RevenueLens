# ADR-0001: Use Feature-First Architecture

## Status

Accepted

## Context

RevenueLens will grow across independent business domains, including dashboard,
sales analytics, revenue analytics, inventory, alerts, returns, and reports.
Organizing application code only by technical type would scatter each domain's
components, hooks, types, and data access across the repository.

## Decision

Organize business-domain code by feature. Each feature owns the code that is
specific to that domain and exposes only the pieces needed by the application.
Code shared by more than one feature belongs in an explicitly shared location,
not in an arbitrary feature folder.

## Consequences

- Feature changes remain localized and easier to review.
- Shared code requires deliberate placement and ownership.
- Folder structure may start small and expand only when a feature is added;
  empty feature directories are not created in advance.

## Alternatives Considered

- Technical-layer organization (`components/`, `hooks/`, `services/`) for all
  application code. Rejected because related domain behavior becomes dispersed
  as the platform grows.
