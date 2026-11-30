# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-001 · approved · source: architecture:summary

Approved architecture revision applying a monochrome black-and-white/greyscale restyle across every delivered screen, with no backend, data, API, deployment or service changes.

Architecture input gives version field '1' but its own summary text calls this 'Revision 2 of the PMS Solution Architecture' — both recorded as given, not reconciled.
Change scope: sign-in, invite, projects dashboard, project create/edit, task create/edit, and Kanban board screens (US-013–US-016) now use only black/white/greyscale tones, distinguishing status, cards, errors and validation by shading, borders, typography and contrast rather than color. Includes a cross-screen visual-regression and accessibility QA pass at desktop and mobile widths (US-017).
Entirely a React 19 presentation-layer change: all component ids, endpoint paths, data model and services carry forward unchanged. Frontend component responsibility text updated to note the monochrome design system; an optional end-to-end/visual-regression test library is recommended to support US-017.

**Related:** US-013, US-014, US-015, US-016, US-017

### ARCH-002 · approved · source: architecture:components

Six architecture components: web frontend, API backend, background worker, database, queue, and object store.

- frontend: Web App (React 19) — responsive SPA for sign-in, projects dashboard, Kanban board, task list, task detail (comments, checklists, labels); keeps views in sync over shared task state; applies the monochrome design system (US-013..US-017).
- backend: API Service (FastAPI 0.115) — REST API for auth, projects, tasks, comments, checklists, labels; enforces sign-in on all project/task endpoints and admin-only invites; enqueues outbound notifications.
- worker: Notification Worker (Celery, Python) — consumes queued jobs to push Slack webhook messages and SendGrid emails in the background, retrying on transient failures.
- database: PostgreSQL Database (PostgreSQL 16) — stores users, invitations, projects, tasks, comments, checklist items, labels, and in-app notifications with their relationships.
- queue: Redis Queue (Redis 7) — message broker holding outbound notification jobs so saves return immediately; failed sends retried.
- object_store: File Storage (Amazon S3) — bucket provisioned for task file attachments.

### ARCH-003 · approved · source: architecture:critical_paths

Three critical paths: sign-in, task creation with notification fan-out, and Kanban drag-to-update-status.

- Email/password sign-in: member submits credentials; API verifies password hash and issues a JWT; unauthenticated access to project/task pages redirects to sign-in. Sign-in/invite screens render in the monochrome theme; invalid-credentials error distinguished by contrast and typography, not color (US-013).
- Create task and notify: member creates a task in a project; API persists it and enqueues Slack + email notifications so the save is not blocked.
- Kanban drag updates status: dragging a card to another column patches the task status; change persists and reflects in the list view over shared task state. In the monochrome theme, columns/cards are told apart by shading, borders and labels, and the moved card's new status is shown without relying on color (US-016).

**Related:** US-013, US-016

### ARCH-004 · approved · source: architecture:entities

Relational data model covering users, invitations, projects, tasks, and their collaboration sub-entities.

- users: id, email, password_hash, name, is_admin, created_at.
- invitations: id, email, token, invited_by, accepted, created_at, expires_at.
- projects: id, name, description, created_by, created_at.
- tasks: id, project_id, title, description, owner_id, due_date, status, created_at, updated_at.
- comments: id, task_id, author_id, body, created_at.
- checklist_items: id, task_id, title, is_complete, position.
- labels: id, name, color.
- task_labels: task_id, label_id.
- notifications: id, user_id, type, payload, read, created_at.

### ARCH-005 · approved · source: architecture:endpoints

REST API surface for auth, invitations, projects, tasks, comments, checklists, labels, and notifications.

- POST /auth/login — authenticate, returns JWT.
- POST /auth/accept-invite — invitee sets password via invite token.
- GET /auth/me — current signed-in user.
- POST /invitations — admin invites colleague; blocks duplicates.
- GET /projects, POST /projects, GET /projects/{id}, PATCH /projects/{id} — project CRUD; name required on create.
- GET /projects/{id}/tasks, POST /projects/{id}/tasks — list/create tasks (title required; create enqueues notification).
- GET /tasks/{id} — task with comments, checklist, labels.
- PATCH /tasks/{id} — update status/owner/due date; enqueues notification.
- GET /tasks/{id}/comments, POST /tasks/{id}/comments — list chronological comments; empty text rejected.
- POST /tasks/{id}/checklist, PATCH /checklist/{id} — add checklist item (starts incomplete); toggle complete.
- GET /labels, POST /tasks/{id}/labels, DELETE /tasks/{id}/labels/{label_id} — label list/apply/remove.
- GET /notifications — current user's in-app notifications.

### ARCH-006 · approved · source: architecture:deployment_nodes

Six deployment nodes spanning web, API, worker, database, queue and object storage.

- web: React 19 SPA served via Next.js, Node.js.
- api: FastAPI 0.115 (Uvicorn), Python 3.12.
- worker: Celery worker, Python 3.12.
- postgres: Amazon RDS for PostgreSQL 16.
- redis: Redis 7 (redis:7-alpine).
- s3: Amazon S3 bucket.

### ARCH-007 · approved · source: architecture:technology_decisions

Confirmed technology choices and the alternatives considered for each layer.

- Frontend: React 19 (alternatives: Vue, Svelte) — drives the three state-heavy, live-updating screens (Kanban, list, task detail) from one responsive codebase with drag-and-drop and inline editing, via a scaffolded Next.js app; monochrome restyle (US-013..US-017) handled with shared CSS/design tokens over the same component tree.
- Backend: FastAPI 0.115 (alternatives: Flask, Django REST Framework) — serves project/task CRUD, enforces JWT auth on all pages, eases one-way Slack webhook/email integration, automatic OpenAPI docs.
- Database: PostgreSQL 16 (alternatives: MySQL, SQLite) — highly relational model (projects→tasks→comments/checklists, many-to-many labels) maps naturally; comfortably within capacity for a few dozen projects / 25 users.
- Cloud: AWS (alternatives: GCP, Azure) — managed RDS PostgreSQL, S3, and compute in one place for a single internal team; scales down affordably for 25 users.

**Related:** US-013, US-014, US-015, US-016, US-017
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
