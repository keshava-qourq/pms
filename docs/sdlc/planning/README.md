# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Internal team members sign in and are invited by an administrator; access is flat and equal, with the admin distinguished only by invite rights.

Assumption surfaced: email/password auth with admin invites by email, no SSO/SAML in the first version; single region, no special regulatory or data-residency requirements for general-industry internal tooling.

**Related:** US-001, US-002, US-003, US-013, US-018

### EPIC-002 · approved · source: planning:EPIC-002

Work is organized into projects containing tasks; a projects overview dashboard gives an at-a-glance view of the few dozen active projects.

Sized for a single small team of up to ~25 users managing a few dozen active projects at a time.

**Related:** US-004, US-005, US-014

### EPIC-003 · approved · source: planning:EPIC-003

Each project contains tasks; a task has an owner, due date, and status moving it through the workflow.

Assumption surfaced: at Lightweight MVP scope the task's core attributes are owner, due date, and status. Timeline/Gantt views, task dependencies, milestones, file attachments, and activity history discussed in the broader vision are deferred to a later version.

**Related:** US-006, US-007, US-015

### EPIC-004 · approved · source: planning:EPIC-004

The same tasks can be viewed interchangeably as a Kanban board and as a task list, staying in sync because both operate over the same underlying tasks.

Assumption surfaced: the timeline/Gantt view with dependencies and milestones from the broader vision is beyond Lightweight MVP scope and not included in this version.

**Related:** US-008, US-009, US-016, US-017

### EPIC-005 · approved · source: planning:EPIC-005

Team members collaborate in context on individual tasks through comments, checklists/subtasks, and labels.

Assumption surfaced: comments, checklists/subtasks, and labels are assumed standard collaboration features rather than explicitly confirmed. File attachments and a full activity history are beyond Lightweight MVP scope and not included in this version.

**Related:** US-010, US-011, US-012

### PLAN-SPRINT-1 · draft · source: planning:Sprint 1

Sprint 1 goal: stand up authentication, invitations, and flat equal-access permissions. Capacity 20.

Plan status is 'preview, version 0' (not yet approved).
Items: EPIC-001 (epic, unassigned); US-001 Sign in with email and password (8pts, backend-agent) with sub-tasks for login/me endpoints, session/token middleware, and sign-in form + route guard (frontend-agent); US-002 Admin invites team members by email (8pts, backend-agent) with sub-tasks for POST /invitations with admin-only auth + duplicate check, accept-invite flow, and invite email delivery via Redis queue + SendGrid (integration-agent); US-003 Equal access to all projects and tasks (3pts, backend-agent).

**Related:** EPIC-001, US-001, US-002, US-003

### PLAN-SPRINT-2 · draft · source: planning:Sprint 2

Sprint 2 goal: deliver project management, the projects dashboard, and task creation/editing. Capacity 20.

Plan status is 'preview, version 0' (not yet approved).
Items: EPIC-002 (epic, unassigned); US-004 Create and manage a project (5pts, backend-agent); US-005 Projects overview dashboard (5pts, frontend-agent); EPIC-003 (epic, unassigned); US-006 Create a task with owner, due date, and status (5pts, backend-agent); US-007 Update task status and details (3pts, backend-agent).
Conflict: development phase records 'Sprint 2 Ticket US-013' (Monochrome theme for sign-in and invite screens) as delivered here, even though US-013 is thematically grouped with the other monochrome stories under Sprint 4's goal and plan grouping. Recorded as given, not reconciled.

**Related:** EPIC-002, US-004, US-005, EPIC-003, US-006, US-007, US-013

### PLAN-SPRINT-3 · draft · source: planning:Sprint 3

Sprint 3 goal: ship interchangeable Kanban/list task views plus comments, checklists, and labels. Capacity 20.

Plan status is 'preview, version 0' (not yet approved).
Items: EPIC-004 (epic, unassigned); US-008 Kanban board view of tasks (8pts, frontend-agent) with sub-tasks for board columns, drag-and-drop PATCH calls, and shared-state sync; US-009 Task list view (3pts, frontend-agent); EPIC-005 (epic, unassigned); US-010 Comment on a task (3pts, backend-agent); US-011 Checklists and subtasks on a task (3pts, backend-agent); US-012 Labels on a task (3pts, backend-agent).

**Related:** EPIC-004, US-008, US-009, EPIC-005, US-010, US-011, US-012

### PLAN-SPRINT-4 · draft · source: planning:Sprint 4

Sprint 4 goal: apply the monochrome theme across all screens, remove redundant sign-in copy, and verify with a visual/accessibility QA pass. Capacity 20.

Plan status is 'preview, version 0' (not yet approved).
Items: US-013 Monochrome theme for sign-in and invite screens (2pts, frontend-agent) — note dev phase recorded this ticket under 'Sprint 2' instead; US-018 Remove descriptive paragraph from sign-in form (1pt, frontend-agent); US-014 Monochrome theme for projects dashboard and project screens (3pts, frontend-agent); US-015 Monochrome theme for task creation and editing screens (2pts, frontend-agent); US-016 Monochrome theme and status distinction for the Kanban board (3pts, frontend-agent); US-017 Visual regression and accessibility check for the new monochrome theme (2pts, qa-agent).

**Related:** US-013, US-014, US-015, US-016, US-017, US-018
<!-- sdlc:auto:end narrative -->
