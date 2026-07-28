# Frontend Folder Structure

## Goal

Define the canonical folder structure for the RevenueLens frontend.

> This document is the single source of truth for the frontend project layout.

## Current Layout

```text
src/
├── app/          # App Router routes, layouts, and global styles
├── components/   # Shared UI components
└── lib/          # Shared framework-agnostic utilities
```

`src/components/ui` contains shadcn/ui-generated primitives. Those files may
be customized only when the change is required by RevenueLens.

## Feature Layout

Business-domain code is added under `src/features/<feature-name>/` when the
first implementation for that domain is introduced. A feature owns only the
folders it needs, for example:

```text
src/features/<feature-name>/
├── components/
├── hooks/
├── lib/
└── types/
```

Routes remain in `src/app` and compose feature exports. Reusable code with more
than one feature consumer is promoted to `src/components`, `src/hooks`, or
`src/lib`; it must not be placed in a feature as a convenience.
