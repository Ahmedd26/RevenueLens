# Story 01-004 — Configure next-themes

## Status

Completed

## Objective

Configure system-aware light and dark theme support for the application
foundation.

## Business Value

Establish a consistent theme mechanism before application layouts and shared UI
are introduced.

## Acceptance Criteria

- [x] Install and configure `next-themes`.
- [x] Apply the selected theme using the existing `.dark` CSS selector.
- [x] Use the operating system preference by default.
- [x] Avoid theme-related hydration warnings in the App Router layout.
- [x] Update the Product Backlog and story documentation.
- [x] Verify linting and production build pass.

## Technical Notes

`ThemeProvider` is a client component rendered by the root layout. It applies a
`dark` class to the root HTML element, matching the existing Tailwind CSS v4
theme tokens. `suppressHydrationWarning` is limited to that element because
`next-themes` sets the class before hydration.

No theme-switching control is included in this story. It belongs with the
future application shell and layout work.

## References

- [Product backlog](../backlog.md)
- [next-themes documentation](https://github.com/pacocoursey/next-themes)
