# ClaudeFlow Example: Building a Gym Management Module

A complete walkthrough of using ClaudeFlow to build a gym member management feature from start to finish.

---

## Scenario

**Project:** Gym Management Application
**Feature:** Member Management Module
**Scope:** CRUD operations for gym members, membership plans, and check-ins

---

## Phase 1: Analysis & Planning

### Step 1: Analyze Existing Codebase

```
User: /claudeflow:analyze
```

```
AnalyzerAgent activated

Task: Analyze existing codebase for gym management context

Recommended Model: Opus
Why:
  - Need to understand existing patterns
  - Map current architecture
  - Identify integration points

Alternatives:
  - Sonnet: Faster but may miss patterns

Proceed with Opus?
```

```
User: Yes
```

**Output:** `claude-flow-artifact/analysis/gym-codebase-2024-01-15.md`

```markdown
# Analysis: Gym Management Codebase

## Summary
The codebase follows a monorepo structure with Next.js apps and shared packages.
Authentication uses Keycloak via NextAuth.js. Database is MongoDB.

## Key Findings

### Finding 1: Entity Pattern
- Location: `packages/shared/entities/`
- Pattern: TypeScript interfaces with Zod validation
- Example: `User.ts`, `Subscription.ts`

### Finding 2: API Pattern
- Location: `apps/*/src/app/api/`
- Pattern: Next.js API routes with service layer
- Services in: `apps/*/src/services/`

### Finding 3: UI Components
- Location: `packages/ui/src/components/`
- Pattern: MUI-based with Tailwind styling
- Data tables use: `DataGrid` component

## Recommendations
1. Create `Member` entity following existing pattern
2. Add API routes under `apps/trangle-gym/src/app/api/members/`
3. Create `MemberService` for business logic
4. Use existing `DataGrid` for member list
```

---

### Step 2: Brainstorm Solutions

```
User: /claudeflow:brainstorm
```

```
PlannerAgent activated (Brainstorm Mode)

Task: Explore options for Member Management module

Recommended Model: Haiku
Why:
  - Exploratory phase, no decisions yet
  - Need quick ideation
  - Multiple options to consider

Proceed with Haiku?
```

```
User: Yes, let's brainstorm
```

**Input provided:**
- Product: Gym Management App
- Problem: Need to manage gym members (CRUD, memberships, check-ins)
- Constraints: Must integrate with existing Keycloak auth, MongoDB
- Stakeholders: Gym staff, managers, members

**Output:** `claude-flow-artifact/brainstorms/member-management-2024-01-15.md`

```markdown
# Brainstorm: Member Management Module

## Context
- **Product**: Gym Management App
- **Problem**: Manage gym members, memberships, and check-ins
- **Constraints**: Keycloak auth, MongoDB, existing patterns
- **Stakeholders**: Staff, managers, members

## Solution Options

### Option 1: Monolithic Service
**Description**: Single MemberService handling all operations

**Pros**:
- Simple to implement
- Easy to understand
- Faster initial development

**Cons**:
- May grow too large
- Harder to test in isolation
- Tight coupling

### Option 2: Domain-Driven Services
**Description**: Separate services for Members, Memberships, Check-ins

**Pros**:
- Clear separation of concerns
- Easier to test
- Can evolve independently

**Cons**:
- More files to manage
- Need to coordinate between services
- Slightly more complex

### Option 3: Event-Driven Architecture
**Description**: Services communicate via events

**Pros**:
- Loose coupling
- Audit trail built-in
- Scalable

**Cons**:
- Overkill for current scale
- More infrastructure needed
- Harder to debug

## Unknowns
- [ ] Expected number of members? (affects scaling decisions)
- [ ] Check-in frequency? (affects performance requirements)
- [ ] Reporting needs? (affects data model)

## Clarifying Questions
1. Should members be able to self-register or staff-only?
2. What membership plan types exist?
3. Is QR code check-in required?

## Recommendation
**Option 2: Domain-Driven Services** - Best balance of simplicity and maintainability for this scale.

## Next Steps
- Answer clarifying questions
- Run `/claudeflow:plan` with Option 2
```

---

### Step 3: Create Implementation Plan

```
User: /claudeflow:plan
```

```
PlannerAgent activated (Planning Mode)

Task: Create implementation plan for Member Management

Recommended Model: Opus
Why:
  - Need detailed architecture
  - Multiple components to design
  - Risk analysis required

Proceed with Opus?
```

```
User: Yes
```

