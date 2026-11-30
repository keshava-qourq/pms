# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-001 · approved · source: architecture:summary

Architecture revision 2 (v1 approved) is a frontend-only restyle: every delivered screen moves to a black-and-white/greyscale monochrome design, distinguishing status/errors by shading, borders, typography and contrast rather than color.

No backend, data model, API, deployment, service or runtime change was required; all component ids and endpoint paths carry forward unchanged. Includes a cross-screen visual-regression and accessibility QA pass at desktop and mobile widths (US-017). An optional end-to-end/visual-regression test library is recommended to support US-017.

**Related:** US-013, US-014, US-015, US-016, US-017

### ARCH-002 · approved · source: architecture:components:frontend

Web App (React 19): responsive single-page UI covering sign-in, dashboard, Kanban, list, and task detail with comments/checklists/labels, now styled with the monochrome design system.

Keeps views in sync over shared task state. Applies monochrome black-and-white/greyscale design across all screens, distinguishing status and errors by shading, borders, typography and contrast rather than color (US-013..US-017).

**Related:** US-013, US-014, US-015, US-016, US-017

### ARCH-003 · approved · source: architecture:components:backend

API Service (FastAPI 0.115): REST API for auth, projects, tasks, comments, checklists and labels; enforces sign-in and admin-only invites; enqueues outbound notifications.

Enforces sign-in on all project/task endpoints and admin-only invites. Enqueues outbound notifications rather than sending them inline.

### ARCH-004 · approved · source: architecture:components:worker

Notification Worker (Celery, Python): consumes queued jobs to push Slack webhook messages and send SendGrid emails in the background, retrying on transient failures.

Decouples outbound Slack/email side-effects from the request path.

### ARCH-005 · approved · source: architecture:components:database

PostgreSQL Database (PostgreSQL 16): stores users, invitations, projects, tasks, comments, checklist items, labels and in-app notifications with their relationships.

Single relational store for all entity relationships described in the data model.

### ARCH-006 · approved · source: architecture:components:queue

Redis Queue (Redis 7): message broker holding outbound notification jobs so saves return immediately and failed sends are retried.

Backs the Notification Worker; matches the requirements-phase Redis queue service.

### ARCH-007 · approved · source: architecture:components:object_store

File Storage (Amazon S3): object storage bucket provisioned for task file attachments.

Matches the requirements-phase S3 service for attachments.

### ARCH-008 · approved · source: architecture:critical_paths:sign-in

Email/password sign-in: credentials verified against a password hash, a JWT is issued, and unauthenticated access to project/task pages redirects to sign-in.

Sign-in and invite screens render in the monochrome theme; the invalid-credentials error is distinguished by contrast and typography, not color (US-013).

**Related:** US-001, US-013

### ARCH-009 · approved · source: architecture:critical_paths:create-task

Create task and notify: creating a task persists it and enqueues Slack and email notifications so the save is not blocked by outbound side-effects.

Decouples notification delivery from the task-creation request path via the queue/worker.

### ARCH-010 · approved · source: architecture:critical_paths:kanban-drag

Kanban drag updates status: dragging a card to another column patches the task status, persists it, and reflects the change in the list view via shared task state.

In the monochrome theme, columns and cards are told apart by shading, borders and labels; the moved card's new status is reflected visually without relying on color (US-016).

**Related:** US-016

### ARCH-011 · approved · source: architecture:entities

Data model covers users/invitations, projects, tasks, comments, checklist items, labels (many-to-many via task_labels), and in-app notifications.

- users: id, email, password_hash, name, is_admin, created_at
- invitations: id, email, token, invited_by, accepted, created_at, expires_at
- projects: id, name, description, created_by, created_at
- tasks: id, project_id, title, description, owner_id, due_date, status, created_at, updated_at
- comments: id, task_id, author_id, body, created_at
- checklist_items: id, task_id, title, is_complete, position
- labels: id, name, color
- task_labels: task_id, label_id
- notifications: id, user_id, type, payload, read, created_at

### ARCH-012 · approved · source: architecture:endpoints

REST API surface spans auth, invitations, projects, tasks, comments, checklist items, labels and notifications.

