# RevenueLens

RevenueLens is an internal eCommerce analytics platform built as a portfolio
project. It focuses on production-quality frontend architecture and a realistic
backend without expanding into SaaS concerns.

## Stack

- Next.js App Router, React, and strict TypeScript
- Tailwind CSS v4, shadcn/ui, and Base UI
- Node.js, Express, and MongoDB (when the backend is introduced)
- pnpm

## Local development

Install dependencies and run the application:

```bash
pnpm install
pnpm dev
```

The development server runs at [http://localhost:3000](http://localhost:3000).

## Quality checks

```bash
pnpm lint
pnpm build
```

## Project documentation

- [Roadmap](docs/agile/roadmap.md)
- [Product backlog](docs/agile/backlog.md)
- [Architecture decisions](docs/adr/README.md)
- [Local development](docs/setup/development/local-development.md)
