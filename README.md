# Promotions Service

[![CI](https://github.com/CSCI-GA-2820-FA26-003/promotions/actions/workflows/ci.yml/badge.svg)](https://github.com/CSCI-GA-2820-FA26-003/promotions/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/CSCI-GA-2820-FA26-003/promotions/branch/master/graph/badge.svg)](https://codecov.io/gh/CSCI-GA-2820-FA26-003/promotions)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Python](https://img.shields.io/badge/Language-Python_3.12-blue.svg)](https://python.org/)
[![Flask](https://img.shields.io/badge/Framework-Flask_3-black.svg)](https://flask.palletsprojects.com/)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL_15-336791.svg)](https://www.postgresql.org/)

The Promotions service is one of the microservices that make up the NYU DevOps
e-commerce site. It owns everything about **promotions**: the deals that apply
to a product for a period of time, such as a flash sale, a Black Friday discount
or a 2-for-1 campaign. Other squads (Shopcarts, Orders, Products) never touch the
promotions database directly; they call this service's REST API.

The service is a Flask application backed by PostgreSQL; the REST API is built
with [Flask-RESTX](https://flask-restx.readthedocs.io/). It is developed with
Test Driven Development: every endpoint has unit tests for its happy and sad
paths, and the suite must keep at least 95% code coverage.

## Contents

- [Promotions Service](#promotions-service)
  - [Contents](#contents)
  - [What the service does](#what-the-service-does)
  - [Data model](#data-model)
  - [API reference](#api-reference)
    - [`GET /`](#get-)
    - [`GET /api/promotions`](#get-apipromotions)
      - [Query parameters](#query-parameters)
    - [`GET /api/promotions/{promotion_id}`](#get-apipromotionspromotion_id)
    - [`POST /api/promotions`](#post-apipromotions)
    - [`PUT /api/promotions/{promotion_id}`](#put-apipromotionspromotion_id)
    - [`DELETE /api/promotions/{promotion_id}`](#delete-apipromotionspromotion_id)
    - [Error responses](#error-responses)
  - [Running the service](#running-the-service)
    - [Prerequisites](#prerequisites)
    - [Start the development container](#start-the-development-container)
    - [Start the service](#start-the-service)
  - [Testing and linting](#testing-and-linting)
  - [Admin UI and BDD tests](#admin-ui-and-bdd-tests)
  - [Configuration](#configuration)
  - [Local Kubernetes deployment](#local-kubernetes-deployment)
  - [OpenShift: PostgreSQL setup](#openshift-postgresql-setup)
  - [OpenShift: Tekton CI/CD pipeline](#openshift-tekton-cicd-pipeline)
    - [Quick start on a new cluster](#quick-start-on-a-new-cluster)
    - [Pipeline setup and parameters](#pipeline-setup-and-parameters)
    - [Start a PipelineRun manually](#start-a-pipelinerun-manually)
    - [Clone, lint and unit tests](#clone-lint-and-unit-tests)
  - [OpenShift: deploy step](#openshift-deploy-step)
    - [Build and push the pipeline image](#build-and-push-the-pipeline-image)
    - [BDD acceptance tests](#bdd-acceptance-tests)
  - [OpenShift: GitHub webhook and automatic execution](#openshift-github-webhook-and-automatic-execution)
    - [Install the event resources](#install-the-event-resources)
    - [Configure the GitHub webhook](#configure-the-github-webhook)
    - [Pipeline workspaces](#pipeline-workspaces)
    - [Verify and troubleshoot](#verify-and-troubleshoot)
    - [Developer Sandbox idling (503 from the Routes)](#developer-sandbox-idling-503-from-the-routes)
  - [Project layout](#project-layout)
  - [Development workflow](#development-workflow)
  - [License](#license)

## What the service does

| Operation | Method and path | Success code |
|-----------|-----------------|--------------|
| Admin UI page | `GET /` | 200 (HTML) |
| List all promotions | `GET /api/promotions` | 200 |
| Read one promotion | `GET /api/promotions/{promotion_id}` | 200 |
| Create a promotion | `POST /api/promotions` | 201 + `Location` header |
| Update a promotion | `PUT /api/promotions/{promotion_id}` | 200 |
| Delete a promotion | `DELETE /api/promotions/{promotion_id}` | 204 |
| Cancel a promotion | `PUT /api/promotions/{promotion_id}/cancel` | 200 |
| Activate a promotion | `PUT /api/promotions/{promotion_id}/activate` | 200 |
| Deactivate a promotion | `PUT /api/promotions/{promotion_id}/deactivate` | 200 |
| API docs (Swagger UI) | `GET /apidocs` | 200 (HTML) |

Every API response, including every error, is JSON. The only HTML pages are the
admin UI at `/` and the API docs at `/apidocs`.

## Data model

A promotion is a single row in the `promotions` table. There is no child table:
a promotion has no line items, so there is no sub-resource under
`/api/promotions/{promotion_id}`.

```mermaid
erDiagram
    PROMOTIONS {
        int promotion_id PK "client supplied, unique"
        int product_id "NOT NULL, id of the product in the Products service"
        varchar(150) promotion_description "NOT NULL, kind of deal"
        varchar(150) campaign "NOT NULL, marketing campaign the deal belongs to"
        date start_date "NOT NULL, first valid day"
        date end_date "NOT NULL, last valid day"
        varchar(20) status "NOT NULL, default active"
        numeric final_price "NUMERIC(10,2) NOT NULL, price after the promotion"
        timestamp created_at "NOT NULL, set by the server"
    }
```

| Field | Type | Required on create | Description |
|-------|------|--------------------|-------------|
| `promotion_id` | integer | yes | Primary key. Supplied by the client and must be unique; it is the `{promotion_id}` used in URLs. |
| `product_id` | integer | yes | The product the deal applies to. This is the product's id in the Products service. It is stored as a plain integer with no foreign key, because the Products table lives in another squad's database. |
| `promotion_description` | string (≤150) | yes | The kind of deal, e.g. `discount`, `2x1`, `free shipping`, `bundle deal`, `cashback`. |
| `campaign` | string (≤150) | yes | The campaign the deal belongs to, e.g. `flash sale`, `black friday`, `summer sale`. |
| `start_date` | date `YYYY-MM-DD` | yes | First day the promotion is valid (inclusive). |
| `end_date` | date `YYYY-MM-DD` | yes | Last day the promotion is valid (inclusive). |
| `status` | string (≤20) | yes | Lifecycle state. Conventional values: `scheduled`, `active`, `inactive`, `expired`, `cancelled`. |
| `final_price` | number (2 decimals) | yes | The product's price while the promotion applies. Stored as an exact decimal, never a float. |
| `created_at` | datetime (ISO 8601) | no | Set by the server when the row is created. Ignored if a client sends it. |

## API reference

All examples assume the service is running locally on port 8080
(see [Running the service](#running-the-service)). Request bodies must be sent
with `Content-Type: application/json`.

Every promotion endpoint is under the `/api` prefix. The admin UI (`/`) and the
health check (`/health`) are not. Interactive Swagger docs are served at
<http://localhost:8080/apidocs>, and the OpenAPI specification they are built
from at `/api/swagger.json`.

### `GET /`

Serves the admin UI page (HTML). See [Admin UI and BDD tests](#admin-ui-and-bdd-tests).

### `GET /api/promotions`

Returns every promotion as a JSON array. An empty database returns `[]`.

```bash
curl -i http://localhost:8080/api/promotions
```

```json
[
  {
    "promotion_id": 1,
    "product_id": 42,
    "promotion_description": "discount",
    "campaign": "flash sale",
    "start_date": "2026-11-01",
    "end_date": "2026-11-10",
    "status": "active",
    "final_price": 9.99,
    "created_at": "2026-10-16T14:05:31.204512"
  }
]
```

#### Query parameters

The list can be filtered with a query string. When more than one filter is
given, a promotion must match all of them.

| Parameter | Type | Match | Example |
|-----------|------|-------|---------|
| `product_id` | integer | exact | `GET /api/promotions?product_id=42` |
| `status` | string | exact, case-sensitive | `GET /api/promotions?status=active` |
| `campaign` | string | exact, case-sensitive | `GET /api/promotions?campaign=black%20friday` |

```bash
curl -i "http://localhost:8080/api/promotions?product_id=42&status=active"
```

| Result | Code |
|--------|------|
| Matching promotions, or `[]` when nothing matches (including an unknown `status` or `campaign` value) | `200 OK` |
| `product_id` is not an integer | `400 Bad Request` |

Parameters the service does not know are ignored.

### `GET /api/promotions/{promotion_id}`

Returns one promotion by its `promotion_id`. Cancelled or expired promotions
are still returned, with their status.

```bash
curl -i http://localhost:8080/api/promotions/1
```

| Result | Code |
|--------|------|
| Promotion found | `200 OK` with the promotion as JSON |
| `promotion_id` is `0` | `400 Bad Request` |
| No promotion with that id, or the id is not a positive integer | `404 Not Found` |

### `POST /api/promotions`

Creates a promotion from the JSON body. The response is the stored promotion
(now including `created_at`) and a `Location` header pointing at the new
resource.

```bash
curl -i -X POST http://localhost:8080/api/promotions \
  -H "Content-Type: application/json" \
  -d '{
    "promotion_id": 1,
    "product_id": 42,
    "promotion_description": "discount",
    "campaign": "flash sale",
    "start_date": "2026-11-01",
    "end_date": "2026-11-10",
    "status": "active",
    "final_price": 9.99
  }'
```

```http
HTTP/1.1 201 CREATED
Content-Type: application/json
Location: http://localhost:8080/api/promotions/1
```

| Result | Code |
|--------|------|
| Created | `201 Created` |
| Missing field, bad date, bad number, malformed JSON, or duplicate `promotion_id` | `400 Bad Request` |
| Missing or wrong `Content-Type` | `415 Unsupported Media Type` |

### `PUT /api/promotions/{promotion_id}`

Replaces an existing promotion with the JSON body (same fields as create).
Use this to change dates, the price, or to pause a deal by setting
`status` to `inactive`.

> Story [#6](https://github.com/CSCI-GA-2820-FA26-003/promotions/issues/6) — in progress in Sprint 1.

```bash
curl -i -X PUT http://localhost:8080/api/promotions/1 \
  -H "Content-Type: application/json" \
  -d '{
    "product_id": 42,
    "promotion_description": "discount",
    "campaign": "flash sale",
    "start_date": "2026-11-01",
    "end_date": "2026-11-15",
    "status": "inactive",
    "final_price": 8.99
  }'
```

| Result | Code |
|--------|------|
| Updated | `200 OK` with the updated promotion |
| No promotion with that id | `404 Not Found` |
| Invalid body, e.g. a blank text field or a field that cannot be changed (`promotion_id`, `created_at`) | `400 Bad Request` |
| Missing or wrong `Content-Type` | `415 Unsupported Media Type` |

### `DELETE /api/promotions/{promotion_id}`

Deletes a promotion. The call is idempotent: deleting an id that does not
exist still returns `204`, so a client can retry safely.

```bash
curl -i -X DELETE http://localhost:8080/api/promotions/1
```

```http
HTTP/1.1 204 NO CONTENT
```

### Error responses

The default Flask error pages are overridden so that errors are JSON too.
Every error has the same shape:

```json
{
  "status": 404,
  "error": "Not Found",
  "message": "404 Not Found: Promotion with ID [999] was not found"
}
```

| Code | When |
|------|------|
| `400 Bad Request` | The body is missing a field, has a bad date or number, is not valid JSON, or violates a database constraint (for example a duplicate `promotion_id`). |
| `404 Not Found` | No promotion has that id, or the URL does not exist. |
| `405 Method Not Allowed` | The method is not supported on that URL, e.g. `DELETE /api/promotions`. |
| `415 Unsupported Media Type` | `Content-Type` is missing or is not `application/json`. |
| `500 Internal Server Error` | Something unexpected happened on the server. |

Request bodies are checked against the API model before the service handles
them: `POST` needs every field with the right type, and `PUT` accepts any
subset of them. When that check fails, the message names each field:

```json
{
  "status": 400,
  "error": "Bad Request",
  "message": "400 Bad Request: Input payload validation failed: product_id: 'abc' is not of type 'integer'"
}
```

Quick sad-path checks you can run against a live service:

```bash
curl -i http://localhost:8080/nope                       # 404 as JSON
curl -i -X DELETE http://localhost:8080/api/promotions       # 405 as JSON
curl -i -X POST http://localhost:8080/api/promotions -d '{}' # 415, no Content-Type
curl -i -X POST http://localhost:8080/api/promotions \
  -H "Content-Type: application/json" -d '{bad'          # 400, malformed JSON
```

## Running the service

### Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Visual Studio Code](https://code.visualstudio.com/) with the
  [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension

Everything else (Python 3.12, PostgreSQL 15, the Python packages in the
`Pipfile`) is provided by the development container.

### Start the development container

```bash
git clone https://github.com/CSCI-GA-2820-FA26-003/promotions.git
cd promotions
code .
```

When VS Code asks, choose **Reopen in Container**. The container builds from
`.devcontainer/Dockerfile`, installs the `Pipfile` dependencies, and starts a
PostgreSQL sidecar (`.devcontainer/docker-compose.yml`). The `DATABASE_URI`
environment variable is already set inside the container to point at it.

### Start the service

Inside the container terminal:

```bash
honcho start
```

`honcho` reads the `Procfile` and runs `gunicorn` on port 8080. Open
<http://localhost:8080/> in a browser; you should see the
[admin UI](#admin-ui-and-bdd-tests). Stop it with `Ctrl+C`.

To wipe and recreate the database tables:

```bash
flask db-create
```

## Testing and linting

Tests live in the `tests/` folder and use the standard `unittest` style with
`pytest` as the runner. `tests/test_models.py` tests the model and
`tests/test_routes.py` tests the REST API; they are kept separate on purpose.
`tests/test_restx_api.py` tests what Flask-RESTX adds: the `/api` prefix, payload
validation, the error format and the API docs.
`tests/factories.py` builds realistic fake promotions with
[factory_boy](https://factoryboy.readthedocs.io/).

```bash
make test     # run the whole suite with coverage; fails below 95%
make lint     # flake8 + pylint; the target is a 10.00/10 rating
```

Run a single file or test while developing:

```bash
pytest tests/test_routes.py
pytest tests/test_routes.py -k test_create_promotion
```

The tests create the tables themselves on the database named in
`DATABASE_URI` and clear the `promotions` table before every test, so each
test starts from an empty table.

## Admin UI and BDD tests

The root URL (`/`) serves the admin UI, a single page (`service/static/index.html`)
that calls the REST API. It has a field for every promotion attribute and Retrieve,
Delete, Search, Clear, Create, Update and Cancel buttons. Results and errors appear
in the **Status** line at the top.

BDD tests use [Behave](https://behave.readthedocs.io/) and Selenium to drive the UI
in a headless browser. The Gherkin scenarios are in `features/promotions.feature`.
Chrome and Selenium come with the dev container image, so rebuild the container after
pulling changes to `.devcontainer/Dockerfile`.

The service must be running while the tests run, so use two terminals:

```bash
honcho start     # terminal 1: the service on port 8080
behave           # terminal 2: all scenarios
```

Each scenario first deletes all promotions and loads a known set through the API, so
run it only against a development database. Set `BASE_URL` to test another deployment.

Fields are found by the id `promotion_<label>` (for example `promotion_campaign`) and
buttons by `<label>-btn`, so new fields or buttons only need a matching id in `index.html`.

## Configuration

| Variable | Default | Purpose |
|----------|---------|---------|
| `DATABASE_URI` | `postgresql+psycopg://postgres:postgres@localhost:5432/postgres` | SQLAlchemy connection string. The dev container sets it to the PostgreSQL sidecar. |
| `PORT` | `8080` | Port `gunicorn` binds to (`Procfile`). |
| `FLASK_APP` | `wsgi:app` | Entry point for the `flask` CLI (set in `.flaskenv`). |
| `SECRET_KEY` | `sup3r-s3cr3t` | Flask session secret. Override outside development. |

Logging is configured in `service/common/log_handlers.py` at the level set by
`LOGGING_LEVEL` in `service/config.py` (`INFO`). Every request, every model
action and every error is logged, which is what you will want when debugging
a cloud deployment later.

Copy `dot-env-example` to `.env` to set these locally; `.env` is git-ignored.

## Local Kubernetes deployment

Prerequisites: a running Docker engine, `make`, k3d 5.x and `kubectl`.
The course Dev Container installs these tools. On macOS, Docker Desktop plus
`brew install k3d kubectl` can also be used. Ports 8080 and 5001 must be free;
stop `honcho start` before deploying on the same machine.

Run from the repository root:

```bash
make cluster
make build
make push
make deploy
```

This creates the `nyu-devops` k3d/K3S cluster, with Traefik Ingress and the
default `local-path` storage provisioner. The local registry is published on
`127.0.0.1:5001`; the application image is `localhost:5001/promotions:1.0`.
`config/registries.yaml` maps this image address to the registry container
inside the cluster. No host-file edits are required for this registry.
The registry is an HTTP registry for local development, bound to loopback.

All resources live in the `promotions` namespace. `make deploy` explicitly uses
context `k3d-nyu-devops`, applies the database manifests, waits for PostgreSQL,
then deploys the service and waits for the application rollout. The existing
Docker Compose database used for unit tests is separate from this database.
Deployment restarts the application Pods so a rebuilt image using the same tag
is pulled again. Database connections are checked before reuse so requests can
recover after the PostgreSQL Pod is replaced.

- `Dockerfile`: locked runtime dependencies, Python 3.12, Gunicorn on port 8080,
  non-root user 1001; test tools and tests are not included in the final image.
- `k8s/postgres/`: headless Service, credentials Secret and PostgreSQL 16
  StatefulSet. The database is named `promotions`; its data uses a 1 GiB PVC.
- `k8s/deployment.yaml`: one application replica, an init container that waits
  for PostgreSQL, resource limits, and startup/readiness/liveness probes.
  One replica and one Gunicorn worker keep initial schema creation serialized
  with the current application factory.
- `k8s/service.yaml` and `k8s/ingress.yaml`: route external port 8080 through
  Traefik to the application. PostgreSQL has no host port or Ingress.

The Secret manifest contains disposable local development credentials only.
Use separate, externally supplied credentials when adapting these manifests
for a shared or remote deployment.

Verify the running deployment:

```bash
kubectl --context k3d-nyu-devops -n promotions get pods,svc,ingress,pvc
curl -i http://localhost:8080/health
curl -i http://localhost:8080/
curl -i http://localhost:8080/api/promotions
```

`GET /health` returns HTTP 200 and `{"status":"OK"}`. The other endpoints retain
their documented behavior. POST a promotion using the JSON example above, then
retrieve it through the Ingress. To verify persistence, restart the database Pod:

```bash
kubectl --context k3d-nyu-devops -n promotions delete pod postgres-0
kubectl --context k3d-nyu-devops -n promotions rollout status statefulset/postgres --timeout=180s
```

Retrieve the same promotion again: the StatefulSet reuses `data-postgres-0`,
so the record is retained. This tests Pod replacement, not deletion of the PVC
or the entire cluster.

For a new image version, use the same override for build, push and deployment:

```bash
make build IMAGE_TAG=1.1
make push IMAGE_TAG=1.1
make deploy IMAGE_TAG=1.1
```

To diagnose rollout failures, inspect Pod events and application logs:

```bash
kubectl --context k3d-nyu-devops -n promotions describe pods
kubectl --context k3d-nyu-devops -n promotions logs deployment/promotions
```

`make cluster-rm` removes this cluster and its local database storage. It leaves
the local registry available for the next cluster; remove that separately with
`k3d registry delete cluster-registry` when it is no longer needed.

## OpenShift: PostgreSQL setup

The deployed Promotions API needs PostgreSQL in the same OpenShift project.
This is a one-time setup per project, done before the pipeline first deploys
the application. The manifests are in `.tekton/postgres/`:

- `statefulset.yaml`: PostgreSQL 16 using the `quay.io/sclorg/postgresql-16-c9s`
  image, which runs under OpenShift's random user IDs. Its data is kept on a
  1 GiB PersistentVolumeClaim (`data-postgres-0`).
- `service.yaml`: a Service named `postgres`, so the application connects to
  the database at `postgres:5432`.

The credentials are not committed. Create them as a Secret in the cluster.
Use any database user name except `postgres`, which the image reserves:

```bash
oc project <your-project>
oc create secret generic postgres-credentials \
  --from-literal=POSTGRES_USER=promotions \
  --from-literal=POSTGRES_PASSWORD="$(openssl rand -hex 16)" \
  --from-literal=POSTGRES_DB=promotions
```

The application reads the same `postgres-credentials` Secret, so the key names
must stay as shown. Then apply the manifests and wait for the database:

```bash
oc apply -f .tekton/postgres/
oc rollout status statefulset/postgres --timeout=240s
oc get pods,pvc,svc -l app=postgres
```

`postgres-0` should show `1/1 Running`, and `data-postgres-0` should be
`Bound`. Deleting the Pod keeps the data, because the StatefulSet reattaches
the same PVC. Deleting the PVC deletes the data.

## OpenShift: Tekton CI/CD pipeline

The `promotions-pipeline` in `.tekton/pipeline.yaml` automates integration,
image creation, deployment and acceptance testing. GitHub pushes to `master`
start the pipeline through Tekton Triggers. The same pipeline can also be
started manually using the Tekton CLI.

```mermaid
flowchart TD
    A[GitHub push] --> B[HTTPS webhook Route]
    B --> C[EventListener]
    C --> D{Push to master?}
    D -->|No| E[Ignore event]
    D -->|Yes| F[TriggerBinding and TriggerTemplate]
    F --> G[PipelineRun with dedicated PVC]
    M[Manual PipelineRun] --> H[Clone]
    G --> H
    H --> I[Lint]
    H --> J[Unit tests]
    I --> K[Build and push image]
    J --> K
    K --> L[Deploy by image digest]
    L --> N[BDD tests against deployed URL]
```

### Quick start on a new cluster

Run these in order, from the repo root, in a **development** project (the BDD stage clears and seeds data).

1. Log in and select your project:
   ```bash
   oc login --token=<token> --server=<server>
   oc project <your-project>
   ```
2. Deploy PostgreSQL and create the `postgres-credentials` Secret (see [OpenShift: PostgreSQL setup](#openshift-postgresql-setup); the deploy task fails without that Secret).
3. Create the workspace PVC:
   ```bash
   oc apply -f .tekton/workspace.yaml
   ```
4. Install the Tasks and the Pipeline:
   ```bash
   oc apply -f .tekton/tasks.yaml -f .tekton/pipeline.yaml
   ```
5. Install the Triggers and the EventListener Route:
   ```bash
   oc apply -f .tekton/events/
   ```
6. Start a run manually: see [Start a PipelineRun manually](#start-a-pipelinerun-manually).
7. Optional: add the GitHub webhook: see [OpenShift: GitHub webhook and automatic execution](#openshift-github-webhook-and-automatic-execution).

### Pipeline setup and parameters

Prerequisites: access to an OpenShift project with OpenShift Pipelines and
Tekton Triggers installed, the `oc` CLI, the `tkn` CLI for manual runs, a
provisionable default StorageClass, and the PostgreSQL setup described above.
The existing `pipeline` ServiceAccount needs permission to create PipelineRuns,
run the configured Tasks, push images to the target registry and deploy the
application in the project. Consult the administrator if permissions are missing.

```bash
oc project <your-project>
oc apply -f .tekton/tasks.yaml -f .tekton/pipeline.yaml
oc get pipeline promotions-pipeline
```

| Parameter | Default | Purpose |
|-----------|---------|---------|
| `GIT_REPO` | Required | Git repository URL |
| `GIT_REF` | `master` | Git branch or commit SHA to clone |
| `IMAGE_NAME` | Internal registry, current project, `promotions:latest` | Image to build and push |

### Start a PipelineRun manually

Create the workspace PVC and start a run by hand. Use this to check the pipeline before the webhook is set up.

```bash
oc apply -f .tekton/workspace.yaml
tkn pipeline start promotions-pipeline \
  --serviceaccount pipeline \
  --param GIT_REPO=https://github.com/CSCI-GA-2820-FA26-003/promotions.git \
  --param GIT_REF=master \
  --workspace name=pipeline-workspace,claimName=pipeline-pvc \
  --showlog
```

Use the PVC name from `.tekton/workspace.yaml`, or a separate disposable source
PVC if another PipelineRun is using it.

### Clone, lint and unit tests

- `clone`: resolves the installed `git-clone` Task in `openshift-pipelines`
  through the cluster resolver. It passes `GIT_REPO` as `URL` and `GIT_REF`
  as `REVISION`, with `DELETE_EXISTING=true`, and writes the checkout to
  `pipeline-workspace`.
- `lint`: a custom Task in `.tekton/tasks.yaml` that installs `make` and the
  locked development dependencies with Pipenv in a Python 3.12 container,
  then runs `make lint`.
- `tests`: invokes the custom `unit-tests` Task, using the same dependency
  setup and a temporary `postgres:16-alpine` sidecar. It connects to
  `localhost:5432/testdb`, waits for the database port and runs `make test`
  (the project's coverage threshold is 95%). The sidecar is separate from
  the deployed application's database.

Lint and unit tests run in parallel after cloning. Both must succeed before
Buildah builds and pushes the image.

## OpenShift: deploy step

The `deploy` Task in `.tekton/tasks.yaml` deploys the API with the manifests in
`.tekton/deploy/`:

- `deployment.yaml`: the API, reading the `postgres-credentials` Secret. The
  Task replaces `PROMOTIONS_IMAGE` with the image reference supplied by the
  pipeline, including the digest returned by Buildah.
- `service.yaml` and `route.yaml`: expose the API over HTTPS through an
  OpenShift Route.

The Task applies the manifests, waits for the rollout (`ROLLOUT_TIMEOUT`,
default `300s`), checks `GET /health` through the Route and returns the Route
URL as its `url` result. If the pods do not become ready, the Task prints their
events and logs and fails, so the PipelineRun fails. A failed rollout does not automatically roll back the Deployment spec, but the previous pods keep serving traffic until the new ones are ready.

`IMAGE_NAME` defaults to `promotions:latest` in this project's internal
registry. PostgreSQL must be set up first (see above). To load the Tasks and
the Pipeline into a project:

```bash
oc apply -f .tekton/tasks.yaml -f .tekton/pipeline.yaml
```

### Build and push the pipeline image

The pipeline runs `clone -> (lint, tests) -> build -> deploy -> bdd-tests`. `build` uses
OpenShift Pipelines' installed `buildah` Task through the same cluster resolver
as `git-clone`, reading the repository root Dockerfile from `pipeline-workspace`.
No custom build Task is duplicated in `.tekton/tasks.yaml`. A failed lint, test,
build or push stops downstream deployment; errors are not ignored. The deploy
Task receives `IMAGE_NAME@IMAGE_DIGEST`, using Buildah's `IMAGE_DIGEST` result so
it deploys the image actually pushed by this run, even when the tag is reused.

Before the first run, verify the cluster's Buildah Task contract:

```bash
oc get task buildah -n openshift-pipelines -o yaml
```

It must accept `IMAGE`, `DOCKERFILE`, `CONTEXT`, `TLS_VERIFY`, expose the `source`
workspace and return `IMAGE_DIGEST`. Keep TLS verification enabled. For the
OpenShift internal registry, run in the application's project with the existing
`pipeline` ServiceAccount (also used by our TriggerTemplate). That account must
already have registry push permission in the target project and be permitted
to run the installed Buildah Task under the cluster's security policy. Check
with the project/cluster administrator if either is missing; do not change SCCs
or grant broad permissions just to bypass a failed build. Registry credentials
belong to the ServiceAccount's registry Secrets, never to these YAML files.
External registries additionally require a trusted CA and appropriate registry
credentials for that account.

Example manual verification with the Tekton CLI (after PostgreSQL setup).
Use a development project because the final BDD stage modifies application data.
Start a run as described in [Start a PipelineRun manually](#start-a-pipelinerun-manually).

After a successful run, inspect the
build TaskRun's `IMAGE_DIGEST` and confirm `oc get deployment promotions
-o jsonpath='{.spec.template.spec.containers[0].image}'` includes that digest.
For a negative test, use a disposable Git branch with an invalid Dockerfile:
the build TaskRun must fail and the deploy task must be skipped. Do not alter
master for this test. Also verify that a lint/test failure skips build and deploy.


After a run, check the application:

```bash
oc get pods,svc,route -l app=promotions
curl -i "https://$(oc get route promotions -o jsonpath='{.spec.host}')/health"
```

### BDD acceptance tests

After `deploy` succeeds, `bdd-tests` runs the custom Task of the same name
from `.tekton/tasks.yaml`. It uses `rofrano/pipeline-selenium:sp26`, installs
locked development dependencies with Pipenv and executes `behave` from the
cloned source. The pipeline passes `$(tasks.deploy.results.url)` as `BASE_URL`,
so the tests exercise the deployed application through its HTTPS Route rather
than localhost. A failed BDD test fails the PipelineRun; it does not automatically
roll back the deployed application.

**Use a development/test project:** the BDD scenarios clear and seed promotion
records through the API. Do not run them against production data.

## OpenShift: GitHub webhook and automatic execution

The manifests in `.tekton/events/` automate PipelineRun creation when GitHub
sends a push event:

| File | Purpose |
|------|---------|
| `event_listener.yaml` | Creates `cd-listener` using the `pipeline` ServiceAccount and references `cd-trigger`. Tekton creates the `el-cd-listener` Service. |
| `trigger.yaml` | Defines `cd-trigger`; a CEL interceptor accepts only `X-GitHub-Event: push` and `body.ref == 'refs/heads/master'`. |
| `trigger_binding.yaml` | Extracts `body.repository.html_url`, `body.repository.name` and `body.after` (the pushed commit SHA). |
| `trigger_template.yaml` | Creates a PipelineRun for `promotions-pipeline`, passes `GIT_REPO` and `GIT_REF`, and provisions a dedicated workspace PVC. The pipeline's default `IMAGE_NAME` is used. |
| `route.yaml` | Exposes `el-cd-listener` through the `http-listener` Service port using edge TLS termination and redirects HTTP to HTTPS. |

### Install the event resources

After setting up PostgreSQL and applying the Tasks and Pipeline:

```bash
oc apply -f .tekton/events/
oc get eventlisteners.triggers.tekton.dev cd-listener
oc describe eventlisteners.triggers.tekton.dev cd-listener
oc get svc el-cd-listener
oc get route el-cd-listener
```

The EventListener should report `Ready=True`. The Route should show
`edge/Redirect`. If the Route is not admitted yet, check its status after
Tekton creates the Service.

### Configure the GitHub webhook

Retrieve the project-specific HTTPS webhook URL:

```bash
oc get route el-cd-listener -o jsonpath='https://{.spec.host}{"\n"}'
```

In the GitHub repository, open **Settings → Webhooks → Add webhook**:

1. Set **Payload URL** to the HTTPS URL returned above (not the application Route).
2. Set **Content type** to `application/json`.
3. Select **Just the push event**, enable **Active**, and save.

A push to `master` (including a merged pull request) starts a PipelineRun named
`promotions-pipeline-<repository-name>-<suffix>`. Pushes to other branches and
non-push events are filtered out. The commit SHA from `body.after` ensures the
run checks out the revision delivered by the webhook.

The supplied Trigger only filters event type and branch; it does not validate
GitHub webhook signatures. HTTPS protects transport but does not authenticate
senders. Before exposing this endpoint outside the course sandbox, configure
webhook signature verification and appropriate access controls. Never commit
webhook secrets.

### Pipeline workspaces

All six pipeline stages use `pipeline-workspace` for the source checkout.
Triggered runs use a `volumeClaimTemplate` in `trigger_template.yaml` with
`ReadWriteOnce` access and a 1 GiB storage request. Each triggered PipelineRun
gets its own PVC using the cluster's default StorageClass, preventing concurrent
runs from overwriting the same checkout.

Manual runs can use the static `pipeline-pvc` defined in `.tekton/workspace.yaml`
(also 1 GiB, `ReadWriteOnce`). Do not reuse that PVC concurrently. Workspace
isolation does not isolate the deployed application, image tag or database:
avoid concurrent deployments and BDD tests against the same development project.

### Verify and troubleshoot

After merging a pull request into `master`, check the GitHub webhook's
**Recent deliveries** and inspect the PipelineRun:

```bash
oc get pipelineruns
oc get taskruns
oc get pvc
tkn pipelinerun logs <pipelinerun-name> -f
oc describe pipelinerun <pipelinerun-name>
```

Verify that all six stages succeed and that `GIT_REF` matches the pushed commit.
A push to a feature branch should not create a PipelineRun. An HTTP 202 webhook
response alone does not prove that the event passed the CEL filter or that the
pipeline succeeded.

For a missing PipelineRun, check the EventListener and its logs:

```bash
oc logs deployment/el-cd-listener
oc get triggers.triggers.tekton.dev cd-trigger
oc get triggerbindings.triggers.tekton.dev cd-binding
oc get triggertemplates.triggers.tekton.dev cd-template
```

For a Pending run, inspect its Pods and PVC events (`oc get pods,pvc` and
`oc describe pvc <claim-name>`). For failed Tasks, inspect the PipelineRun logs;
for deployment failures, also check `oc describe deployment promotions` and
`oc logs deployment/promotions`. The OpenShift web console under **Pipelines**
provides the same run status and task logs.

### Developer Sandbox idling (503 from the Routes)

After about 12 hours of inactivity the sandbox scales workloads to zero: the Routes return 503 and `oc get pods` shows no pods. Wake PostgreSQL first, then the app and the listener:

```bash
oc scale statefulset/postgres --replicas=1
oc scale deploy/promotions deploy/el-cd-listener --replicas=1
```

The `promotions` pod may restart once or twice while it waits for the database.

## Project layout

```text
.devcontainer/          - VS Code Dev Container: Dockerfile + docker-compose with PostgreSQL
.github/ISSUE_TEMPLATE/ - User Story and Bug Report issue templates
.tekton/                - Tekton pipeline, tasks and triggers (events/), plus OpenShift manifests for PostgreSQL (postgres/) and the API (deploy/)
Dockerfile              - non-root production application image
k8s/                    - local Kubernetes application and PostgreSQL manifests
Makefile                - make test / make lint / make run
Pipfile, Pipfile.lock   - Python dependencies (pipenv)
Procfile                - honcho/gunicorn process definition
setup.cfg               - pytest, coverage, pylint, flake8 and black settings
wsgi.py                 - WSGI entry point that calls create_app()

service/                - the Flask application package
├── __init__.py         - create_app(): config, database, Flask-RESTX Api, routes, error handlers, logging
├── config.py           - configuration read from environment variables
├── models.py           - Promotions SQLAlchemy model and DataValidationError
├── routes.py           - Flask-RESTX models and resources for /api, plus / and /health
└── common/
    ├── cli_commands.py - `flask db-create`
    ├── error_handlers.py - one JSON format for every error, from Flask and Flask-RESTX
    ├── log_handlers.py - logging setup
    └── status.py       - HTTP status code constants

tests/                  - unit tests (pytest + unittest)
├── factories.py        - PromotionsFactory for fake test data
├── test_cli_commands.py- tests for the CLI command
├── test_models.py      - tests for the model
├── test_restx_api.py   - tests for the /api prefix, validation, error format and docs
└── test_routes.py      - tests for the REST API
```

## Development workflow

The squad works in two-week sprints tracked on a ZenHub Kanban board.

1. Take the top story from the Sprint Backlog, assign it to yourself and move it to **In Progress**.
2. Create a feature branch from `master`. Never commit to `master` directly.
3. Write the failing test first, then the code that makes it pass (`make test`), then `make lint`.
4. Push the branch and open a Pull Request. Connect the story to the PR with ZenHub's **Connect with an Issue** so it moves to **Review/QA**.
5. Ask a squad member to review in Slack. Do not approve or merge your own PR.
6. After the merge, delete the branch and move the story to **Done**. It is closed by the Product Owner after the Sprint Review.

## License

Copyright (c) 2016, 2025 [John Rofrano](https://www.linkedin.com/in/JohnRofrano/). All rights reserved.

Licensed under the Apache License. See [LICENSE](LICENSE)

This repository is part of the New York University (NYU) masters class: **CSCI-GA.2820-001 DevOps and Agile Methodologies** created and taught by [John Rofrano](https://cs.nyu.edu/~rofrano/), Adjunct Instructor, NYU Courant Institute, Graduate Division, Computer Science, and NYU Stern School of Business.


### Service logging

Set `LOGGING_LEVEL=DEBUG` (or INFO, WARNING, ERROR) in the process environment
or `.env` before startup; the default is INFO. Logs include timestamp, level
and module. Startup and database initialization, request method/path/promotion
ID, committed model actions and cancellation are logged at INFO. Error handlers
log failure reasons at ERROR. DEBUG also logs endpoint dispatch. The common
request hook covers every endpoint, including routes later moved under `/api`.
Gunicorn handlers are reused; standalone processes receive a stderr handler.
Request bodies and query strings are not logged, and database connection URIs
are redacted from formatted output. No database credentials are needed to
inspect logs: use the app console or `kubectl logs deployment/promotions`.
### Activate or deactivate through the admin UI

Retrieve a promotion by ID, then click **Activate** or **Deactivate**. The
returned status is displayed immediately and persists when retrieved again.
These actions use `PUT /api/promotions/{id}/activate` and
`PUT /api/promotions/{id}/deactivate` with no request body; they do not save other
form edits. Repeating an action is safe. Unknown IDs return JSON 404; cancelled
promotions return JSON 409 and remain cancelled. Existing cancellation behavior
is unchanged. Run `behave` for the UI acceptance scenarios.