- POST /auth/login - authenticate, returns JWT.
- POST /auth/accept-invite - invitee sets password via invite token.
- GET /auth/me - current signed-in user.
- POST /invitations - admin invites colleague; blocks duplicate existing members.
- GET/POST /projects, GET /projects/{id}, PATCH /projects/{id} - project CRUD; name required on create.
- GET /projects/{id}/tasks, POST /projects/{id}/tasks - list/create tasks (title required; create enqueues notification).
- GET /tasks/{id} - task with comments, checklist, labels.
- PATCH /tasks/{id} - update status/owner/due date; enqueues notification.
- GET/POST /tasks/{id}/comments - list chronological comments / post comment (empty text rejected).
- POST /tasks/{id}/checklist - add checklist item, starts incomplete.
- PATCH /checklist/{id} - toggle complete state.
- GET /labels - list labels.
- POST /tasks/{id}/labels, DELETE /tasks/{id}/labels/{label_id} - apply/remove label.
- GET /notifications - current user's in-app notifications.

### ARCH-013 · approved · source: architecture:deployment_nodes

Six deployment nodes: web, api, worker, postgres, redis, and s3.

- web: React 19 SPA served via Next.js, Node.js.
- api: FastAPI 0.115 on Uvicorn, Python 3.12.
- worker: Celery worker, Python 3.12.
- postgres: Amazon RDS for PostgreSQL 16.
- redis: Redis 7 (redis:7-alpine).
- s3: Amazon S3 bucket.

### ARCH-014 · approved · source: architecture:tech_decisions:frontend

Frontend: React 19 chosen over Vue/Svelte to drive the state-heavy, live-updating Kanban/list/task-detail screens from one responsive codebase, delivered via a scaffolded Next.js app.

The monochrome restyle (US-013..US-017) is handled with shared CSS/design tokens over the same component tree, conveying status/errors via shading, borders, typography and contrast rather than color.

**Related:** US-013, US-014, US-015, US-016, US-017

### ARCH-015 · approved · source: architecture:tech_decisions:backend

Backend: FastAPI 0.115 chosen over Flask/Django REST Framework to serve project/task CRUD, enforce JWT auth, and wire the one-way Slack/email integrations, with automatic OpenAPI docs.

No change in this revision; carried forward from requirements-phase decision.

### ARCH-016 · approved · source: architecture:tech_decisions:database

Database: PostgreSQL 16 chosen over MySQL/SQLite because the relational model (projects-tasks-comments-checklists and many-to-many labels) maps naturally to it, with ample capacity headroom.

Comfortably within capacity for a few dozen projects and 25 users.

### ARCH-017 · approved · source: architecture:tech_decisions:cloud

Cloud: AWS chosen over GCP/Azure to provide managed RDS PostgreSQL, S3 and compute in one place for a single internal team.

Scales down affordably for 25 users; avoids stitching multiple vendors together.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| frontend | Web App | React 19 | Responsive single-page UI: sign-in, projects dashboard, Kanban board, task list, task detail with comments, checklists and labels. Keeps views in sync over shared task state. Applies a monochrome black-and-white/greyscale design system across all screens, distinguishing status and errors by shading, borders, typography and contrast rather than color (US-013..US-017). | backend |
| backend | API Service | FastAPI 0.115 | REST API for auth, projects, tasks, comments, checklists and labels. Enforces sign-in on all project/task endpoints and admin-only invites. Enqueues outbound notifications. | database, queue, object_store |
| worker | Notification Worker | Celery (Python) | Consumes queued jobs to push Slack webhook messages and send SendGrid emails in the background, retrying on transient failures. | queue, database |
| database | PostgreSQL Database | PostgreSQL 16 | Stores users, invitations, projects, tasks, comments, checklist items, labels and in-app notifications with their relationships. | — |
| queue | Redis Queue | Redis 7 | Message broker holding outbound notification jobs so saves return immediately and failed sends are retried. | — |
| object_store | File Storage | Amazon S3 | Object storage bucket provisioned for task file attachments. | — |

```mermaid
graph TD
  c_frontend["Web App"]
  c_backend["API Service"]
  c_worker["Notification Worker"]
  c_database["PostgreSQL Database"]
  c_queue["Redis Queue"]
  c_object_store["File Storage"]
  c_frontend --> c_backend
  c_backend --> c_database
  c_backend --> c_queue
  c_backend --> c_object_store
  c_worker --> c_queue
  c_worker --> c_database
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### Email/password sign-in

A member submits credentials; the API verifies the password hash and issues a JWT. Unauthenticated access to project/task pages is redirected to sign-in. The sign-in and invite screens render in the monochrome theme, with the invalid-credentials error distinguished by contrast and typography, not color (US-013).

- **Components:** frontend, backend, database
- **Modules:** auth.router, auth.service, security.jwt, users.repository
- **Key functions:** login(email, password), verify_password(raw, hash), create_access_token(user_id), get_current_user(token)

```mermaid
sequenceDiagram
  participant U as Web App
  participant A as API Service
  participant D as PostgreSQL
  U->>A: POST /auth/login email and password
  A->>D: find user by email
  D-->>A: user with password hash
  A->>A: verify password
  A-->>U: 200 with JWT or 401 invalid credentials
