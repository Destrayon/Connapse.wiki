# Connectors Guide

Connapse uses **Connectors** to interface with different storage backends. A **Container** is a logical knowledge base; a **Connector** is the technology that backs it.

## Overview

| Type | Config Required | Live Watch | Sync | Use Case |
|------|----------------|------------|------|----------|
| **MinIO** | No (global) | Polling (5 min) | Yes | Default -- self-hosted S3-compatible storage |
| **Filesystem** | `rootPath` | FileSystemWatcher | No (auto) | Local directories, shared drives |
| **S3** | `bucketName`, `region` | Polling (5 min) | Yes | AWS S3 buckets (IAM-only) |
| **AzureBlob** | `storageAccountName`, `containerName` | Polling (5 min) | Yes | Azure Blob Storage (managed identity) |
| **InMemory** | None | None | No | Ephemeral short-term RAG / agent working memory |

---

## MinIO (Default)

MinIO is the default connector. It uses globally configured storage settings -- no per-container configuration needed.

**How it works:**
- Single S3 client shared across all MinIO containers
- Files stored with per-container key prefixes
- Background polling detects remote changes every 5 minutes

**Setup:**
1. MinIO runs automatically via Docker Compose
2. Configure MinIO endpoint, access key, and secret key in **Settings > Storage**
3. Create a container with no connector type (defaults to MinIO)

**Create via API:**
```http
POST /api/containers
{ "name": "my-knowledge-base" }
```

**Create via CLI:**
```bash
connapse container create my-knowledge-base --description "My KB"
```

---

## Filesystem

The Filesystem connector watches a local directory for changes in real time using `FileSystemWatcher`.

### Configuration

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `rootPath` | Yes | -- | Absolute path to the watched directory |
| `includePatterns` | No | `[]` (all files) | Glob patterns for files to include |
| `excludePatterns` | No | `[]` | Glob patterns for files to exclude |
| `allowDelete` | No | `true` | Allow deleting files through the UI |
| `allowUpload` | No | `true` | Allow uploading files through the UI |
| `allowCreateFolder` | No | `true` | Allow creating folders through the UI |

### How Live Watch Works

1. `FileSystemWatcher` monitors the root path for Created, Changed, Deleted, Renamed events
2. Events are debounced with a **750ms** quiet period (prevents duplicate processing)
3. New external files are automatically ingested; UI uploads are skipped (the upload endpoint owns them)
4. Changed files are re-ingested unless already Pending/Queued/Processing
5. Deleted files have their documents and chunks removed from the database
6. Renamed files reuse the original document ID
7. A full rescan runs every **5 minutes** as a safety net

**Glob matching:** Patterns match against filename only (not full path). Supports `*` (any characters) and `?` (single character). Case-insensitive.

### Example

```http
POST /api/containers
{
  "name": "local-docs",
  "connectorType": "Filesystem",
  "connectorConfig": "{\"rootPath\":\"C:\\\\Documents\\\\Knowledge\",\"includePatterns\":[\"*.pdf\",\"*.docx\"],\"excludePatterns\":[\"*.tmp\"]}"
}
```

> **Note:** Filesystem containers do not support manual sync -- the live watcher handles everything automatically.

---

## S3

The S3 connector reads from AWS S3 buckets using IAM credentials only -- no access keys are stored.

### Configuration

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `bucketName` | Yes | -- | S3 bucket name |
| `region` | Yes | `us-east-1` | AWS region |
| `prefix` | No | -- | Key prefix to scope access within the bucket |
| `roleArn` | No | -- | IAM role ARN for cross-account access via STS AssumeRole |

### Authentication

Uses `DefaultAWSCredentials` -- IAM roles, environment variables, or instance profiles. No stored access keys.

### How Sync Works

- Background polling every **5 minutes** compares remote files against the database
- First poll detects creates and deletes
- Subsequent polls also detect changes (LastModified/SizeBytes differences)
- New files are pre-registered as "Pending" in the database (visible in UI immediately)
- On-demand sync: `POST /api/containers/{id}/sync`

### Cross-Account Access

Set `roleArn` to assume a role in another AWS account. The connector uses STS `AssumeRole` to get temporary credentials.

### Example

```http
POST /api/containers
{
  "name": "s3-knowledge",
  "connectorType": "S3",
  "connectorConfig": "{\"bucketName\":\"company-knowledge\",\"region\":\"us-east-1\"}"
}
```

