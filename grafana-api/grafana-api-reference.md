# Grafana Open-Source HTTP API Reference

**For Skills/Tools Development**

*Last updated: April 2026 - Grafana v13.0*

---

## Table of Contents

1. [Overview](#overview)
2. [Authentication](#authentication)
3. [API Structure: Legacy vs New](#api-structure-legacy-vs-new)
4. [Core Entity APIs](#core-entity-apis)
5. [Provisioning APIs](#provisioning-apis)
6. [Alerting APIs](#alerting-apis)
7. [Search and Filtering](#search-and-filtering)
8. [Best Practices](#best-practices)
9. [Common Patterns and Anti-Patterns](#common-patterns-and-anti-patterns)

---

## Overview

Every Grafana instance exposes an HTTP API used by the frontend to manage resources. This API enables programmatic access to:

- **Dashboards** - Create, read, update, delete dashboards
- **Data sources** - Manage data source configurations
- **Folders** - Organize dashboards hierarchically
- **Organizations** - Multi-tenancy management
- **Users & Teams** - User and team administration
- **Alerts** - Grafana Alerting (unified) and legacy
- **Annotations** - Dashboard annotations

### API Specification

- **OpenAPI v2**: https://editor.swagger.io/?url=https://raw.githubusercontent.com/grafana/grafana/main/public/api-merged.json
- **OpenAPI v3**: https://editor.swagger.io/?url=https://raw.githubusercontent.com/grafana/grafana/main/public/openapi3.json
- **Swagger UI**: Available at `https://<your-grafana>/swagger-ui`

---

## Authentication

### Authentication Methods

#### 1. Service Account Token (Recommended)

**API keys are deprecated as of Grafana v11.0 and fully removed in v13.0** (February 2025). Use service accounts instead.

```http
GET /api/dashboards/db/mydash HTTP/1.1
Accept: application/json
Authorization: Bearer eyJrIjoiT0tTcG1pUlY2RnVKZTFVaDFsNFZXdE9ZWmNrMkZYbk
```

**Creating a service account:**
```bash
# Create service account
curl -X POST -H "Content-Type: application/json" \
  -d '{"name":"automation", "role": "Admin"}' \
  http://admin:admin@localhost:3000/api/serviceaccounts

# Create token for service account
curl -X POST -H "Content-Type: application/json" \
  -d '{"name":"automation-token"}' \
  http://admin:admin@localhost:3000/api/serviceaccounts/<id>/tokens
```

**Response:**
```json
{
  "id": 7,
  "name": "automation-token",
  "key": "eyJrIjoiVjFxTHZ6dGdPSjg5Um92MjN1RlhjMkNqYkZUbm9jYkwiLCJuIjoiZ3JhZmFuYSIsImlkIjoxfQ=="
}
```

⚠️ **Security Note**: Save the token immediately - it cannot be retrieved again.

#### 2. Basic Authentication

Enabled by default. Authenticates Grafana users and LDAP users.

```bash
curl http://admin:admin@localhost:3000/api/org
```

```http
GET /api/org HTTP/1.1
Authorization: Basic YWRtaW46YWRtaW4=
```

### Organization Context

Use `X-Grafana-Org-Id` header to specify organization (optional, defaults to current context):

```http
GET /api/org/ HTTP/1.1
X-Grafana-Org-Id: 2
Authorization: Bearer <token>
```

---

## API Structure: Legacy vs New

### Migration Notice

**Grafana v13.0** (2026) begins deprecating legacy `/api` endpoints in favor of Kubernetes-style `/apis` endpoints.

### Legacy API (`/api`)

```
/api/dashboards/*
/api/folders/*
/api/datasources/*
```

### New API (`/apis`) - Grafana v12+

Standardized format:
```
/apis/<group>/<version>/namespaces/<namespace>/<resource>[/<name>]
```

**Example:**
```
/apis/dashboard.grafana.app/v1/namespaces/default/dashboards/production-overview
```

**Response Structure:**
```json
{
  "kind": "Dashboard",
  "apiVersion": "dashboard.grafana.app/v1",
  "metadata": {
    "name": "production-overview",
    "namespace": "default",
    "uid": "a1b2c3d4-e5f6-7890-g1h2-i3j4k5l6m7n8",
    "resourceVersion": "1758777451428472",
    "generation": 10,
    "creationTimestamp": "2026-01-23T22:06:40Z",
    "annotations": {}
  },
  "spec": {
    // resource-specific fields
  }
}
```

### API Migration Status

| Feature | Legacy API | New API |
|---------|-----------|---------|
| Dashboards | `/api/dashboards/*` | `/apis/dashboard.grafana.app/*` |
| Folders | `/api/folders/*` | `/apis/folder.grafana.app/*` |
| Playlists | `/api/playlists/*` | `/apis/playlist.grafana.app/*` |
| Alert Rules | `/api/v1/provisioning/alert-rules/*` | `/apis/rules.alerting.grafana.app/v0alpha1/namespaces/{namespace}/alertrules` |
| Receivers | `/api/v1/provisioning/contact-points/*` | `/apis/notifications.alerting.grafana.app/v1beta1/namespaces/{namespace}/receivers` |

⚠️ **Legacy APIs remain functional** but will not receive updates. Removal planned for future major release.

---

## Core Entity APIs

### Dashboards

#### New Dashboard API (Grafana v12+)

**Create Dashboard**
```http
POST /apis/dashboard.grafana.app/v1/namespaces/:namespace/dashboards
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body:**
```json
{
  "metadata": {
    "name": "gdxccn",
    "annotations": {
      "grafana.app/folder": "fef30w4jaxla8b"
    }
  },
  "spec": {
    "title": "Production Overview",
    "schemaVersion": 41,
    "tags": ["production"],
    "timezone": "browser",
    "panels": [...],
    "templating": {
      "list": [...]
    }
  }
}
```

**Response (201 Created):**
```json
{
  "kind": "Dashboard",
  "apiVersion": "dashboard.grafana.app/v1",
  "metadata": {
    "name": "gdxccn",
    "namespace": "default",
    "uid": "Cc7fA5ffHY94NnHZyMxXvFlpFtOmkK3qkBcVZPKSPXcX",
    "resourceVersion": "1",
    "generation": 1,
    "creationTimestamp": "2025-04-24T20:35:29Z",
    "annotations": {
      "grafana.app/createdBy": "service-account:dejwtrofg77y8d",
      "grafana.app/folder": "fef30w4jaxla8b"
    }
  },
  "spec": { ... }
}
```

**Get Dashboard**
```http
GET /apis/dashboard.grafana.app/v1/namespaces/:namespace/dashboards/:uid
Authorization: Bearer <token>
```

**List Dashboards (with pagination)**
```http
GET /apis/dashboard.grafana.app/v1/namespaces/:namespace/dashboards?limit=100
Authorization: Bearer <token>
```

**Pagination Response:**
```json
{
  "kind": "DashboardList",
  "apiVersion": "dashboard.grafana.app/v1alpha1",
  "metadata": {
    "resourceVersion": "1741315830000",
    "continue": "eyJvIjoxNTIsInYiOjE3NjE3MDQyMjQyMDcxODksInMiOmZhbHNlfQ=="
  },
  "items": [...]
}
```

**Update Dashboard**
```http
PUT /apis/dashboard.grafana.app/v1/namespaces/:namespace/dashboards/:uid
Authorization: Bearer <token>
Content-Type: application/json
```

**Delete Dashboard**
```http
DELETE /apis/dashboard.grafana.app/v1/namespaces/:namespace/dashboards/:uid
Authorization: Bearer <token>
```

#### Legacy Dashboard API (Deprecated)

**Create/Update Dashboard**
```http
POST /api/dashboards/db
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**
```json
{
  "dashboard": {
    "id": null,
    "uid": "production-overview",
    "title": "Production Overview",
    "tags": ["production"],
    "timezone": "browser",
    "schemaVersion": 16,
    "version": 0
  },
  "folderId": 0,
  "overwrite": false
}
```

**Get Dashboard**
```http
GET /api/dashboards/uid/:uid
Authorization: Bearer <token>
```

**Delete Dashboard**
```http
DELETE /api/dashboards/uid/:uid
Authorization: Bearer <token>
```

### Folders

#### New Folder API (Grafana v12+)

**Get All Folders**
```http
GET /apis/folder.grafana.app/v1/namespaces/:namespace/folders?limit=100
Authorization: Bearer <token>
```

**Response:**
```json
{
  "kind": "FolderList",
  "apiVersion": "folder.grafana.app/v1",
  "metadata": {
    "continue": "eyJvIjoxNTIsInYiOjE3NjE3MDQyMjQyMDcxODksInMiOmZhbHNlfQ=="
  },
  "items": [
    {
      "kind": "Folder",
      "apiVersion": "folder.grafana.app/v1",
      "metadata": {
        "name": "aef30vrzxs3y8d",
        "namespace": "default",
        "uid": "KCtv1FXDsJmTYQoTgcPnfuwZhDZge3uMpXOefaOHjb4X",
        "resourceVersion": "1741343686000",
        "creationTimestamp": "2025-03-07T10:34:46Z",
        "annotations": {
          "grafana.app/createdBy": "service-account:cef2t2rfm73lsb",
          "grafana.app/folder": "fef30w4jaxla8b"
        }
      },
      "spec": {
        "title": "Production"
      }
    }
  ]
}
```

**Create Folder**
```http
POST /apis/folder.grafana.app/v1/namespaces/:namespace/folders
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**
```json
{
  "metadata": {
    "name": "aef30vrzxs3y8d",
    "annotations": {
      "grafana.app/folder": "fef30w4jaxla8b"
    }
  },
  "spec": {
    "title": "child-folder"
  }
}
```

**Update Folder**
```http
PUT /apis/folder.grafana.app/v1/namespaces/:namespace/folders/:uid
Authorization: Bearer <token>
Content-Type: application/json
```

**Delete Folder**
```http
DELETE /apis/folder.grafana.app/v1/namespaces/:namespace/folders/:uid?forceDeleteRules=true
Authorization: Bearer <token>
```

Query parameter `forceDeleteRules=true` deletes Grafana alerts in the folder.

#### Legacy Folder API

**Get All Folders**
```http
GET /api/folders
Authorization: Bearer <token>
```

**Get Folder by UID**
```http
GET /api/folders/:uid
Authorization: Bearer <token>
```

**Create Folder**
```http
POST /api/folders
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**
```json
{
  "uid": "production",
  "title": "Production Dashboards",
  "parentUid": "general"
}
```

**Update Folder**
```http
PUT /api/folders/:uid
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**
```json
{
  "uid": "production",
  "title": "Updated Title",
  "version": 1
}
```

**Response (412 Precondition Failed):**
```json
{
  "message": "The folder has been changed by someone else",
  "status": "version-mismatch"
}
```

**Delete Folder**
```http
DELETE /api/folders/:uid?forceDeleteRules=true
Authorization: Bearer <token>
```

### Data Sources

**Get All Data Sources**
```http
GET /api/datasources
Authorization: Bearer <token>
```

⚠️ **No pagination** - Default max 5000 results (configurable in `default.ini`)

**Response:**
```json
[
  {
    "id": 1,
    "orgId": 1,
    "uid": "H8joYFVGz",
    "name": "prometheus",
    "type": "prometheus",
    "typeLogoUrl": "public/app/plugins/datasource/prometheus/img/prometheus.svg",
    "access": "proxy",
    "url": "http://prometheus:9090",
    "password": "",
    "user": "",
    "database": "",
    "basicAuth": false,
    "isDefault": true,
    "jsonData": {
      "timeInterval": "15s"
    },
    "readOnly": false
  }
]
```

**Get Data Source by UID**
```http
GET /api/datasources/uid/:uid
Authorization: Bearer <token>
```

**Get Data Source by Name** (Deprecated)
```http
GET /api/datasources/name/:name
Authorization: Bearer <token>
```

**Create Data Source**
```http
POST /api/datasources
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**
```json
{
  "name": "prometheus-prod",
  "type": "prometheus",
  "url": "http://prometheus:9090",
  "access": "proxy",
  "isDefault": true,
  "jsonData": {
    "timeInterval": "15s"
  },
  "secureJsonData": {
    "basicAuthPassword": "secret"
  }
}
```

**Response:**
```json
{
  "datasource": { ... },
  "id": 1,
  "message": "Datasource added",
  "name": "prometheus-prod"
}
```

⚠️ **Security**: Use `secureJsonData` for sensitive fields - they're encrypted in the database and appear in `secureJsonFields` in responses.

**Update Data Source**
```http
PUT /api/datasources/uid/:uid
Authorization: Bearer <token>
Content-Type: application/json
```

**Delete Data Source**
```http
DELETE /api/datasources/uid/:uid
Authorization: Bearer <token>
```

**Check Data Source Health**
```http
GET /api/datasources/uid/:uid/health
Authorization: Bearer <token>
```

**Response:**
```json
{
  "message": "Successfully queried the Prometheus API",
  "status": "OK"
}
```

**Query Data Source**
```http
POST /api/ds/query
Content-Type: application/json
Authorization: Bearer <token>
```

**Request:**
```json
{
  "queries": [
    {
      "refId": "A",
      "datasource": {
        "uid": "prometheus-uid"
      },
      "expr": "up",
      "intervalMs": 1000,
      "maxDataPoints": 100,
      "format": "time_series"
    }
  ],
  "from": "now-5m",
  "to": "now"
}
```

**Status Codes:**
- `200` - All queries successful
- `400` - Bad request (invalid JSON, missing fields, query errors)
- `403` - Access denied
- `404` - Data source or plugin not found
- `500` - Unexpected error

### Organizations

**Get Current Organization**
```http
GET /api/org
Authorization: Bearer <token>
```

**Get All Users in Current Organization**
```http
GET /api/org/users
Authorization: Bearer <token>
```

**Update Current Organization**
```http
PUT /api/org
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**
```json
{
  "name": "New Org Name"
}
```

**Admin Organizations API** (Requires basic auth, server admin)

**Get Organization by ID**
```http
GET /api/orgs/:orgId
Authorization: Basic YWRtaW46YWRtaW4=
```

**Create Organization**
```http
POST /api/orgs
Authorization: Basic YWRtaW46YWRtaW4=
Content-Type: application/json
```

**Request:**
```json
{
  "name": "New Organization"
}
```

**Get Users in Organization**
```http
GET /api/orgs/:orgId/users
Authorization: Basic YWRtaW46YWRtaW4=
```

**Add User to Organization**
```http
POST /api/orgs/:orgId/users
Authorization: Basic YWRtaW46YWRtaW4=
Content-Type: application/json
```

**Request:**
```json
{
  "loginOrEmail": "user@example.com",
  "role": "Editor"
}
```

**Roles**: `Viewer`, `Editor`, `Admin`

### Users

⚠️ **User API requires basic auth with server admin permissions** - Service accounts cannot access these endpoints.

**Search Users**
```http
GET /api/users/search?perpage=50&page=1&query=admin
Authorization: Basic YWRtaW46YWRtaW4=
```

**Get User by ID**
```http
GET /api/users/:id
Authorization: Basic YWRtaW46YWRtaW4=
```

**Get User by Login/Email**
```http
GET /api/users/lookup?loginOrEmail=admin
Authorization: Basic YWRtaW46YWRtaW4=
```

**Update User**
```http
PUT /api/users/:id
Authorization: Basic YWRtaW46YWRtaW4=
Content-Type: application/json
```

**Request:**
```json
{
  "email": "user@example.com",
  "name": "Updated User",
  "login": "user",
  "theme": "dark"
}
```

**Get User Organizations**
```http
GET /api/users/:id/orgs
Authorization: Basic YWRtaW46YWRtaW4=
```

**Get User Teams**
```http
GET /api/users/:id/teams
Authorization: Basic YWRtaW46YWRtaW4=
```

**Get Current User**
```http
GET /api/user
Authorization: Bearer <token>
```

**Change Current User Password**
```http
PUT /api/user/password
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**
```json
{
  "oldPassword": "current_password",
  "newPassword": "new_password"
}
```

**Get Current User Organizations**
```http
GET /api/user/orgs
Authorization: Bearer <token>
```

**Switch Organization Context**
```http
POST /api/user/using/:orgId
Authorization: Bearer <token>
```

### Teams

**Search Teams**
```http
GET /api/teams/search?orgId=1&perpage=50&page=1&query=dev
Authorization: Bearer <token>
```

**Get Team by ID**
```http
GET /api/teams/:teamId
Authorization: Bearer <token>
```

**Create Team**
```http
POST /api/teams
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**
```json
{
  "name": "DevOps Team",
  "email": "devops@example.com"
}
```

**Update Team**
```http
PUT /api/teams/:teamId
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**
```json
{
  "name": "Updated Team Name",
  "email": "updated@example.com"
}
```

**Delete Team**
```http
DELETE /api/teams/:teamId
Authorization: Bearer <token>
```

**Get Team Members**
```http
GET /api/teams/:teamId/members
Authorization: Bearer <token>
```

**Add Team Member**
```http
POST /api/teams/:teamId/members
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**
```json
{
  "userId": 1
}
```

**Remove Team Member**
```http
DELETE /api/teams/:teamId/members/:userId
Authorization: Bearer <token>
```

**Get Teams for User**
```http
GET /api/users/:id/teams
Authorization: Basic YWRtaW46YWRtaW4=
```

### Service Accounts

**Create Service Account**
```http
POST /api/serviceaccounts
Authorization: Basic YWRtaW46YWRtaW4=
Content-Type: application/json
```

**Request:**
```json
{
  "name": "automation-service",
  "role": "Editor",
  "isDisabled": false
}
```

**Get Service Account by ID**
```http
GET /api/serviceaccounts/:id
Authorization: Basic YWRtaW46YWRtaW4=
```

**Get All Service Accounts**
```http
GET /api/serviceaccounts
Authorization: Basic YWRtaW46YWRtaW4=
```

**Update Service Account**
```http
PUT /api/serviceaccounts/:id
Authorization: Basic YWRtaW46YWRtaW4=
Content-Type: application/json
```

**Delete Service Account**
```http
DELETE /api/serviceaccounts/:id
Authorization: Basic YWRtaW46YWRtaW4=
```

**Create Service Account Token**
```http
POST /api/serviceaccounts/:id/tokens
Authorization: Basic YWRtaW46YWRtaW4=
Content-Type: application/json
```

**Request:**
```json
{
  "name": "automation-token",
  "secondsToLive": 86400
}
```

**Response:**
```json
{
  "id": 7,
  "name": "automation-token",
  "key": "eyJrIjoiVjFxTHZ6dGdPSjg5Um92MjN1RlhjMkNqYkZUbm9jYkwiLCJuIjoiZ3JhZmFuYSIsImlkIjoxfQ=="
}
```

⚠️ **Token expires**: `secondsToLive=0` means never expires (default)

**Get Service Account Tokens**
```http
GET /api/serviceaccounts/:id/tokens
Authorization: Basic YWRtaW46YWRtaW4=
```

**Delete Service Account Token**
```http
DELETE /api/serviceaccounts/:id/tokens/:tokenId
Authorization: Basic YWRtaW46YWRtaW4=
```

**Response:**
```json
{
  "message": "API key deleted"
}
```

### Annotations

**Find Annotations**
```http
GET /api/annotations?from=1506676478816&to=1507281278816&tags=tag1&tags=tag2&limit=100
Authorization: Bearer <token>
```

**Query Parameters:**
- `from` - Epoch timestamp in milliseconds
- `to` - Epoch timestamp in milliseconds
- `tags` - Filter by tags (can specify multiple)
- `limit` - Max results (default 100)
- `alertId` - Filter by alert ID
- `dashboardUID` - Filter by dashboard UID
- `panelId` - Filter by panel ID
- `userId` - Filter by user ID
- `type` - `annotation` or `alert`

**Response:**
```json
[
  {
    "id": 1,
    "alertId": null,
    "annotationId": 1,
    "dashboardId": 1,
    "dashboardUID": "abc123",
    "panelId": 2,
    "userId": 1,
    "userName": "admin",
    "newState": "",
    "prevState": "",
    "time": 1507275531231,
    "timeEnd": 1507275531232,
    "tags": ["tag1", "tag2"],
    "text": "Annotation description",
    "type": "annotation"
  }
]
```

**Create Annotation**
```http
POST /api/annotations
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**
```json
{
  "dashboardUID": "abc123",
  "panelId": 2,
  "time": 1507275531231,
  "timeEnd": 1507275531232,
  "tags": ["tag1"],
  "text": "New annotation"
}
```

**Update Annotation**
```http
PUT /api/annotations/:id
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**
```json
{
  "time": 1507275531231,
  "timeEnd": 1507275531232,
  "text": "Updated annotation",
  "tags": ["tag1", "updated"]
}
```

**Delete Annotation**
```http
DELETE /api/annotations/:id
Authorization: Bearer <token>
```

**Create Annotation in Graphite Format**
```http
POST /api/annotations/graphite
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**
```json
{
  "what": "Event",
  "tags": ["tag1"],
  "when": 1507275531,
  "data": "Annotation data"
}
```

---

## Provisioning APIs

### Overview

Grafana supports file-based provisioning for GitOps workflows. Configuration files are placed in `/etc/grafana/provisioning/`:

```
provisioning/
  datasources/
    datasource.yaml
  dashboards/
    dashboards.yaml
  alerting/
    alerting.yaml
  plugins/
    plugins.yaml
  access-control/
    rbac.yaml
```

### Reload Provisioning

**Reload Data Source Provisioning**
```http
POST /api/admin/provisioning/datasources/reload
Authorization: Bearer <token>
```

**Reload Dashboard Provisioning**
```http
POST /api/admin/provisioning/dashboards/reload
Authorization: Bearer <token>
```

**Reload Plugin Provisioning**
```http
POST /api/admin/provisioning/plugins/reload
Authorization: Bearer <token>
```

**Reload Access Control Provisioning**
```http
POST /api/admin/provisioning/access-control/reload
Authorization: Bearer <token>
```

**Reload Alerting Provisioning**
```http
POST /api/admin/provisioning/alerting/reload
Authorization: Bearer <token>
```

### Data Source Provisioning Format

**datasource.yaml:**
```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: false
    jsonData:
      timeInterval: "15s"
    secureJsonData:
      basicAuthPassword: ${PROM_PASSWORD}
```

### Dashboard Provisioning Format

**dashboards.yaml:**
```yaml
apiVersion: 1

providers:
  - name: 'Production'
    orgId: 1
    folder: 'Production'
    folderUid: 'prod-folder-uid'
    type: file
    disableDeletion: false
    updateIntervalSeconds: 30
    allowUiUpdates: true
    options:
      path: /var/lib/grafana/dashboards/production
      foldersFromFilesStructure: true
```

### Plugin Provisioning Format

**plugins.yaml:**
```yaml
apiVersion: 1

apps:
  - type: grafana-github-datasource
    org_id: 1
    org_name: Main Org
    jsonData:
      selectedAuthType: personal-access-token
    secureJsonData:
      accessToken: ${GITHUB_TOKEN}
```

---

## Alerting APIs

### Grafana Alerting (Unified) - Current Standard

**Legacy alerting was removed in Grafana v11.0** (May 2024). All alerts now use Grafana Alerting (unified alerting).

### Alerting Provisioning API (Legacy - Deprecated in v13.0)

⚠️ **Deprecated**: Use Grafana App Platform alerting APIs instead.

#### Alert Rules

**Get All Alert Rules**
```http
GET /api/v1/provisioning/alert-rules
Authorization: Bearer <token>
```

**Get Alert Rule by UID**
```http
GET /api/v1/provisioning/alert-rules/:uid
Authorization: Bearer <token>
```

**Create Alert Rule**
```http
POST /api/v1/provisioning/alert-rules
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**
```json
{
  "title": "High CPU Usage",
  "ruleGroup": "infrastructure",
  "folderUID": "folder-uid",
  "noDataState": "Alerting",
  "execErrState": "Alerting",
  "for": "5m",
  "keepFiringFor": "2m",
  "orgId": 1,
  "uid": "",
  "condition": "B",
  "annotations": {
    "summary": "CPU usage is high"
  },
  "labels": {
    "severity": "critical"
  },
  "data": [
    {
      "refId": "A",
      "queryType": "",
      "relativeTimeRange": {
        "from": 600,
        "to": 0
      },
      "datasourceUid": "prometheus-uid",
      "model": {
        "expr": "100 - (avg by(instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)",
        "intervalMs": 1000,
        "maxDataPoints": 43200,
        "refId": "A"
      }
    },
    {
      "refId": "B",
      "queryType": "",
      "relativeTimeRange": {
        "from": 0,
        "to": 0
      },
      "datasourceUid": "-100",
      "model": {
        "conditions": [
          {
            "evaluator": {
              "params": [80],
              "type": "gt"
            },
            "operator": {
              "type": "and"
            },
            "query": {
              "params": ["A"]
            },
            "reducer": {
              "params": [],
              "type": "last"
            },
            "type": "query"
          }
        ],
        "datasource": {
          "type": "__expr__",
          "uid": "-100"
        },
        "hide": false,
        "intervalMs": 1000,
        "maxDataPoints": 43200,
        "refId": "B",
        "type": "classic_conditions"
      }
    }
  ]
}
```

**Update Alert Rule**
```http
PUT /api/v1/provisioning/alert-rules/:uid
Authorization: Bearer <token>
Content-Type: application/json
```

**Delete Alert Rule**
```http
DELETE /api/v1/provisioning/alert-rules/:uid
Authorization: Bearer <token>
```

#### Recording Rules

Recording rules pre-compute expensive queries and save results as new time series.

**Create Recording Rule**
```http
POST /api/v1/provisioning/alert-rules
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**
```json
{
  "title": "HTTP Request Rate",
  "ruleGroup": "recording_rules",
  "folderUID": "folder-uid",
  "for": "0s",
  "orgId": 1,
  "uid": "",
  "labels": {
    "team": "backend"
  },
  "data": [
    {
      "refId": "A",
      "queryType": "",
      "relativeTimeRange": {
        "from": 600,
        "to": 0
      },
      "datasourceUid": "prometheus-uid",
      "model": {
        "expr": "sum(rate(http_requests_total[5m]))",
        "intervalMs": 1000,
        "maxDataPoints": 43200,
        "refId": "A"
      }
    }
  ],
  "record": {
    "metric": "http_requests:rate5m:sum",
    "from": "A",
    "target_datasource_uid": "prometheus-uid"
  }
}
```

**Important:**
- `metric` must be valid Prometheus metric name (no whitespace)
- `for` must be `0s` (no pending state)
- No `condition`, `noDataState`, `execErrState`, or `notification_settings`

#### Rule Groups

**Get Rule Group**
```http
GET /api/v1/provisioning/folder/:folderUid/rule-groups/:group
Authorization: Bearer <token>
```

**Create/Update Rule Group**
```http
PUT /api/v1/provisioning/folder/:folderUid/rule-groups/:group
Authorization: Bearer <token>
Content-Type: application/json
```

**Delete Rule Group**
```http
DELETE /api/v1/provisioning/folder/:folderUid/rule-groups/:group
Authorization: Bearer <token>
```

#### Contact Points (Deprecated)

⚠️ **Deprecated**: Use `/apis/notifications.alerting.grafana.app/v1beta1/namespaces/{namespace}/receivers`

**Get All Contact Points**
```http
GET /api/v1/provisioning/contact-points
Authorization: Bearer <token>
```

**Create Contact Point**
```http
POST /api/v1/provisioning/contact-points
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**
```json
{
  "name": "email-alerts",
  "type": "email",
  "settings": {
    "addresses": "alerts@example.com"
  },
  "disableResolveMessage": false
}
```

**Update Contact Point**
```http
PUT /api/v1/provisioning/contact-points/:uid
Authorization: Bearer <token>
Content-Type: application/json
```

**Delete Contact Point**
```http
DELETE /api/v1/provisioning/contact-points/:uid
Authorization: Bearer <token>
```

#### Notification Policies (Deprecated)

⚠️ **Deprecated**: Use `/apis/notifications.alerting.grafana.app/v1beta1/namespaces/{namespace}/routingtrees`

**Get Policy Tree**
```http
GET /api/v1/provisioning/policies
Authorization: Bearer <token>
```

**Set Policy Tree**
```http
PUT /api/v1/provisioning/policies
Authorization: Bearer <token>
Content-Type: application/json
```

**Reset Policy Tree**
```http
DELETE /api/v1/provisioning/policies
Authorization: Bearer <token>
```

**Export Policy Tree**
```http
GET /api/v1/provisioning/policies/export?format=yaml
Authorization: Bearer <token>
```

**Response:**
```yaml
apiVersion: 1
policies:
  - orgId: 1
    receiver: default-receiver
    group_by:
      - grafana_folder
      - alertname
    routes:
      - receiver: critical-alerts
        object_matchers:
          - - severity
            - =
            - critical
```

#### Mute Timings (Deprecated)

⚠️ **Deprecated**: Use `/apis/notifications.alerting.grafana.app/v1beta1/namespaces/{namespace}/timeintervals`

**Get All Mute Timings**
```http
GET /api/v1/provisioning/mute-timings
Authorization: Bearer <token>
```

**Create Mute Timing**
```http
POST /api/v1/provisioning/mute-timings
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**
```json
{
  "name": "weekends",
  "time_intervals": [
    {
      "weekdays": ["saturday", "sunday"]
    }
  ]
}
```

#### Notification Templates (Deprecated)

⚠️ **Deprecated**: Use `/apis/notifications.alerting.grafana.app/v1beta1/namespaces/{namespace}/templategroups`

**Get All Templates**
```http
GET /api/v1/provisioning/templates
Authorization: Bearer <token>
```

**Create/Update Template**
```http
PUT /api/v1/provisioning/templates/:name
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**
```json
{
  "template": "{{ define \"custom.subject\" }}\n{{ len .Alerts.Firing }} firing alerts\n{{ end }}"
}
```

### New Grafana App Platform Alerting APIs (v13.0+)

**Alert Rules:**
```
/apis/rules.alerting.grafana.app/v0alpha1/namespaces/{namespace}/alertrules
/apis/rules.alerting.grafana.app/v0alpha1/namespaces/{namespace}/recordingrules
```

**Receivers (Contact Points):**
```
/apis/notifications.alerting.grafana.app/v1beta1/namespaces/{namespace}/receivers
/apis/notifications.alerting.grafana.app/v1beta1/namespaces/{namespace}/receivers/{uid}/test
```

**Notification Policies:**
```
/apis/notifications.alerting.grafana.app/v1beta1/namespaces/{namespace}/routingtrees
```

**Templates:**
```
/apis/notifications.alerting.grafana.app/v1beta1/namespaces/{namespace}/templategroups
```

**Mute Timings:**
```
/apis/notifications.alerting.grafana.app/v1beta1/namespaces/{namespace}/timeintervals
```

**Inhibition Rules:**
```
/apis/notifications.alerting.grafana.app/v1beta1/namespaces/{namespace}/inhibitionrules
```

**Integration Types:**
```
/apis/notifications.alerting.grafana.app/v0alpha1/namespaces/{namespace}/integrationtypeschemas
```

### Legacy Alerting Removal Notice

**Legacy alerting endpoints removed in v13.0** (April 2026):
- `DELETE /api/alertmanager/grafana/config/api/v1/alerts` - Removed entirely
- `GET /api/alertmanager/grafana/config/api/v1/alerts` - Admin only, returns `Warning: 299` header
- `POST /api/alertmanager/grafana/config/api/v1/receivers/test` - Removed entirely

**Migration**: Use new App Platform APIs under `/apis/notifications.alerting.grafana.app/`

---

## Search and Filtering

### Folder/Dashboard Search API

**Search Folders and Dashboards**
```http
GET /api/search?query=production&starred=false&tag=prod&type=dash-db&limit=100
Authorization: Bearer <token>
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `query` | string | Search query (matches title, panel titles) |
| `tag` | array | Filter by tags (can specify multiple: `&tag=prod&tag=critical`) |
| `type` | string | `dash-folder` or `dash-db` |
| `dashboardIds` | array | Filter by dashboard IDs |
| `dashboardUIDs` | array | Filter by dashboard UIDs |
| `folderUIDs` | array | Filter by folder UIDs |
| `starred` | boolean | Only starred dashboards |
| `limit` | integer | Max results (default 1000, max 5000) |
| `page` | integer | Page number (starts at 1) |

**Example Request:**
```http
GET /api/search?query=Production%20Overview&starred=true&tag=prod HTTP/1.1
Accept: application/json
Authorization: Bearer <token>
```

**Example Response:**
```json
[
  {
    "id": 1,
    "uid": "cIBgcSjkk",
    "orgId": 1,
    "title": "Production Overview",
    "url": "/d/cIBgcSjkk/production-overview",
    "type": "dash-db",
    "tags": ["prod"],
    "isStarred": true,
    "folderId": 2,
    "folderUid": "000000163",
    "folderTitle": "Production",
    "folderUrl": "/dashboards/f/000000163/production"
  }
]
```

**Important Notes:**
- Search is **not case-sensitive**
- Search returns **partial matches** in real-time
- RBAC filters results to user's accessible resources
- `folderIds` parameter behavior changed in Grafana v12 - use `folderUIDs` instead

### Search by Tag

Filter dashboards by selecting tags from the UI or via API:

```http
GET /api/search?tag=production&tag=critical
Authorization: Bearer <token>
```

Multiple tags use **AND logic** - returns dashboards with ALL specified tags.

---

## Best Practices

### Authentication

✅ **DO:**
- Use **service account tokens** instead of API keys (API keys deprecated Feb 2025)
- Store tokens securely (environment variables, secret managers)
- Rotate tokens periodically
- Use minimal required role (`Viewer`, `Editor`, `Admin`)
- Scope service accounts to specific organizations

❌ **DON'T:**
- Hardcode tokens in source code
- Share tokens across multiple services
- Use admin tokens for read-only operations
- Commit tokens to version control

### Rate Limiting

Grafana doesn't enforce global rate limits by default, but:

✅ **DO:**
- Implement **exponential backoff** for retries
- Handle HTTP 429 (Too Many Requests) gracefully
- Batch operations when possible
- Schedule heavy operations during off-hours
- Monitor for rate limit responses

**Example Backoff Strategy:**
```python
import time
import random

def retry_with_backoff(func, max_retries=5):
    for attempt in range(max_retries):
        try:
            response = func()
            if response.status_code != 429:
                return response
            
            # Check for Retry-After header
            retry_after = response.headers.get('Retry-After')
            if retry_after:
                wait_time = int(retry_after)
            else:
                # Exponential backoff with jitter
                wait_time = (2 ** attempt) + random.uniform(0, 1)
            
            time.sleep(wait_time)
        except Exception as e:
            if attempt == max_retries - 1:
                raise
            time.sleep(2 ** attempt)
```

### Error Handling

✅ **DO:**
- Check HTTP status codes
- Parse error response bodies
- Log failures with context
- Implement circuit breakers for critical paths

**Common Status Codes:**
- `200` - Success
- `201` - Created
- `204` - Deleted successfully
- `400` - Bad request (invalid JSON, missing fields)
- `401` - Unauthorized (invalid/expired token)
- `403` - Forbidden (insufficient permissions)
- `404` - Not found
- `409` - Conflict (duplicate, version mismatch)
- `412` - Precondition failed (optimistic locking)
- `429` - Too many requests
- `500` - Internal server error

### Versioning

✅ **DO:**
- Use **UIDs** instead of IDs (UIDs are stable, IDs can change)
- Track `version` field for optimistic locking
- Include `X-Grafana-Org-Id` for multi-org setups
- Test against target Grafana version

⚠️ **API Version Changes:**
- Grafana v9.1: `dashboardUID` deprecated, use `dashboardUIDs`
- Grafana v11.0: Legacy alerting removed, API keys deprecated
- Grafana v12.0: New `/apis` endpoints introduced
- Grafana v13.0: Legacy `/api` endpoints deprecated, API keys removed

### Pagination

✅ **DO:**
- Use `limit` parameter to control page size
- Use `continue` token for new APIs (`/apis/*`)
- Use `page` parameter for legacy APIs (`/api/*`)
- Handle empty result sets

**Legacy API Pagination:**
```http
GET /api/search?limit=100&page=1
GET /api/search?limit=100&page=2
```

**New API Pagination:**
```http
GET /apis/dashboard.grafana.app/v1/namespaces/default/dashboards?limit=100
# Response includes metadata.continue token
GET /apis/dashboard.grafana.app/v1/namespaces/default/dashboards?limit=100&continue=<token>
```

### Security

✅ **DO:**
- Use HTTPS for all API calls
- Enable basic auth or service accounts
- Implement RBAC with least privilege
- Encrypt sensitive data in transit
- Audit API usage logs

**Secure Credential Storage:**
```yaml
# datasource.yaml
datasources:
  - name: prometheus
    type: prometheus
    secureJsonData:
      basicAuthPassword: ${PROM_PASSWORD}  # Use env vars
```

---

## Common Patterns and Anti-Patterns

### Pattern: Dashboard as Code

**Use Case**: Version-controlled dashboards with CI/CD

**Implementation:**
```yaml
# provisioning/dashboards/dashboards.yaml
apiVersion: 1
providers:
  - name: 'Production'
    type: file
    options:
      path: /var/lib/grafana/dashboards
      foldersFromFilesStructure: true
```

```json
// dashboards/production-overview.json
{
  "dashboard": {
    "title": "Production Overview",
    "uid": "prod-overview",
    "tags": ["production"],
    "panels": [...]
  }
}
```

**CI/CD Pipeline:**
```yaml
# .github/workflows/deploy-dashboards.yml
- name: Deploy to Grafana
  run: |
    curl -X POST \
      -H "Authorization: Bearer $GRAFANA_TOKEN" \
      -H "Content-Type: application/json" \
      -d @dashboards/production-overview.json \
      https://grafana.example.com/api/dashboards/db
```

### Pattern: Automated Data Source Management

**Use Case**: Provision data sources dynamically

**Implementation:**
```python
import requests

def create_datasource(grafana_url, token, ds_config):
    response = requests.post(
        f"{grafana_url}/api/datasources",
        headers={
            "Authorization": f"Bearer {token}",
            "Content-Type": "application/json"
        },
        json=ds_config
    )
    
    if response.status_code == 200:
        return response.json()
    elif response.status_code == 409:
        # Already exists, update instead
        uid = ds_config.get('uid')
        return update_datasource(grafana_url, token, uid, ds_config)
    else:
        response.raise_for_status()

def update_datasource(grafana_url, token, uid, ds_config):
    response = requests.put(
        f"{grafana_url}/api/datasources/uid/{uid}",
        headers={
            "Authorization": f"Bearer {token}",
            "Content-Type": "application/json"
        },
        json=ds_config
    )
    response.raise_for_status()
    return response.json()
```

### Pattern: Bulk Dashboard Operations

**Use Case**: Apply changes to multiple dashboards

**Implementation:**
```python
def bulk_update_dashboards(grafana_url, token, dashboard_uids, update_fn):
    results = []
    
    for uid in dashboard_uids:
        # Get current dashboard
        response = requests.get(
            f"{grafana_url}/api/dashboards/uid/{uid}",
            headers={"Authorization": f"Bearer {token}"}
        )
        
        if response.status_code == 200:
            dashboard = response.json()
            
            # Apply update
            updated = update_fn(dashboard)
            
            # Save changes
            save_response = requests.post(
                f"{grafana_url}/api/dashboards/db",
                headers={
                    "Authorization": f"Bearer {token}",
                    "Content-Type": "application/json"
                },
                json={
                    "dashboard": updated,
                    "overwrite": True
                }
            )
            
            results.append({
                "uid": uid,
                "status": save_response.status_code,
                "message": save_response.json().get("message")
            })
    
    return results
```

### Pattern: Alert Rule Migration

**Use Case**: Migrate alerts between environments

**Implementation:**
```python
def export_alert_rules(grafana_url, token):
    response = requests.get(
        f"{grafana_url}/api/v1/provisioning/alert-rules/export?format=yaml",
        headers={"Authorization": f"Bearer {token}"}
    )
    return response.text

def import_alert_rules(grafana_url, token, rules_yaml):
    # Parse YAML and create rules via API
    rules = yaml.safe_load(rules_yaml)
    
    for rule in rules['items']:
        response = requests.post(
            f"{grafana_url}/api/v1/provisioning/alert-rules",
            headers={
                "Authorization": f"Bearer {token}",
                "Content-Type": "application/json"
            },
            json=rule
        )
        
        if response.status_code not in [200, 201]:
            print(f"Failed to create rule: {response.text}")
```

### Anti-Pattern: Hardcoded Credentials

❌ **DON'T:**
```python
# Bad: Hardcoded token
GRAFANA_TOKEN = "eyJrIjoiVjFxTHZ6dGdPSjg5Um92MjN1RlhjMkNqYkZUbm9jYkwiLCJuIjoiZ3JhZmFuYSIsImlkIjoxfQ=="

response = requests.get(
    "https://grafana.example.com/api/org",
    headers={"Authorization": f"Bearer {GRAFANA_TOKEN}"}
)
```

✅ **DO:**
```python
# Good: Environment variable
import os

GRAFANA_TOKEN = os.environ.get("GRAFANA_TOKEN")
GRAFANA_URL = os.environ.get("GRAFANA_URL", "http://localhost:3000")

if not GRAFANA_TOKEN:
    raise ValueError("GRAFANA_TOKEN environment variable not set")

response = requests.get(
    f"{GRAFANA_URL}/api/org",
    headers={"Authorization": f"Bearer {GRAFANA_TOKEN}"}
)
```

### Anti-Pattern: Ignoring Rate Limits

❌ **DON'T:**
```python
# Bad: No rate limiting
for i in range(1000):
    requests.post(
        f"{GRAFANA_URL}/api/dashboards/db",
        headers={"Authorization": f"Bearer {TOKEN}"},
        json=dashboards[i]
    )
```

✅ **DO:**
```python
# Good: Rate limiting with backoff
import time
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

session = requests.Session()
retry = Retry(
    total=5,
    backoff_factor=1,
    status_forcelist=[429, 500, 502, 503, 504]
)
adapter = HTTPAdapter(max_retries=retry)
session.mount("http://", adapter)
session.mount("https://", adapter)

for i in range(1000):
    response = session.post(
        f"{GRAFANA_URL}/api/dashboards/db",
        headers={"Authorization": f"Bearer {TOKEN}"},
        json=dashboards[i]
    )
    
    if response.status_code == 429:
        retry_after = int(response.headers.get('Retry-After', 60))
        time.sleep(retry_after)
    else:
        time.sleep(0.1)  # Respectful delay
```

### Anti-Pattern: Using Deprecated APIs

❌ **DON'T:**
```python
# Bad: Using deprecated API key endpoints
requests.post(
    f"{GRAFANA_URL}/api/auth/keys",  # Removed in v13.0
    json={"name": "my-key", "role": "Admin"}
)
```

✅ **DO:**
```python
# Good: Using service accounts
requests.post(
    f"{GRAFANA_URL}/api/serviceaccounts",
    json={"name": "automation", "role": "Admin"}
)
```

### Anti-Pattern: Not Handling Optimistic Locking

❌ **DON'T:**
```python
# Bad: Ignoring version conflicts
def update_dashboard(url, token, uid, updates):
    requests.put(
        f"{url}/api/dashboards/db/{uid}",
        headers={"Authorization": f"Bearer {token}"},
        json=updates
    )
```

✅ **DO:**
```python
# Good: Handling version conflicts
def update_dashboard(url, token, uid, updates):
    # Get current version
    response = requests.get(
        f"{url}/api/dashboards/uid/{uid}",
        headers={"Authorization": f"Bearer {token}"}
    )
    current = response.json()
    
    # Increment version
    updates['version'] = current['dashboard']['version'] + 1
    
    # Attempt update
    response = requests.put(
        f"{url}/api/dashboards/db/{uid}",
        headers={"Authorization": f"Bearer {token}"},
        json=updates
    )
    
    if response.status_code == 412:
        # Version conflict - re-fetch and retry
        return update_dashboard(url, token, uid, updates)
    
    return response.json()
```

---

## Quick Reference

### Authentication Header
```http
Authorization: Bearer <service_account_token>
# OR
Authorization: Basic <base64_encoded_credentials>
```

### Organization Header
```http
X-Grafana-Org-Id: <org_id>
```

### Content Type
```http
Content-Type: application/json
```

### Common Endpoints

| Resource | Method | Endpoint |
|----------|--------|----------|
| **Dashboards** | GET | `/api/dashboards/uid/:uid` |
| | POST | `/api/dashboards/db` |
| | DELETE | `/api/dashboards/uid/:uid` |
| **Data Sources** | GET | `/api/datasources` |
| | POST | `/api/datasources` |
| | DELETE | `/api/datasources/uid/:uid` |
| **Folders** | GET | `/api/folders` |
| | POST | `/api/folders` |
| | DELETE | `/api/folders/:uid` |
| **Organizations** | GET | `/api/org` |
| | PUT | `/api/org` |
| **Users** | GET | `/api/users/search` |
| | GET | `/api/users/:id` |
| **Teams** | GET | `/api/teams/search` |
| | POST | `/api/teams` |
| **Service Accounts** | POST | `/api/serviceaccounts` |
| | POST | `/api/serviceaccounts/:id/tokens` |
| **Alerting** | GET | `/api/v1/provisioning/alert-rules` |
| | POST | `/api/v1/provisioning/alert-rules` |
| **Search** | GET | `/api/search` |
| **Annotations** | GET | `/api/annotations` |
| | POST | `/api/annotations` |

### Status Code Reference

| Code | Meaning | Action |
|------|---------|--------|
| 200 | OK | Success |
| 201 | Created | Resource created |
| 204 | No Content | Success (no body) |
| 400 | Bad Request | Check request body |
| 401 | Unauthorized | Check authentication |
| 403 | Forbidden | Check permissions |
| 404 | Not Found | Check resource exists |
| 409 | Conflict | Handle duplicate/version |
| 412 | Precondition Failed | Retry with new version |
| 429 | Too Many Requests | Implement backoff |
| 500 | Internal Error | Retry later, check logs |

---

## Additional Resources

- **OpenAPI Specification**: https://editor.swagger.io/?url=https://raw.githubusercontent.com/grafana/grafana/main/public/api-merged.json
- **Swagger UI**: `https://<your-grafana>/swagger-ui`
- **GitHub Repository**: https://github.com/grafana/grafana
- **Official Documentation**: https://grafana.com/docs/grafana/latest/developer-resources/api-reference/http-api/
- **Terraform Provider**: https://registry.terraform.io/providers/grafana/grafana/latest/docs

---

*This documentation focuses on open-source Grafana APIs. Grafana Cloud and Enterprise may have additional endpoints and features.*