```

### Create task and notify

A member creates a task in a project; the API persists it and enqueues Slack and email notifications so the save is not blocked.

- **Components:** frontend, backend, database, queue, worker
- **Modules:** tasks.router, tasks.service, tasks.repository, notifications.enqueue, worker.notify
- **Key functions:** create_task(project_id, payload), enqueue_notification(event), send_slack(webhook, message), send_email(to, subject, body)

```mermaid
sequenceDiagram
  participant U as Web App
  participant A as API Service
  participant D as PostgreSQL
  participant Q as Redis Queue
  participant W as Worker
  U->>A: POST /projects/{id}/tasks
  A->>D: insert task
  A->>Q: enqueue notification job
  A-->>U: 201 task created
  W->>Q: poll job
  W->>W: send Slack and email - retry on failure
```

### Kanban drag updates status

Dragging a card to another column patches the task status; the change persists and is reflected in the list view over the shared task state. In the monochrome theme columns and cards are told apart by shading, borders and labels, and the moved card's new status is reflected visually without relying on color (US-016).

- **Components:** frontend, backend, database
- **Modules:** board.dnd, tasks.router, tasks.service
- **Key functions:** onDragEnd(taskId, newStatus), update_task_status(task_id, status)

```mermaid
sequenceDiagram
  participant U as Web App
  participant A as API Service
  participant D as PostgreSQL
  U->>A: PATCH /tasks/{id} status=in_progress
  A->>D: update status
  D-->>A: updated task
  A-->>U: 200 updated task
  U->>U: refresh board and list from shared state
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| web | React 19 SPA (served via Next.js) | Node.js | single instance / CDN static | dev |
| api | FastAPI 0.115 (Uvicorn) | Python 3.12 | single container, vertical | dev |
| worker | Celery worker | Python 3.12 | single worker process | dev |
| postgres | Amazon RDS for PostgreSQL 16 | PostgreSQL 16 | single managed instance | dev |
| redis | Redis 7 (redis:7-alpine) | Redis 7 | single container | dev |
| s3 | Amazon S3 bucket | AWS S3 | managed | dev |

| Source | Target | Protocol |
|---|---|---|
| web | api | HTTPS |
| api | postgres | TCP/SSL |
| api | redis | TCP |
| api | s3 | HTTPS |
| worker | redis | TCP |
| worker | postgres | TCP/SSL |

```mermaid
graph LR
  n_web["web<br/>React 19 SPA (served via Next.js)"]
  n_api["api<br/>FastAPI 0.115 (Uvicorn)"]
  n_worker["worker<br/>Celery worker"]
  n_postgres["postgres<br/>Amazon RDS for PostgreSQL 16"]
  n_redis["redis<br/>Redis 7 (redis:7-alpine)"]
  n_s3["s3<br/>Amazon S3 bucket"]
  n_web -->|"HTTPS"| n_api
  n_api -->|"TCP/SSL"| n_postgres
  n_api -->|"TCP"| n_redis
  n_api -->|"HTTPS"| n_s3
  n_worker -->|"TCP"| n_redis
  n_worker -->|"TCP/SSL"| n_postgres
```
<!-- sdlc:auto:end deployment-view -->

<!-- sdlc:auto:start decisions -->
## Architecture Decisions

| Layer | Choice | ADR |
|---|---|---|
| Frontend | React 19 | [ADR-0001](adr/frontend.md) |
| Backend | FastAPI 0.115 | [ADR-0002](adr/backend.md) |
| Database | PostgreSQL 16 | [ADR-0003](adr/database.md) |
| Cloud | AWS | [ADR-0004](adr/cloud.md) |
<!-- sdlc:auto:end decisions -->

<!-- sdlc:auto:start links -->
## Related Documents

- [Data Model](data-model.md)
- [API Specification](api/openapi.yaml)
- [Architecture Decision Records](adr/README.md)
<!-- sdlc:auto:end links -->