### Test Before Creating

```http
POST /api/containers/test-connection
{
  "connectorType": "S3",
  "connectorConfig": "{\"bucketName\":\"company-knowledge\",\"region\":\"us-east-1\"}",
  "timeoutSeconds": 15
}
```

> **Cloud identity:** Users must link their AWS identity on their Profile page to access S3 containers. See [[AWS-SSO-Setup]].

---

## Azure Blob

The Azure Blob connector reads from Azure Blob Storage using managed identity -- no connection strings stored.

### Configuration

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `storageAccountName` | Yes | -- | Azure Storage account name |
| `containerName` | Yes | -- | Blob container name |
| `prefix` | No | -- | Blob prefix to scope access |
| `managedIdentityClientId` | No | -- | Client ID for user-assigned managed identity |

### Authentication

Uses `DefaultAzureCredential` -- managed identity, Azure CLI, environment variables. For user-assigned managed identities, set `managedIdentityClientId`.

### How Sync Works

Same as S3 -- 5-minute background polling + on-demand sync endpoint.

### Example

```http
POST /api/containers
{
  "name": "azure-knowledge",
  "connectorType": "AzureBlob",
  "connectorConfig": "{\"storageAccountName\":\"companydata\",\"containerName\":\"knowledge\"}"
}
```

### Test Before Creating

```http
POST /api/containers/test-connection
{
  "connectorType": "AzureBlob",
  "connectorConfig": "{\"storageAccountName\":\"companydata\",\"containerName\":\"knowledge\"}",
  "timeoutSeconds": 15
}
```

> **Note:** `DefaultAzureCredential` tries multiple authentication methods sequentially, so the first connection test may take longer than expected.

> **Cloud identity:** Users must link their Azure identity on their Profile page to access Azure Blob containers. See [[Azure-AD-Setup]].

---

## InMemory (Ephemeral)

The InMemory connector stores files in process memory. Chunks and vectors are stored in PostgreSQL with `is_ephemeral = true` and cleaned on application startup.

**Use case:** Dynamic short-term RAG, agent working memory, temporary document analysis.

**Behavior:**
- Files exist only in memory (not persisted to disk or object storage)
- Full ingestion pipeline and search quality preserved within a session
- All data cleaned on application restart
- No background sync or live watch

---

## Per-Container Settings

Each container can override global settings for chunking, embedding, search, and upload.

**Override hierarchy** (highest priority wins):
1. Container-specific overrides
2. Global database settings (Settings page)
3. Application defaults (`appsettings.json`)

### Endpoints

```http
GET  /api/containers/{id}/settings   # Current overrides (null = using global)
PUT  /api/containers/{id}/settings   # Save overrides
```

### Example -- Override Embedding Model

```json
PUT /api/containers/{id}/settings
{
  "embedding": {
    "provider": "OpenAI",
    "model": "text-embedding-3-small",
    "dimensions": 1536
  }
}
```

**Override categories:** `chunking`, `embedding`, `search`, `upload`

> **Warning:** Changing the embedding model for a container with indexed documents will degrade search quality until all documents are re-embedded. Use the reindex endpoint to trigger re-embedding.

---

## Connection Testing

Test cloud connector configurations before creating a container:

```http
POST /api/containers/test-connection
{
  "connectorType": "S3",
  "connectorConfig": "{ ... }",
  "timeoutSeconds": 15
}
```

**What gets tested:**
- **S3:** `ListObjectsV2` with MaxKeys=5 -- verifies bucket and credentials
- **AzureBlob:** `GetBlobsAsync` with limit of 5 -- verifies container and identity
- **MinIO:** `ListBuckets` + bucket existence check -- verifies endpoint and credentials

Filesystem doesn't need connection tests.

---

## Background Sync

The `ConnectorWatcherService` manages file change detection for all containers.

**Filesystem:** Real-time `FileSystemWatcher` with 750ms debounce + 5-minute rescan safety net.

**Cloud (S3, AzureBlob, MinIO):** 5-minute polling loop that:
1. Lists all remote files via `ListFilesAsync`
2. Compares against database and in-memory snapshot
3. Detects creates, deletes, and changes (after first poll)
4. Pre-registers new files as "Pending" in the database
5. Enqueues ingestion jobs for new/changed files
6. Removes deleted documents from the database

**On-demand sync:**
```http
POST /api/containers/{id}/sync
```

**Startup behavior:** All existing containers start watching/polling automatically.
