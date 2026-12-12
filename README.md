# 🛒 Shopping List

[![Test](https://github.com/steled/shopping-list/actions/workflows/test.yaml/badge.svg)](https://github.com/steled/shopping-list/actions/workflows/test.yaml)
[![Latest Tag](https://img.shields.io/github/v/tag/steled/shopping-list?label=release)](https://github.com/steled/shopping-list/tags)
[![Go Version](https://img.shields.io/badge/go-1.22-00ADD8?logo=go)](https://go.dev/)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue)](LICENSE)

A lightweight, self-hosted shopping list web application built with Go and SQLite.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Local Development](#local-development)
- [Environment Variables](#environment-variables)
- [Docker](#docker)
- [Kubernetes (Helm)](#kubernetes-helm)
- [API Reference](#api-reference)
- [CI/CD](#cicd)
- [Versioning](#versioning)
- [License](#license)

## Features

- **Single-user authentication** — bcrypt password hashing, HMAC-signed session cookies
- **Shopping list management** — add, edit, delete and check off items with quantities
- **Categories ("Abteilungen")** — group items into user-defined departments (e.g. supermarket sections), drag items between categories or reorder whole categories; uncategorized items land in an auto-hiding "Ohne Kategorie" section; the folder-minus button on an item moves it there and shows a toast with "Rückgängig" to put it back in its old spot
- **Weekend recipes ("Wochenenden")** — maintain recipes with ingredients (quantity, optional amount, department, "Grundvorrat" flag for pantry staples); every Saturday and Sunday gets a random dish, with no dish repeating within a month while unused ones are available and repeats spaced as far apart as possible otherwise. The plan is stored once generated; single days can be re-rolled or picked manually
- **Ingredients to shopping list** — put a day's or a whole weekend's ingredients on the list in one tap ("Alles übernehmen", skipping pantry staples) or tick off what's at home first ("Auswählen…"); equal ingredients — also ones already on the list — are merged into one entry (larger quantity wins), items show which dish they are for, and changing a dish afterwards offers to take its ingredients off the list again
- **Drag & drop reordering** — reorder items and categories via SortableJS (bundled, no CDN)
- **Filter view** — hide already-checked items with one click
- **Dark mode** — automatic via `prefers-color-scheme`, toggle persisted in `localStorage`
- **Accessible UI** — WCAG-compliant touch targets (≥ 44 px), visible `focus-visible` indicators on all interactive elements, sufficient contrast ratios in both themes
- **Zero dependencies at runtime** — single static binary with embedded templates and assets
- **SQLite persistence** — no external database required
- **Security hardened** — strict CSP (`default-src 'self'`), `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, enforced `Secure` cookie flag behind reverse proxies

## Tech Stack

| Layer      | Technology                                |
|------------|-------------------------------------------|
| Backend    | Go 1.22, `net/http` stdlib                |
| Database   | SQLite via `modernc.org/sqlite` (pure Go, CGO-free) |
| Frontend   | Vanilla JS + CSS, [SortableJS](https://sortablejs.github.io/Sortable/) (bundled in `static/`) |
| Container  | Multi-stage Docker build (~15 MB image)   |
| Deployment | Kubernetes Helm chart (Gateway API or Ingress) |

## Local Development

**Prerequisites:** Go 1.22+

```bash
# Clone
git clone https://github.com/steled/shopping-list.git
cd shopping-list

# Install dependencies
go mod download

# Run (password and session secret are required)
APP_PASSWORD=secret APP_SESSION_SECRET=$(openssl rand -hex 32) go run .
```

The app listens on `http://localhost:8080`. Log in with username `admin` and the password you set.

### Running tests

```bash
go test ./...
```

## Environment Variables

| Variable              | Default             | Description                                              |
|-----------------------|---------------------|----------------------------------------------------------|
| `APP_USERNAME`        | `admin`             | Login username                                           |
| `APP_PASSWORD`        | *(required)*        | Login password: either a plaintext password (hashed with bcrypt at startup) or a pre-computed bcrypt hash, e.g. from `htpasswd -bnBC 12 "" '<password>'` (used as-is, so the plaintext never has to be stored at rest) |
| `APP_SESSION_SECRET`  | *(required)*        | HMAC secret for session cookies (**min. 32 characters** — use `openssl rand -hex 32`) |
| `APP_SECURE_COOKIES`  | `false`             | Set to `true` when running behind a TLS-terminating reverse proxy (Ingress/Gateway) to enforce the `Secure` flag on session cookies. Defaults to `true` in the Helm chart. |
| `DATABASE_PATH`       | `/data/shopping.db` | Path to the SQLite database file                        |
| `APP_ADDR`            | `:8080`             | HTTP listen address                                      |

## Docker

```bash
# Build
docker build -f docker/Dockerfile -t shopping-list .

# Run
docker run -p 8080:8080 \
  -e APP_PASSWORD=secret \
  -e APP_SESSION_SECRET=$(openssl rand -hex 32) \
  -v shopping-data:/data \
  shopping-list
```

Or pull the pre-built image from GHCR:

```bash
docker pull ghcr.io/steled/shopping-list:latest
```

## Kubernetes (Helm)

```bash
helm install shopping-list oci://ghcr.io/steled/charts/shopping-list \
  --version 0.7.5 \
  --set auth.password=secret \
  --set auth.sessionSecret=$(openssl rand -hex 32) \
  --set networking.gateway.hostname=shopping-list.example.com
```

Or using an existing Secret:

```bash
# Create secret first
kubectl create secret generic shopping-list \
  --from-literal=username=admin \
  --from-literal=password=secret \
  --from-literal=session-secret=$(openssl rand -hex 32)

helm install shopping-list oci://ghcr.io/steled/charts/shopping-list \
  --version 0.7.5 \
  --set auth.existingSecret=shopping-list \
  --set networking.gateway.hostname=shopping-list.example.com
```

### Networking

The chart supports two networking modes, configured via `networking.type`:

**Gateway API (default)**

```yaml
networking:
  type: gateway
  gateway:
    hostname: shopping-list.example.com
    parentRefs:
      - name: api-gateway
        namespace: nginx-gateway
```

**Ingress**

```yaml
networking:
  type: ingress
  ingress:
    className: nginx
    hostname: shopping-list.example.com
```

## API Reference

All API endpoints require an authenticated session (cookie set at login).

| Method   | Path                    | Description              |
|----------|-------------------------|--------------------------|
| `GET`    | `/api/items`            | List all items           |
| `POST`   | `/api/items`            | Create item `{name, quantity[, after_id, category_id]}` |
| `PUT`    | `/api/items/{id}`       | Update item `{name, quantity, checked, category_id}` |
| `DELETE` | `/api/items/{id}`       | Delete item              |
| `PATCH`  | `/api/items/reorder`    | Reorder items within a category `{category_id, ids: []}` — also used to move an item into `category_id` |
| `GET`    | `/api/categories`       | List all categories      |
| `POST`   | `/api/categories`       | Create category `{name}` |
| `PUT`    | `/api/categories/{id}`  | Rename category `{name}` |
| `DELETE` | `/api/categories/{id}`  | Delete category (items become uncategorized, not deleted) |
| `PATCH`  | `/api/categories/reorder` | Reorder categories `{ids: []}` |
| `GET`    | `/api/recipes`          | List all recipes with their ingredients |
| `POST`   | `/api/recipes`          | Create recipe `{name}` |
| `PUT`    | `/api/recipes/{id}`     | Replace recipe `{name, active, ingredients: [{name, quantity, amount, category_id, pantry}]}` |
| `DELETE` | `/api/recipes/{id}`     | Delete recipe (planned days get a new dish, list items stay) |
| `GET`    | `/api/plan?month=YYYY-MM` | Weekend plan of a month (default: current); fills upcoming days without a dish |
| `POST`   | `/api/plan/reroll`      | Re-roll all upcoming days of a month whose ingredients aren't on the list `{month}` |
| `PUT`    | `/api/plan/{date}`      | Set the dish of a day `{recipe_id}` |
| `POST`   | `/api/plan/{date}/reroll` | Re-roll the dish of a day |
| `POST`   | `/api/plan/transfer`    | Put ingredients on the list `{entries: [{date, ingredient_ids: []}]}` |
| `DELETE` | `/api/plan/{date}/items` | Undo a day's ingredient transfer |
| `POST`   | `/api/plan/{date}/stale` | Handle items left over from a replaced dish `{remove: bool}` |

## CI/CD

| Workflow                | Trigger                           | Description                                      |
|-------------------------|-----------------------------------|--------------------------------------------------|
| `test.yaml`             | Push / PR                         | golangci-lint, hadolint, helm-lint, go test      |
| `auto-release.yaml`     | Push to `main`                    | Conventional commits → semantic version tag      |
| `release.yaml`          | Tag `v*` / manual                 | Helm package + GitHub Release + version-refs PR  |
| `commitlint.yaml`       | PR                                | Enforce Conventional Commits message format      |
| `renovate.yaml`         | Schedule                          | Automated dependency updates (Go, Docker, Actions, SortableJS) |
| `renovate-go-tidy.yml`  | Renovate PR touching `go.mod`     | Run `go mod tidy` automatically                  |
| `update-sortable.yml`   | Push to non-main branch touching `static/sortable.version` | Download matching `Sortable.min.js` and commit to the branch |

## Versioning

This project uses [Conventional Commits](https://www.conventionalcommits.org/) and automated semantic versioning.

Pushing to `main` creates a new version tag when code, image or chart changed (see the paths in `auto-release.yaml`). Changes to documentation, tests or workflows alone do not release.

| Commit prefix | Version bump |
|---------------|--------------|
| `feat:` | minor (`0.x.0`) |
| `feat!:` / `BREAKING CHANGE` in the subject | major (`x.0.0`) |
| any other, including `chore(deps):` | patch (`0.0.x`) |

Once a tag is pushed, the release workflow builds and publishes the Docker image and Helm chart to GHCR, creates a GitHub Release, and opens a PR to update version references in `Chart.yaml` and `README.md`.

## License

[Apache 2.0](LICENSE)
