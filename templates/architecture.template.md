# Architecture Guide

<!--
  INSTRUCTIONS: Fill in this template with your project's architecture details.
  This file helps AI assistants understand your technical patterns and conventions.
-->

## Project Structure

```
[your-project]/
├── src/                    # Source code
│   ├── [folder]/           # [Description]
│   ├── [folder]/           # [Description]
│   └── [folder]/           # [Description]
├── tests/                  # Test files
├── docs/                   # Documentation
└── [other]/                # [Description]
```

## Architecture Patterns

### [Pattern 1 Name]
<!-- e.g., Component Architecture, Service Layer, etc. -->

**Description:** [What is this pattern and why is it used?]

**Structure:**
```
[folder]/
├── [subfolder]/
└── [file]
```

**Rules:**
- [Rule 1]
- [Rule 2]

**Example:**
```typescript
// Example code showing the pattern
```

### [Pattern 2 Name]

**Description:** [What is this pattern and why is it used?]

**Rules:**
- [Rule 1]
- [Rule 2]

## Code Conventions

### File Naming

| Type | Convention | Example |
|------|------------|---------|
| Components | [e.g., PascalCase] | `UserProfile.tsx` |
| Utilities | [e.g., camelCase] | `formatDate.ts` |
| Types | [e.g., PascalCase] | `User.types.ts` |
| Tests | [e.g., .test.ts] | `UserProfile.test.tsx` |
| Styles | [e.g., .module.css] | `UserProfile.module.css` |

### Import Order

```typescript
// 1. External dependencies
import React from 'react';
import { useState } from 'react';

// 2. Internal packages/aliases
import { Button } from '@/components/ui';

// 3. Relative imports
import { formatDate } from './utils';

// 4. Types
import type { User } from './types';

// 5. Styles
import styles from './styles.module.css';
```

### Component Structure

```typescript
// Recommended component structure

// 1. Imports
import ...

// 2. Types/Interfaces
interface Props {
  // ...
}

// 3. Component
export function ComponentName({ prop1, prop2 }: Props) {
  // 3a. Hooks
  const [state, setState] = useState();

  // 3b. Derived state/memos
  const derivedValue = useMemo(() => ..., []);

  // 3c. Effects
  useEffect(() => {
    // ...
  }, []);

  // 3d. Handlers
  const handleClick = () => {
    // ...
  };

  // 3e. Render
  return (
    // JSX
  );
}
```

## State Management

### Approach
<!-- Describe your state management strategy -->

**Global State:** [e.g., Zustand, Redux, Context]
**Server State:** [e.g., TanStack Query, SWR]
**Form State:** [e.g., React Hook Form, Formik]

### Patterns

```typescript
// Example state management pattern
```

## API Patterns

### Request/Response

```typescript
// Example API call pattern
```

### Error Handling

```typescript
// Example error handling pattern
```

## Common Pitfalls and Solutions

### Pitfall 1: [Name]

**Problem:** [Description of what goes wrong]

**Root Cause:** [Why it happens]

**Solution:**
```typescript
// Correct approach
```

### Pitfall 2: [Name]

**Problem:** [Description of what goes wrong]

**Root Cause:** [Why it happens]

**Solution:**
```typescript
// Correct approach
```

## Pre-Implementation Checklist

Before implementing any feature:

- [ ] Read relevant existing code for patterns
- [ ] Check this architecture guide for conventions
- [ ] Review similar features for consistency
- [ ] Identify affected components/modules
- [ ] Plan test coverage

## Testing Patterns

### Unit Tests

```typescript
// Example unit test structure
describe('ComponentName', () => {
  it('should [expected behavior]', () => {
    // Arrange
    // Act
    // Assert
  });
});
```

### Integration Tests

```typescript
// Example integration test structure
```

## Performance Guidelines

### Do's
- [e.g., Use React.memo for expensive components]
- [e.g., Implement pagination for large lists]
- [e.g., Use dynamic imports for code splitting]

### Don'ts
- [e.g., Don't fetch data in loops]
- [e.g., Don't use inline functions in render]
- [e.g., Don't ignore memoization warnings]

## Security Guidelines

### Input Validation
- [Rule 1]
- [Rule 2]

### Authentication
- [Rule 1]
- [Rule 2]

### Data Protection
- [Rule 1]
- [Rule 2]

## Deployment

### Environments

| Environment | URL | Purpose |
|-------------|-----|---------|
| Development | [URL] | Local development |
| Staging | [URL] | Pre-production testing |
| Production | [URL] | Live environment |

### Build Commands

```bash
# Development
[command]

# Production build
[command]

# Tests
[command]
```

---

<!--
  TIP: Update this document when you introduce new patterns or learn from issues.
  AI assistants reference this to write consistent, high-quality code.
-->
