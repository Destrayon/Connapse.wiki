# API Reference

Connapse exposes a REST API for programmatic access to containers, files, search, authentication, and settings.

**Base URL** (development): `https://localhost:5001`

All endpoints return JSON. Errors follow [RFC 7807 Problem Details](https://datatracker.ietf.org/doc/html/rfc7807) format.

## Authentication

Connapse uses a **three-tier authentication** system:

| Tier | Header / Mechanism | Used By | Lifetime |
|------|--------------------|---------|----------|
| **Cookie** | ASP.NET Core Identity cookie | Blazor UI (browser sessions) | 14-day sliding |
| **PAT** | `X-Api-Key: cnp_<token>` | CLI, REST API clients, automation | Until revoked |
| **JWT Bearer** | `Authorization: Bearer <token>` | SDK clients, external integrations | 60-90 min + refresh |

### Roles

| Role | Permissions |
|------|-------------|
| **Admin** | Full access: all endpoints, user management, settings, agents |
| **Editor** | Upload, delete, search, manage containers and folders |
| **Viewer** | Search and browse only (no writes) |
| **Agent** | MCP tool access only (search + ingest via API keys) |

---

## Auth Endpoints

Base path: `/api/v1/auth`

### Get JWT Token

`POST /api/v1/auth/token`

```json
// Request
{ "email": "admin@example.com", "password": "YourSecurePassword" }

// Response 200
{
  "accessToken": "eyJhbGci...",
  "refreshToken": "dGhpcyBpcyBhIHJlZnJlc2g...",
  "expiresIn": 5400,
  "tokenType": "Bearer"
}
```

Use the `accessToken` as `Authorization: Bearer <token>` on subsequent requests.

### Refresh JWT Token

`POST /api/v1/auth/token/refresh`

```json
// Request
{ "refreshToken": "dGhpcyBpcyBhIHJlZnJlc2g..." }
```

Old refresh token is revoked on use (rotation). Each call issues a new pair.

### Personal Access Tokens

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/api/v1/auth/pats` | GET | Any user | List your PATs |
| `/api/v1/auth/pats` | POST | Any user | Create a PAT |
| `/api/v1/auth/pats/{id}` | DELETE | Own or Admin | Revoke a PAT |

**Create PAT request:**
```json
{ "name": "My Script Token", "expiresAt": "2027-01-01T00:00:00Z" }
```

**Create PAT response** (token shown **once only**):
```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "My Script Token",
  "token": "cnp_<random-64-chars>",
  "expiresAt": "2027-01-01T00:00:00Z"
}
```

### User Management (Admin)

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/v1/auth/users` | GET | List all users with roles |
| `/api/v1/auth/users/{id}/roles` | PUT | Assign roles (`{ "roles": ["Editor"] }`) |

---

## Agents Endpoints

Base path: `/api/v1/agents` -- All require **Admin** role.

Agents are non-human identities (CI/CD pipelines, automation) that authenticate via API keys.

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/v1/agents` | GET | List all agents |
| `/api/v1/agents` | POST | Create agent (`{ "name": "...", "description": "..." }`) |
| `/api/v1/agents/{id}` | GET | Get agent details |
| `/api/v1/agents/{id}` | DELETE | Delete agent and all keys |
| `/api/v1/agents/{id}/status` | PUT | Enable/disable (`{ "isEnabled": false }`) |
| `/api/v1/agents/{id}/keys` | GET | List agent API keys |
| `/api/v1/agents/{id}/keys` | POST | Create API key (`{ "name": "..." }`) |
| `/api/v1/agents/{agentId}/keys/{keyId}` | DELETE | Revoke API key |

---

## Container Endpoints

RBAC: `GET` requires **Viewer**, `POST`/`DELETE`/reindex requires **Editor**, settings requires **Admin**.

### CRUD

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/containers` | POST | Create container |
| `/api/containers` | GET | List all containers |
| `/api/containers/{id}` | GET | Get container details |
| `/api/containers/{id}` | DELETE | Delete container (must be empty) |

**Create container:**
```json
{
  "name": "my-project",
  "description": "Project knowledge base",
  "connectorType": "MinIO",
  "connectorConfig": null
}
```

Connector config requirements:

| Connector | Required Fields | Example |
|-----------|----------------|---------|
| MinIO | None (global config) | -- |
| Filesystem | `rootPath` | `{"rootPath":"C:\\docs"}` |
| S3 | `bucketName`, `region` | `{"bucketName":"docs","region":"us-east-1"}` |
| AzureBlob | `storageAccountName`, `containerName` | `{"storageAccountName":"acct","containerName":"docs"}` |

### Container Settings

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/containers/{id}/settings` | GET | Get per-container overrides (null = global) |
| `/api/containers/{id}/settings` | PUT | Save overrides (null categories reset to global) |

### Container Connector Operations

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/containers/test-connection` | POST | Test connector config before creating |
| `/api/containers/{id}/sync` | POST | Trigger on-demand sync (cloud containers only) |
| `/api/containers/{id}/reindex` | POST | Reindex documents in container |

---

## File Endpoints

### Upload Files

`POST /api/containers/{id}/files` -- `multipart/form-data`

| Field | Required | Description |
|-------|----------|-------------|
| `files` | Yes | One or more file parts |
| `path` | No | Destination folder (e.g., `/docs/2026/`) |
| `strategy` | No | `Semantic` / `FixedSize` / `Recursive` (default: `Semantic`) |

Files stream directly to storage (not buffered in memory). Ingestion is asynchronous.

