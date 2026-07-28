# RevenueLens AI Instructions

## Purpose

This document is the canonical instruction set for AI assistants working on
RevenueLens. The repository is the source of truth; keep its implementation
and documentation aligned.

## Product Scope

RevenueLens is an internal analytics platform for eCommerce businesses. It is
a portfolio project, not a SaaS product. The project showcases professional
frontend architecture while retaining a realistic backend where required.

## Technical Direction

- Frontend: Next.js App Router, React, strict TypeScript, Tailwind CSS v4,
  shadcn/ui, Base UI, and React Query.
- Backend: Node.js, Express, and MongoDB.
- Authentication: NextAuth.
- Testing: Jest, React Testing Library, and Cypress.
- Package manager: pnpm.

## Engineering Principles

- Use a feature-first architecture.
- Keep TypeScript strict and maintain clear separation of concerns.
- Prefer custom hooks for reusable client-side behavior.
- Write unit tests where they provide value.
- Prefer simple, explicit solutions over unnecessary abstractions.
- Do not introduce complexity without a present project need.

## Workflow and Documentation

- Work in the order: Feature → Story → Implementation → Documentation update.
- A story is complete only after its documentation is updated.
- Roadmap contains milestones, backlog contains feature-level planning, and
  stories contain implementation plans and historical records.
- Do not add placeholder, speculative, duplicated, or stale documentation.
- If documentation and code disagree, resolve the documentation discrepancy
  before proceeding with feature work.
- Preserve agreed architecture and roadmap decisions. Explain a proposed
  change and obtain approval before changing direction.

## Git Convention

- Feature branches: `feature/xx-description`.
- Story branches: `story/xx-yyy-description`.
- The first number identifies the feature; the second identifies the story.
