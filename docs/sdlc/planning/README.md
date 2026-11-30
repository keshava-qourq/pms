# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:epic:EPIC-001

Authentication and Team Membership: internal team members sign in and are invited by an administrator, with flat, equal access to all projects and tasks beyond the admin invite privilege.

Assumption surfaced: email/password auth with admin invites by email, no SSO/SAML in v1; single region, no special regulatory or data-residency requirements for general-industry internal tooling.

**Related:** US-001, US-002, US-003, US-013, US-018

### EPIC-002 · approved · source: planning:epic:EPIC-002

Projects: work is organized into projects containing tasks, with a projects overview dashboard giving an at-a-glance view of the few dozen active projects.

Sized for a single small team of up to ~25 users managing a few dozen active projects at a time.

**Related:** US-004, US-005, US-014

### EPIC-003 · approved · source: planning:epic:EPIC-003

Tasks: each project contains tasks with an owner, due date and status moving work through the workflow.

Assumption surfaced: at Lightweight MVP scope, core task attributes are owner, due date, status; timeline/Gantt views, dependencies, milestones, file attachments and activity history are deferred beyond MVP.

**Related:** US-006, US-007, US-015

### EPIC-004 · approved · source: planning:epic:EPIC-004

Task Views: the same tasks can be viewed interchangeably as a Kanban board and a task list, kept in sync over shared task data.

Assumption surfaced: the timeline/Gantt view with dependencies and milestones is beyond Lightweight MVP scope and not included in this version.

**Related:** US-008, US-009, US-016, US-017

### EPIC-005 · approved · source: planning:epic:EPIC-005

Task Collaboration: team members collaborate in context on individual tasks through comments, checklists/subtasks, and labels.

Assumption surfaced: comments, checklists/subtasks and labels are assumed standard collaboration features rather than explicitly confirmed. File attachments and full activity history are beyond Lightweight MVP scope.

**Related:** US-010, US-011, US-012

### PLAN-SPRINT-1 · draft · source: planning:plan:Sprint 1

Sprint 1 goal: stand up authentication, invitations, and flat equal-access permissions. Capacity 20.

Plan status: preview, version 0. Items include US-001 (8pts, backend-agent) with tasks for login/me and session middleware (backend-agent) and sign-in form/route guard (frontend-agent); US-002 (8pts, backend-agent) with invitation creation, accept-invite flow (backend-agent) and invite email delivery via Redis queue/SendGrid (integration-agent); US-003 (3pts, backend-agent); US-013 (2pts, frontend-agent); US-018 (1pt, frontend-agent).

**Related:** EPIC-001, US-001, US-002, US-003, US-013, US-018

### PLAN-SPRINT-2 · draft · source: planning:plan:Sprint 2

Sprint 2 goal: deliver project management, the projects dashboard, and task creation/editing. Capacity 20.

Plan status: preview, version 0. Items include US-004 (5pts, backend-agent); US-005 (5pts, frontend-agent); US-014 (3pts, frontend-agent); US-006 (5pts, backend-agent); US-007 (3pts, backend-agent); US-015 (2pts, frontend-agent).

**Related:** EPIC-002, EPIC-003, US-004, US-005, US-014, US-006, US-007, US-015

### PLAN-SPRINT-3 · draft · source: planning:plan:Sprint 3

Sprint 3 goal: ship interchangeable Kanban/list task views plus comments, checklists, and labels. Capacity 20.

Plan status: preview, version 0. Items include US-008 (8pts, frontend-agent) with tasks for board columns, drag-and-drop status updates via PATCH /tasks/{id}, and shared-state sync (all frontend-agent); US-009 (3pts, frontend-agent); US-016 (3pts, frontend-agent); US-017 (2pts, qa-agent); US-010 (3pts, backend-agent); US-011 (3pts, backend-agent); US-012 (3pts, backend-agent).

**Related:** EPIC-004, EPIC-005, US-008, US-009, US-016, US-017, US-010, US-011, US-012

### PLAN-SPRINT-4 · draft · source: planning:plan:Sprint 4

Sprint 4 goal: apply the monochrome theme across all screens, remove redundant sign-in copy, and verify with a visual/accessibility QA pass. Capacity 20.

Plan status: preview, version 0. This sprint's goal text repeats items already listed under Sprint 1-3 (US-013/US-018) and Sprint 2/3 (US-014/US-015/US-016/US-017) in the item list; no additional distinct items were listed separately for Sprint 4 beyond those already enumerated above.

**Related:** US-014, US-015, US-016, US-017, US-018
<!-- sdlc:auto:end narrative -->