**Input:**
- Chosen approach: Domain-Driven Services
- Members can self-register via portal
- Membership types: Monthly, Quarterly, Annual
- QR code check-in required

**Output:** `claude-flow-artifact/plans/member-management-plan.md`

```markdown
# Implementation Plan: Member Management Module

## Problem Statement
Build a complete member management system for the gym app with CRUD operations,
membership plans, and QR-based check-ins.

## Chosen Approach
Domain-Driven Services with three core domains:
1. Members (profile, registration)
2. Memberships (plans, subscriptions)
3. Check-ins (attendance, QR codes)

## Architecture

### Components
| Component | Responsibility | Location |
|-----------|----------------|----------|
| Member Entity | Member data model | `packages/shared/entities/Member.ts` |
| Membership Entity | Plan & subscription model | `packages/shared/entities/Membership.ts` |
| CheckIn Entity | Attendance records | `packages/shared/entities/CheckIn.ts` |
| MemberService | Member CRUD operations | `apps/trangle-gym/src/services/MemberService.ts` |
| MembershipService | Plan management | `apps/trangle-gym/src/services/MembershipService.ts` |
| CheckInService | Check-in/out logic | `apps/trangle-gym/src/services/CheckInService.ts` |
| Member API | REST endpoints | `apps/trangle-gym/src/app/api/members/` |
| Member UI | List, form, details | `apps/trangle-gym/src/components/members/` |

### Component Diagram
```
┌─────────────────────────────────────────────────────┐
│                    Frontend                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │
│  │ MemberList  │  │ MemberForm  │  │ CheckInView │  │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  │
└─────────┼────────────────┼────────────────┼─────────┘
          │                │                │
          ▼                ▼                ▼
┌─────────────────────────────────────────────────────┐
│                   API Routes                         │
│  /api/members    /api/memberships    /api/checkins  │
└─────────┬────────────────┬────────────────┬─────────┘
          │                │                │
          ▼                ▼                ▼
┌─────────────────────────────────────────────────────┐
│                   Services                           │
│  MemberService   MembershipService   CheckInService │
└─────────┬────────────────┬────────────────┬─────────┘
          │                │                │
          └────────────────┼────────────────┘
                           ▼
                    ┌─────────────┐
                    │   MongoDB   │
                    └─────────────┘
```

## Data Flow

1. Staff creates member via MemberForm
2. Form submits to `/api/members` POST
3. MemberService validates and creates in MongoDB
4. Member receives welcome email with QR code
5. Member checks in by scanning QR
6. CheckInService records attendance

## Technical Decisions

| Decision | Rationale |
|----------|-----------|
| Zod for validation | Consistent with existing patterns |
| QR uses member ID | Simple, no extra infrastructure |
| Soft delete for members | Preserve history, GDPR compliance |

## Key Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| QR code spoofing | High | Sign QR payload with secret |
| Duplicate registrations | Medium | Email uniqueness constraint |
| Performance at scale | Low | Add indexes, pagination |

## Non-Goals (Explicit)

- ❌ Payment processing (separate module)
- ❌ Class booking (future feature)
- ❌ Mobile app (web only for now)

## Implementation Phases

### Phase 1: Core Entities & Member CRUD
- Member entity and validation
- MemberService with CRUD
- API routes
- Basic list UI

### Phase 2: Memberships
- Membership entity
- MembershipService
- Link members to plans
- Membership UI

### Phase 3: Check-ins
- CheckIn entity
- CheckInService
- QR generation
- Check-in UI

## Success Criteria
- [ ] Can create, read, update, delete members
- [ ] Can assign membership plans
- [ ] Can check in via QR code
- [ ] All operations have tests
- [ ] UI matches existing patterns
```

---

### Step 4: Create ADR for Key Decision

```
User: /claudeflow:decision
```

**Output:** `claude-flow-artifact/decisions/ADR-001-member-qr-check-in.md`

```markdown
# ADR-001: QR Code Check-in Implementation

## Status
Accepted

## Date
2024-01-15

## Context
We need a way for gym members to check in when they arrive.
Options considered: RFID cards, mobile app, QR codes, manual entry.

## Decision
Use QR codes containing signed member IDs.
- QR contains: `{ memberId, timestamp, signature }`
- Signature uses HMAC-SHA256 with server secret
- QR displayed in member's portal dashboard

## Consequences

### Positive
- No additional hardware (RFID readers)
- Works on any device with camera
- Easy to implement

### Negative
- Requires member to have smartphone
- QR can be shared (mitigated by timestamp)

### Neutral
- Need to handle expired QR codes (regenerate daily)

## Alternatives Considered

### RFID Cards
- **Rejected because**: Hardware cost, card management overhead

### Mobile App
- **Rejected because**: Out of scope, longer timeline

### Manual Entry
- **Rejected because**: Slow, error-prone, not scalable
```

