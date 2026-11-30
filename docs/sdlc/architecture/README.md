# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-001 · approved · source: architecture:summary

Revision 2 of the solution architecture is a presentation-only change: a monochrome black-and-white theme applied across every delivered screen, with a cross-screen visual-regression/accessibility QA pass. No backend, data model, API, deployment or service change.

Scope of revision: sign-in, invite, projects dashboard, project create/edit, task create/edit, Kanban board (US-013..US-016) restyled to black-and-white/greyscale, distinguishing status, cards, errors and validation by shading, borders, typography and contrast rather than color; plus QA pass (US-017) at desktop and mobile widths. Entirely a React 19 presentation-layer concern -- component ids, endpoint paths and the rest of the design carry forward unchanged from revision 1. Frontend component responsibility updated to note the monochrome design system; an optional end-to-end/visual-regression test library is recommended to support US-017. Architecture version 1, status approved.

**Related:** REQ-TECH-STACK, REQ-SCOPE

### ARCH-COMP-FRONTEND · approved · source: architecture:components:frontend

Web App (React 19): responsive single-page UI covering sign-in, projects dashboard, Kanban board, task list, task detail with comments/checklists/labels, kept in sync over shared task state.

Applies a monochrome black-and-white/greyscale design system across all screens, distinguishing status and errors by shading, borders, typography and contrast rather than color (US-013..US-017). Deployed as a React 19 SPA served via Next.js on Node.js.

**Related:** REQ-TECH-STACK, REQ-FEAT-VIEWS, US-013, US-014, US-015, US-016, US-017

### ARCH-COMP-BACKEND · approved · source: architecture:components:backend

API Service (FastAPI 0.115): REST API for auth, projects, tasks, comments, checklists and labels; enforces sign-in on project/task endpoints and admin-only invites; enqueues outbound notifications.

Deployed on Uvicorn, Python 3.12.

**Related:** REQ-TECH-STACK, REQ-FEAT-AUTH, REQ-FEAT-PROJECTS, REQ-FEAT-TASKS, REQ-FEAT-COLLAB

### ARCH-COMP-WORKER · approved · source: architecture:components:worker

Notification Worker (Celery, Python): consumes queued jobs to push Slack webhook messages and send SendGrid emails in the background, retrying on transient failures.

Deployed as a Celery worker on Python 3.12.

**Related:** REQ-SERVICES

### ARCH-COMP-DB · approved · source: architecture:components:database

PostgreSQL Database (PostgreSQL 16): stores users, invitations, projects, tasks, comments, checklist items, labels and in-app notifications with their relationships.

Deployed as Amazon RDS for PostgreSQL 16.

**Related:** REQ-TECH-STACK

### ARCH-COMP-QUEUE · approved · source: architecture:components:queue

Redis Queue (Redis 7): message broker holding outbound notification jobs so saves return immediately and failed sends are retried.

Deployed as redis:7-alpine container.

**Related:** REQ-SERVICES

### ARCH-COMP-S3 · approved · source: architecture:components:object_store

File Storage (Amazon S3): object storage bucket provisioned for task file attachments.

Note: task file attachments are out of the Lightweight MVP scope per planning assumptions (deferred to a later version), while the architecture still provisions the bucket -- flagged here for reconciliation.

**Related:** REQ-SERVICES

### ARCH-CP-SIGNIN · approved · source: architecture:critical_paths:signin

Email/password sign-in: credentials verified against password hash, JWT issued; unauthenticated access to project/task pages redirects to sign-in.

Sign-in and invite screens render in the monochrome theme; invalid-credentials error distinguished by contrast and typography, not color (US-013).

**Related:** ARCH-COMP-BACKEND, ARCH-COMP-FRONTEND, REQ-FEAT-AUTH

### ARCH-CP-CREATE-TASK · approved · source: architecture:critical_paths:create_task

Create task and notify: task is persisted and Slack/email notifications are enqueued so the save is not blocked.

API persists the task then enqueues notifications via Redis for the worker to send.

**Related:** ARCH-COMP-BACKEND, ARCH-COMP-QUEUE, ARCH-COMP-WORKER, REQ-FEAT-TASKS