### Other File Operations

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/containers/{id}/files` | GET | List files/folders at path (`?path=/docs/`) |
| `/api/containers/{id}/files/{fileId}` | GET | Get file details + indexing status |
| `/api/containers/{id}/files/{fileId}` | DELETE | Delete file (cascades chunks/vectors) |
| `/api/containers/{id}/files/{fileId}/reindex-check` | GET | Check if file needs reindexing |

### Folder Operations

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/containers/{id}/folders` | POST | Create folder (`{ "path": "/docs/2026/" }`) |
| `/api/containers/{id}/folders?path=/docs/` | DELETE | Delete folder (cascades all contents) |

---

## Search Endpoints

### Simple Search (GET)

`GET /api/containers/{id}/search`

| Parameter | Default | Description |
|-----------|---------|-------------|
| `q` | (required) | Search query |
| `mode` | `Hybrid` | `Semantic` / `Keyword` / `Hybrid` |
| `topK` | `10` | Number of results (max 100) |
| `minScore` | from settings | Minimum similarity score 0.0-1.0 |
| `path` | -- | Restrict to folder subtree |

### Advanced Search (POST)

`POST /api/containers/{id}/search`

```json
{
  "query": "machine learning algorithms",
  "mode": "Hybrid",
  "topK": 20,
  "minScore": 0.6,
  "path": "/docs/",
  "filters": { "documentType": "pdf" }
}
```

### Search Response

```json
{
  "hits": [
    {
      "chunkId": "7f8e9d1c-...",
      "documentId": "3fa85f64-...",
      "content": "Machine learning is a subset of...",
      "score": 0.92,
      "metadata": { "fileName": "report.pdf", "chunkIndex": "5", "pageNumber": "12" }
    }
  ],
  "totalMatches": 1,
  "durationMs": 87
}
```

### Embedding Model Discovery

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/containers/{id}/search/models` | GET | Models with vectors in this container |
| `/api/settings/embedding-models` | GET | All models with vectors globally |

---

## Settings Endpoints

All require **Admin** role.

### Read / Update Settings

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/settings/{category}` | GET | Get settings for category |
| `/api/settings/{category}` | PUT | Update settings (live reload, no restart) |

**Categories:** `embedding`, `chunking`, `search`, `llm`, `upload`, `awssso`, `azuread`

### Test Connection

`POST /api/settings/test-connection`

```json
{
  "category": "Embedding",
  "settings": { "provider": "Ollama", "baseUrl": "http://localhost:11434", "model": "nomic-embed-text" },
  "timeoutSeconds": 10
}
```

**Supported categories:** `Embedding`, `Llm`, `AwsSso`, `AzureAd`, `CrossEncoder`

### Reindex

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/settings/reindex` | POST | Trigger re-embedding (fire-and-forget) |
| `/api/settings/reindex/status` | GET | Get queue depth (`{ "queueDepth": 12, "isActive": true }`) |

---

## Cloud Identity Endpoints

Base path: `/api/v1/auth/cloud` -- All require authentication.

### AWS (Device Authorization Flow)

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/v1/auth/cloud/aws/device-auth` | POST | Start device auth (returns user code + verification URL) |
| `/api/v1/auth/cloud/aws/device-auth/poll` | POST | Poll for completion (`{ "deviceCode": "..." }`) |

### Azure (OAuth2 + PKCE)

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/v1/auth/cloud/azure/connect` | GET | Redirect to Azure AD authorize |
| `/api/v1/auth/cloud/azure/callback` | GET | OAuth2 callback handler |

### Common

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/v1/auth/cloud/identities` | GET | List linked cloud identities |
| `/api/v1/auth/cloud/{provider}` | DELETE | Disconnect identity (`AWS` or `Azure`) |

---

## SignalR Hub

**URL:** `/hubs/ingestion` -- Auth required (JWT via `?access_token=<token>` or cookie).

```javascript
const connection = new signalR.HubConnectionBuilder()
  .withUrl("/hubs/ingestion?access_token=eyJ...")
  .build();

await connection.invoke("SubscribeToJob", "job-id");

connection.on("IngestionProgress", (update) => {
  // { jobId, state, currentPhase, percentComplete, errorMessage, startedAt, completedAt }
  console.log(`${update.currentPhase}: ${update.percentComplete}%`);
});

await connection.start();
```

**States:** `Pending` | `Processing` | `Completed` | `Failed`

**Phases:** `Parsing` | `Chunking` | `Embedding` | `Storing` | `Complete`

---

## MCP Server

**Endpoint:** `POST /mcp` -- Requires Agent API key via `X-Api-Key: cnp_<token>`.

| Tool | Required Parameters | Optional | Description |
|------|---------------------|----------|-------------|
| `container_create` | `name` | `description` | Create container |
| `container_list` | -- | -- | List containers |
| `container_delete` | `containerId` | -- | Delete empty container |
| `upload_file` | `containerId`, `fileName`, `content` (base64) | `path`, `strategy` | Upload file |
| `list_files` | `containerId` | `path` | List files/folders |
| `delete_file` | `containerId`, `fileId` | -- | Delete file |
| `search_knowledge` | `query`, `containerId` | `path`, `mode`, `topK`, `minScore` | Search container |

`containerId` accepts either a GUID or container name.

See [[MCP Integration]] for Claude Desktop setup.

---

## Batch Status

`GET /api/batches/{id}/status` -- Track upload batch progress.

---

## Error Codes

| Status | Description |
|--------|-------------|
| 400 | Invalid request parameters or body |
| 401 | Missing or invalid authentication |
| 403 | Insufficient role/permissions |
| 404 | Resource not found |
| 409 | Conflict (duplicate name, already revoked) |
| 413 | File exceeds max size |
| 415 | File type not allowed |
| 429 | Ingestion queue full |
| 500 | Unexpected server error |
| 503 | External service unreachable |