---

## Phase 2: Story Creation

### Step 5: Create User Stories

```
User: /claudeflow:stories
```

```
StoryAgent activated

Task: Create user stories for Member Management

Recommended Model: Sonnet
Why:
  - Need clear acceptance criteria
  - Multiple scenarios to cover
  - Balance of detail and efficiency

Proceed with Sonnet?
```

```
User: Yes
```

**Output:** `claude-flow-artifact/stories/member-management-stories.md`

```markdown
# Stories: Member Management Module

**Epic**: Member Management
**Total Stories**: 5
**Total Points**: 21

---

## Story: S1 - Member Entity & Basic CRUD

**Epic Link**: Member Management
**Story Points**: 5
**Priority**: Critical

### Description
As a **gym staff member**, I want to **create and manage member profiles**
so that **I can track gym membership**.

### Acceptance Criteria
- ✅ Can create member with name, email, phone, DOB
- ✅ Email must be unique
- ✅ Can view member list with search/filter
- ✅ Can edit member details
- ✅ Can soft-delete member (deactivate)
- ✅ Validation errors shown clearly

### Subtasks
1. [ ] 1.1 Create Member entity with Zod schema
2. [ ] 1.2 Create MemberService with CRUD methods
3. [ ] 1.3 Create API routes (GET, POST, PUT, DELETE)
4. [ ] 1.4 Create MemberList component with DataGrid
5. [ ] 1.5 Create MemberForm component
6. [ ] 1.6 Write unit tests for service
7. [ ] 1.7 Write API integration tests

### Technical Notes
- Follow existing entity pattern in `packages/shared/entities/`
- Use existing DataGrid component for list
- Soft delete: add `deletedAt` field

### Dependencies
- None (first story)

---

## Story: S2 - Membership Plans Management

**Epic Link**: Member Management
**Story Points**: 5
**Priority**: High

### Description
As a **gym manager**, I want to **define membership plans**
so that **members can subscribe to appropriate plans**.

### Acceptance Criteria
- ✅ Can create plans (Monthly, Quarterly, Annual)
- ✅ Each plan has name, duration, price
- ✅ Can activate/deactivate plans
- ✅ Can view all plans in list
- ✅ Can edit plan details

### Subtasks
1. [ ] 2.1 Create MembershipPlan entity
2. [ ] 2.2 Create MembershipPlanService
3. [ ] 2.3 Create API routes for plans
4. [ ] 2.4 Create PlanList component
5. [ ] 2.5 Create PlanForm component
6. [ ] 2.6 Write tests

### Technical Notes
- Duration in days for flexibility
- Price in cents to avoid float issues

### Dependencies
- None (can parallel with S1)

---

## Story: S3 - Assign Membership to Member

**Epic Link**: Member Management
**Story Points**: 3
**Priority**: High

### Description
As a **gym staff member**, I want to **assign a membership plan to a member**
so that **their access is tracked**.

### Acceptance Criteria
- ✅ Can select plan when creating member
- ✅ Can change plan on existing member
- ✅ Membership shows start date, end date
- ✅ Can see membership status (active, expired, cancelled)
- ✅ History of memberships preserved

### Subtasks
1. [ ] 3.1 Create Membership entity (links member to plan)
2. [ ] 3.2 Add membership logic to MemberService
3. [ ] 3.3 Update MemberForm with plan selection
4. [ ] 3.4 Show membership status in MemberList
5. [ ] 3.5 Write tests

### Technical Notes
- Membership is separate from MembershipPlan
- Member → Membership → MembershipPlan

### Dependencies
- S1: Member CRUD
- S2: Membership Plans

---

## Story: S4 - QR Code Generation

**Epic Link**: Member Management
**Story Points**: 3
**Priority**: Medium

### Description
As a **gym member**, I want to **see my QR code in the portal**
so that **I can check in at the gym**.

### Acceptance Criteria
- ✅ QR code visible on member dashboard
- ✅ QR contains signed member ID
- ✅ QR regenerates daily for security
- ✅ Can download QR as image

### Subtasks
1. [ ] 4.1 Create QR generation utility
2. [ ] 4.2 Create QR signing service (HMAC)
3. [ ] 4.3 Add QR component to member dashboard
4. [ ] 4.4 Add download button
5. [ ] 4.5 Write tests

### Technical Notes
- Use `qrcode` npm package
- Sign with `NEXT_PUBLIC_QR_SECRET` env var
- Include timestamp in payload

### Dependencies
- S1: Member exists

---

## Story: S5 - Check-in System

**Epic Link**: Member Management
**Story Points**: 5
**Priority**: Medium

### Description
As a **gym staff member**, I want to **scan member QR codes**
so that **attendance is recorded**.

### Acceptance Criteria
- ✅ Can scan QR via camera
- ✅ Shows member name and photo on scan
- ✅ Shows membership status (active/expired)
- ✅ Records check-in with timestamp
- ✅ Can view today's check-ins
- ✅ Rejects invalid/expired QR codes

### Subtasks
1. [ ] 5.1 Create CheckIn entity
2. [ ] 5.2 Create CheckInService
3. [ ] 5.3 Create QR scanner component
4. [ ] 5.4 Create check-in confirmation UI
5. [ ] 5.5 Create today's check-ins list
6. [ ] 5.6 Write tests

### Technical Notes
- Use `react-qr-reader` for scanning
- Verify QR signature before accepting
- Check membership is active

### Dependencies
- S3: Memberships (to verify active)
- S4: QR codes exist

---

## Implementation Order

1. **S1: Member CRUD** - Foundation, no dependencies
2. **S2: Membership Plans** - Can parallel with S1
3. **S3: Assign Membership** - Depends on S1, S2
4. **S4: QR Generation** - Depends on S1
5. **S5: Check-in System** - Depends on S3, S4
```