### ARCH-CP-KANBAN · approved · source: architecture:critical_paths:kanban

Kanban drag updates status: dragging a card to another column patches task status; change persists and reflects in the list view over shared task state.

In the monochrome theme, columns and cards are told apart by shading, borders and labels; the moved card's new status is reflected visually without relying on color (US-016).

**Related:** ARCH-COMP-FRONTEND, ARCH-COMP-BACKEND, REQ-FEAT-VIEWS, US-016

### ARCH-ENTITIES · approved · source: architecture:entities

Data model covers users, invitations, projects, tasks, comments, checklist items, labels, task-label links, and notifications.

- users: id, email, password_hash, name, is_admin, created_at
- invitations: id, email, token, invited_by, accepted, created_at, expires_at
- projects: id, name, description, created_by, created_at
- tasks: id, project_id, title, description, owner_id, due_date, status, created_at, updated_at
- comments: id, task_id, author_id, body, created_at
- checklist_items: id, task_id, title, is_complete, position
- labels: id, name, color
- task_labels: task_id, label_id
- notifications: id, user_id, type, payload, read, created_at

**Related:** ARCH-COMP-DB

### ARCH-ENDPOINTS · approved · source: architecture:endpoints

REST API surface covers auth, invitations, projects, tasks, comments, checklist items, labels, and notifications.

- POST /auth/login; POST /auth/accept-invite; GET /auth/me
- POST /invitations (admin-only, blocks duplicate members)
- GET/POST /projects; GET/PATCH /projects/{id}
- GET/POST /projects/{id}/tasks
- GET /tasks/{id}; PATCH /tasks/{id} (status/owner/due date, enqueues notification)
- GET/POST /tasks/{id}/comments (empty text rejected)
- POST /tasks/{id}/checklist; PATCH /checklist/{id}
- GET /labels; POST /tasks/{id}/labels; DELETE /tasks/{id}/labels/{label_id}
- GET /notifications

**Related:** ARCH-COMP-BACKEND

### ARCH-DEPLOY-NODES · approved · source: architecture:deployment_nodes

Six deployment nodes: web, api, worker, postgres, redis, and s3.

- web: React 19 SPA served via Next.js, Node.js
- api: FastAPI 0.115 on Uvicorn, Python 3.12
- worker: Celery worker, Python 3.12
- postgres: Amazon RDS for PostgreSQL 16
- redis: Redis 7 (redis:7-alpine)
- s3: Amazon S3 bucket

**Related:** ARCH-COMP-FRONTEND, ARCH-COMP-BACKEND, ARCH-COMP-WORKER, ARCH-COMP-DB, ARCH-COMP-QUEUE, ARCH-COMP-S3

### ARCH-TECH-FRONTEND · approved · source: architecture:technology_decisions:frontend

React 19 chosen over Vue/Svelte to drive the three state-heavy live-updating screens from one responsive codebase.

Delivered via a scaffolded Next.js app. Monochrome restyle (US-013..US-017) handled with shared CSS/design tokens over the same component tree, conveying status/errors via shading, borders, typography and contrast rather than color.

**Related:** REQ-TECH-STACK, US-013, US-014, US-015, US-016, US-017

### ARCH-TECH-BACKEND · approved · source: architecture:technology_decisions:backend

FastAPI 0.115 chosen over Flask/Django REST Framework for clean CRUD, JWT enforcement, one-way Slack/email integration, and automatic OpenAPI docs.

No change in this revision.

**Related:** REQ-TECH-STACK

### ARCH-TECH-DB · approved · source: architecture:technology_decisions:database

PostgreSQL 16 chosen over MySQL/SQLite for the highly relational project/task/comment/checklist/label model, comfortably within capacity for a few dozen projects and 25 users.

No change in this revision.

**Related:** REQ-TECH-STACK

### ARCH-TECH-CLOUD · approved · source: architecture:technology_decisions:cloud

AWS chosen over GCP/Azure to provide managed RDS PostgreSQL, S3 and compute in one place for a single internal team, scaling down affordably for 25 users.

No change in this revision.

**Related:** REQ-TECH-STACK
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
