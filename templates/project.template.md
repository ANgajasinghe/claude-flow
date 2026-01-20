# Project Context

<!--
  INSTRUCTIONS: Fill in this template with your project's specific information.
  This file helps AI assistants understand your business domain and constraints.
-->

## Purpose

<!-- Describe what your project does and who it's for -->

[Your project name] is a [type of application] that provides:

- **[Feature 1]**: [Brief description]
- **[Feature 2]**: [Brief description]
- **[Feature 3]**: [Brief description]

## Tech Stack

### Core
- **Runtime**: [e.g., Node.js >= 18]
- **Package Manager**: [e.g., pnpm, npm, yarn]
- **Language**: [e.g., TypeScript 5.x]

### Frontend
- **Framework**: [e.g., Next.js 15, React 19]
- **UI Library**: [e.g., MUI, Tailwind, shadcn/ui]
- **Styling**: [e.g., Tailwind CSS, CSS Modules]

### Backend
- **Framework**: [e.g., Express, Fastify, Next.js API]
- **Database**: [e.g., PostgreSQL, MongoDB]
- **ORM**: [e.g., Prisma, Drizzle, Mongoose]

### Authentication
- **Auth Library**: [e.g., NextAuth.js, Clerk, Auth0]
- **Session Strategy**: [e.g., JWT, Session cookies]

## Project Conventions

### Code Style

**TypeScript**
- [e.g., Strict mode enabled]
- [e.g., Explicit types for function parameters]
- [e.g., Use interfaces for object shapes]

**React/Frontend**
- [e.g., Functional components only]
- [e.g., Server Components by default]
- [e.g., Client Components marked with "use client"]

**Naming Conventions**
- Components: [e.g., PascalCase.tsx]
- Utilities/hooks: [e.g., camelCase.ts]
- Types: [e.g., types.ts or within component file]

### File Organization

```
src/
├── app/                    # [Description]
├── components/             # [Description]
├── lib/                    # [Description]
├── services/               # [Description]
└── types/                  # [Description]
```

## Domain Context

<!-- Describe key business concepts and entities -->

### Key Entities

**[Entity 1]**
- Description: [What is this entity?]
- Relationships: [How does it relate to other entities?]
- Key fields: [Important attributes]

**[Entity 2]**
- Description: [What is this entity?]
- Relationships: [How does it relate to other entities?]
- Key fields: [Important attributes]

### Business Rules

- [Rule 1]: [Description]
- [Rule 2]: [Description]
- [Rule 3]: [Description]

### User Roles

| Role | Description | Permissions |
|------|-------------|-------------|
| [Role 1] | [Description] | [What can they do?] |
| [Role 2] | [Description] | [What can they do?] |

## Important Constraints

### Security
- [e.g., All API routes require authentication]
- [e.g., Sensitive data must be encrypted]
- [e.g., Input validation required on all forms]

### Performance
- [e.g., Page load time < 3s]
- [e.g., API response time < 500ms]
- [e.g., Use caching for expensive queries]

### Browser Support
- [e.g., Modern browsers only (Chrome, Firefox, Safari, Edge)]
- [e.g., Mobile responsive required]

### Environment Variables
- [e.g., Client-side vars prefixed with NEXT_PUBLIC_]
- [e.g., Secrets never exposed to client]

## External Dependencies

### APIs
| Name | Purpose | Documentation |
|------|---------|---------------|
| [API 1] | [What it's used for] | [Link to docs] |
| [API 2] | [What it's used for] | [Link to docs] |

### Services
| Name | Purpose | Configuration |
|------|---------|---------------|
| [Service 1] | [What it's used for] | [How to configure] |
| [Service 2] | [What it's used for] | [How to configure] |

## Git Workflow

### Branches
- `main` - [Description, e.g., Production-ready code]
- `develop` - [Description, e.g., Development integration]
- `feature/*` - [Description, e.g., New features]
- `fix/*` - [Description, e.g., Bug fixes]

### Commit Messages
```
feat: add new feature
fix: fix bug
docs: update documentation
refactor: refactor code
style: formatting changes
test: add tests
chore: maintenance tasks
```

## Testing Strategy

- **Unit Tests**: [e.g., Jest, Vitest]
- **Integration Tests**: [e.g., Testing Library]
- **E2E Tests**: [e.g., Playwright, Cypress]
- **Coverage Target**: [e.g., 80%]

---

<!--
  TIP: Keep this document up to date as your project evolves.
  AI assistants reference this for context on every task.
-->