---

## Phase 3: Sprint Execution

### Step 6: Create Sprint

```
User: /claudeflow:sprint create gym-members
```

```
ArchivistAgent activated

Creating sprint from: claude-flow-artifact/stories/member-management-stories.md

Sprint Created: gym-members
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Stories loaded: 5
Total points: 21

📋 S1: Member Entity & Basic CRUD [5 pts]
📋 S2: Membership Plans Management [5 pts]
📋 S3: Assign Membership to Member [3 pts]
📋 S4: QR Code Generation [3 pts]
📋 S5: Check-in System [5 pts]

Sprint file: claude-flow-artifact/sprints/gym-members.md

Run /claudeflow:sprint next to start first story.
```

---

### Step 7: Start First Story

```
User: /claudeflow:sprint next
```

```
Starting Story S1: Member Entity & Basic CRUD

Story Details:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

As a **gym staff member**, I want to **create and manage member profiles**
so that **I can track gym membership**.

Acceptance Criteria:
- ✅ Can create member with name, email, phone, DOB
- ✅ Email must be unique
- ✅ Can view member list with search/filter
- ✅ Can edit member details
- ✅ Can soft-delete member (deactivate)
- ✅ Validation errors shown clearly

Subtasks:
- [ ] 1.1 Create Member entity with Zod schema
- [ ] 1.2 Create MemberService with CRUD methods
- [ ] 1.3 Create API routes (GET, POST, PUT, DELETE)
- [ ] 1.4 Create MemberList component with DataGrid
- [ ] 1.5 Create MemberForm component
- [ ] 1.6 Write unit tests for service
- [ ] 1.7 Write API integration tests

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Sprint updated: S1 marked as In Progress

Ready to implement. Run /claudeflow:implement to start coding.
```

---

### Step 8: Implement Story

```
User: /claudeflow:implement
```

```
ImplementerAgent activated

Task: Implement S1 - Member Entity & Basic CRUD

Recommended Model: Opus
Why:
  - Multiple files to create
  - Need to follow existing patterns precisely
  - Service logic requires careful implementation

Proceed with Opus?
```

```
User: Yes
```

**The agent then:**
1. Reads existing entity patterns
2. Creates `Member.ts` entity
3. Creates `MemberService.ts`
4. Creates API routes
5. Creates UI components
6. Runs lint/type-check

**Output Summary:**

```markdown
# Implementation Complete: S1 - Member Entity & Basic CRUD

## Summary
Created complete member management with entity, service, API, and UI.

## Changes Made

### Files Created
| File | Purpose |
|------|---------|
| `packages/shared/entities/Member.ts` | Member entity with Zod validation |
| `apps/trangle-gym/src/services/MemberService.ts` | CRUD operations |
| `apps/trangle-gym/src/app/api/members/route.ts` | GET all, POST |
| `apps/trangle-gym/src/app/api/members/[id]/route.ts` | GET, PUT, DELETE |
| `apps/trangle-gym/src/components/members/MemberList.tsx` | Data table |
| `apps/trangle-gym/src/components/members/MemberForm.tsx` | Create/edit form |

## Validation
- [x] Linting passed
- [x] Type check passed
- [x] Manual testing done

## Next Steps
- [ ] Run /claudeflow:test to generate tests
- [ ] Run /claudeflow:review for code review
```

