# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Authentication and Team Membership: internal team members sign in and are invited by an administrator; access is flat and equal, with the admin distinguished only by invite rights.

Assumption surfaced: email/password auth with admin-invites by email, no SSO/SAML in v1; single region, no special regulatory or data-residency requirements for this general-industry internal tool.

**Related:** US-001, US-002, US-003, US-013, US-018

### EPIC-002 · approved · source: planning:EPIC-002

Projects: work is organized into projects containing tasks; a dashboard gives the team an at-a-glance view of active projects.

Sized for a single small team of up to ~25 users managing a few dozen active projects at a time.

**Related:** US-004, US-005, US-014

### EPIC-003 · approved · source: planning:EPIC-003

Tasks: each project contains tasks with an owner, due date, and status that moves them through the workflow.

Assumption surfaced: at Lightweight MVP scope, core task attributes are owner, due date and status; timeline/Gantt views, dependencies, milestones, file attachments and activity history are deferred to a later version.

**Related:** US-006, US-007, US-015

### EPIC-004 · approved · source: planning:EPIC-004

Task Views: the same tasks are viewable interchangeably as a Kanban board and a task list, staying in sync because both operate over shared task data.

Assumption surfaced: the timeline/Gantt view with dependencies and milestones from the broader vision is beyond Lightweight MVP scope and not included in this version.

**Related:** US-008, US-009, US-016, US-017

### EPIC-005 · approved · source: planning:EPIC-005

Task Collaboration: team members collaborate in context on individual tasks through comments, checklists/subtasks, and labels.

Assumption surfaced: comments, checklists/subtasks and labels are assumed standard collaboration features rather than explicitly confirmed; file attachments and full activity history are beyond Lightweight MVP scope.

**Related:** US-010, US-011, US-012

### PLAN-SPRINT-1 · draft · source: planning:Sprint 1

Sprint 1 goal: stand up authentication, invitations, and flat equal-access permissions. Capacity 20.

Items: US-001 Sign in with email and password (8 pts, backend-agent; tasks: implement POST /auth/login & GET /auth/me, session/token middleware, sign-in form & route guard); US-002 Admin invites team members by email (8 pts, backend-agent; tasks: POST /invitations with admin-only auth & duplicate check, POST /auth/accept-invite flow, invite email via Redis queue + SendGrid); US-003 Equal access to all projects and tasks (3 pts, backend-agent). Plan status: preview, version 0.

**Related:** US-001, US-002, US-003

### PLAN-SPRINT-2 · draft · source: planning:Sprint 2

Sprint 2 goal: deliver project management, the projects dashboard, and task creation/editing. Capacity 20.

Items: US-004 Create and manage a project (5 pts, backend-agent); US-013 Monochrome theme for sign-in and invite screens (2 pts, frontend-agent); US-005 Projects overview dashboard (5 pts, frontend-agent); US-006 Create a task with owner, due date, and status (5 pts, backend-agent); US-007 Update task status and details (3 pts, backend-agent). Plan status: preview, version 0.

**Related:** US-004, US-013, US-005, US-006, US-007

### PLAN-SPRINT-3 · draft · source: planning:Sprint 3

Sprint 3 goal: ship interchangeable Kanban/list task views plus comments, checklists, and labels. Capacity 20.

Items: US-008 Kanban board view of tasks (8 pts, frontend-agent; tasks: build board grouped by status columns, drag-and-drop status updates via PATCH /tasks/{id}, keep board state in sync with shared task data); US-009 Task list view (3 pts, frontend-agent); US-010 Comment on a task (3 pts, backend-agent); US-011 Checklists and subtasks on a task (3 pts, backend-agent); US-012 Labels on a task (3 pts, backend-agent). Plan status: preview, version 0.

**Related:** US-008, US-009, US-010, US-011, US-012

### PLAN-SPRINT-4 · draft · source: planning:Sprint 4

Sprint 4 goal: apply the monochrome theme across all screens, remove redundant sign-in copy, and verify with a visual/accessibility QA pass. Capacity 20.

Items: US-014 Monochrome theme for projects dashboard and project screens (3 pts, frontend-agent); US-015 Monochrome theme for task creation and editing screens (2 pts, frontend-agent); US-016 Monochrome theme and status distinction for the Kanban board (3 pts, frontend-agent); US-017 Visual regression and accessibility check for the new monochrome theme (2 pts, qa-agent); US-018 Remove descriptive paragraph from sign-in form (1 pt, frontend-agent). Plan status: preview, version 0.

**Related:** US-014, US-015, US-016, US-017, US-018
<!-- sdlc:auto:end narrative -->