---

### Step 9: Generate Tests

```
User: /claudeflow:test
```

**Output:** Tests created for MemberService and API routes.

---

### Step 10: Review Code

```
User: /claudeflow:review
```

**Output:** Code review with minor suggestions, all addressed.

---

### Step 11: Complete Story

```
User: /claudeflow:sprint complete S1
```

```
Story S1 Completed!
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📊 Sprint Progress: ████░░░░░░░░░░░░ 24% (1/5 stories, 5/21 pts)

✅ Completed:
   S1: Member Entity & Basic CRUD [5 pts]

📋 Next Up:
   S2: Membership Plans Management [5 pts]

Run /claudeflow:sprint next to continue.
```

---

### Step 12: Continue Sprint

Repeat steps 7-11 for each remaining story:
- S2: Membership Plans
- S3: Assign Membership
- S4: QR Generation
- S5: Check-in System

---

### Step 13: End of Day Archive

```
User: /claudeflow:archive
```

**Output:** `claude-flow-artifact/devlog/2024-01-15.md`

```markdown
# Devlog: 2024-01-15

## Session Summary
Completed member entity and CRUD operations for gym management module.

## What Was Planned
- Set up Member Management module
- Create entities and services

## What Was Done
- ✅ Analyzed existing codebase
- ✅ Created implementation plan
- ✅ Created 5 user stories
- ✅ Started sprint
- ✅ Completed S1: Member CRUD

## Key Decisions Made
| Decision | Rationale | ADR |
|----------|-----------|-----|
| QR check-in with signed payload | No hardware needed | ADR-001 |
| Domain-driven services | Clear separation | - |

## Code Changes
- Created Member entity, service, API, UI
- 6 new files, ~400 lines of code

## Next Steps
1. [ ] Complete S2: Membership Plans
2. [ ] Complete S3: Assign Membership
3. [ ] Complete S4: QR Generation
4. [ ] Complete S5: Check-in System
```

---

### Step 14: Next Day - Resume

```
User: /claudeflow:sprint status
```

```
📊 Sprint: gym-members
═══════════════════════════════════════

Progress: ████░░░░░░░░░░░░ 24% (1/5 stories)

✅ Completed (1):
   S1: Member Entity & Basic CRUD [5 pts] ✓

📋 Pending (4):
   S2: Membership Plans Management [5 pts]
   S3: Assign Membership to Member [3 pts]
   S4: QR Code Generation [3 pts]
   S5: Check-in System [5 pts]

Next up: S2 - Membership Plans Management
```

```
User: /claudeflow:sprint next
```

Continue with S2...

---

### Step 15: Sprint Complete

After all stories done:

```
User: /claudeflow:sprint close
```

**Output:** `claude-flow-artifact/sprints/gym-members-summary.md`

```markdown
# Sprint Summary: gym-members

## Overview
- **Duration**: 2024-01-15 to 2024-01-18
- **Stories Completed**: 5/5
- **Points Delivered**: 21/21

## Completed Stories
| Story | Points | Time |
|-------|--------|------|
| S1: Member CRUD | 5 | 3h |
| S2: Membership Plans | 5 | 2h |
| S3: Assign Membership | 3 | 1.5h |
| S4: QR Generation | 3 | 1h |
| S5: Check-in System | 5 | 3h |

## Velocity
- Points planned: 21
- Points completed: 21
- Velocity: 100%

## Key Decisions
- ADR-001: QR Code Check-in Implementation

## Deliverables
- Member entity with full CRUD
- Membership plan management
- QR-based check-in system
- Complete test coverage

## Lessons Learned
- QR library integration was smoother than expected
- Should have created shared types earlier
```

---

## Summary

This example demonstrated the complete ClaudeFlow workflow:

1. **Analyze** - Understand existing codebase
2. **Brainstorm** - Explore options
3. **Plan** - Create detailed implementation plan
4. **Decision** - Document key architectural decisions
5. **Stories** - Break into implementable stories
6. **Sprint** - Track and execute stories
7. **Implement** - Write code with AI assistance
8. **Test** - Generate tests
9. **Review** - Code review
10. **Archive** - Log daily progress

The result: A complete feature delivered in a structured, trackable way with full documentation.
