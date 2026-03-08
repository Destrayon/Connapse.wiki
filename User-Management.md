# User Management, Settings, and Troubleshooting

## User Management

### First-Time Setup

On a fresh install with no users:
1. Visit the login page -- it automatically shows an **admin account creation form**
2. The first user becomes the system admin (`IsSystemAdmin = true`, Admin role)

Alternatively, seed the admin account via environment variables:
```bash
CONNAPSE_ADMIN_EMAIL=admin@example.com
CONNAPSE_ADMIN_PASSWORD=YourSecurePassword123!
```

### Invite-Only Registration

After the first admin is created, all subsequent users are invite-only:

1. Admin navigates to `/admin/users`
2. Creates an invitation with a target role (Viewer, Editor, or Admin)
3. A unique invite link is generated (SHA-256 hashed token, 7-day expiry)
4. Invited user visits `/register?token=<token>` to set their password

There is no public registration -- `/register` requires a valid token.

### Roles and Permissions

| Role | Can Browse/Search | Can Upload/Delete | Can Manage Settings | Can Manage Users |
|------|-------------------|-------------------|---------------------|------------------|
| **Viewer** | Yes | No | No | No |
| **Editor** | Yes | Yes | No | No |
| **Admin** | Yes | Yes | Yes | Yes |
| **Agent** | MCP only | MCP only | No | No |

**Assigning roles (Admin):**
```http
PUT /api/v1/auth/users/{id}/roles
{ "roles": ["Editor"] }
```

### Cloud Identities

Users can link one cloud identity per provider on their **Profile** page:
- **AWS:** IAM Identity Center device authorization flow (see [[AWS-SSO-Setup]])
- **Azure:** OAuth2 authorization code + PKCE (see [[Azure-AD-Setup]])

Cloud identities enable access to S3 and Azure Blob containers with scope enforcement.

---

## Settings Reference

All settings are configurable via the **Settings** page (Admin role required) or the API. Changes take effect immediately -- no restart needed.

### Settings Hierarchy

Priority (highest wins):
1. **Container overrides** (per-container)
2. **Database** (Settings page)
3. **Environment variables**
4. **appsettings.json** (defaults)

### Embedding Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `Provider` | `Ollama` | `Ollama`, `OpenAI`, or `AzureOpenAI` |
| `BaseUrl` | `http://ollama:11434` | Provider endpoint |
| `Model` | `nomic-embed-text` | Model name or deployment |
| `Dimensions` | `768` | Vector dimensions |
| `ApiKey` | -- | API key (OpenAI / Azure OpenAI) |
| `BatchSize` | `4` | Concurrent embedding requests |
| `Timeout` | `30` | Request timeout in seconds |

### Chunking Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `Strategy` | `Semantic` | `Semantic`, `FixedSize`, or `Recursive` |
| `MaxTokens` | `512` | Maximum tokens per chunk |
| `Overlap` | `50` | Overlap tokens between chunks |
| `SimilarityThreshold` | `0.5` | Boundary detection threshold (Semantic only) |

### Search Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `Mode` | `Hybrid` | `Semantic`, `Keyword`, or `Hybrid` |
| `TopK` | `10` | Default results per search |
| `MinimumScore` | `0.5` | Similarity threshold (0.0-1.0) |
| `RerankerStrategy` | `RRF` | `RRF` or `CrossEncoder` |
| `EnableCrossModelSearch` | `false` | Override Semantic to Hybrid for legacy vectors |

### LLM Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `Provider` | `Ollama` | `Ollama`, `OpenAI`, `AzureOpenAI`, or `Anthropic` |
| `BaseUrl` | `http://ollama:11434` | Provider endpoint |
| `Model` | -- | Model name or deployment |
| `ApiKey` | -- | API key |
| `Temperature` | `0.7` | Generation temperature |
| `MaxTokens` | `2048` | Max tokens per completion |

### Upload Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `MaxFileSizeMb` | `50` | Maximum file size in MB |
| `AllowedExtensions` | `.pdf,.docx,.pptx,.md,.txt,.csv,.json,.xml,.yaml,.yml` | Allowed file types |
| `ConcurrentIngestions` | `4` | Parallel ingestion workers |

### AWS SSO Settings

| Setting | Required | Description |
|---------|----------|-------------|
| `IssuerUrl` | Yes | AWS access portal URL |
| `Region` | Yes | IAM Identity Center region |

See [[AWS-SSO-Setup]] for detailed configuration.

### Azure AD Settings

| Setting | Required | Description |
|---------|----------|-------------|
| `ClientId` | Yes | App registration client ID |
| `TenantId` | Yes | Azure AD directory (tenant) ID |
| `ClientSecret` | Yes | App registration client secret |

See [[Azure-AD-Setup]] for detailed configuration.

### Environment Variable Overrides

Settings can be overridden via environment variables using the .NET configuration naming convention:

```bash
# Database connection
ConnectionStrings__DefaultConnection=Host=localhost;Database=connapse;...
ConnectionStrings__IdentityConnection=Host=localhost;Database=connapse;...

# JWT secret (required for production)
Identity__Jwt__Secret=your-64-byte-base64-secret

# Admin seeding
CONNAPSE_ADMIN_EMAIL=admin@example.com
CONNAPSE_ADMIN_PASSWORD=YourSecurePassword123!

# MinIO
Storage__Endpoint=minio:9000
Storage__AccessKey=minioadmin
Storage__SecretKey=minioadmin

# Embedding provider override
Embedding__Provider=OpenAI
Embedding__ApiKey=sk-...
Embedding__Model=text-embedding-3-small
```

---

## Troubleshooting

### Application Won't Start

**"Connection refused" to PostgreSQL:**
- Verify PostgreSQL is running: `docker ps | grep postgres`
- Check connection string: `ConnectionStrings__DefaultConnection`
- Ensure pgvector extension is installed

**"Connection refused" to MinIO:**
- Verify MinIO is running: `docker ps | grep minio`
- Check `Storage__Endpoint`, `Storage__AccessKey`, `Storage__SecretKey`

**Migrations fail:**
- Run manually: `dotnet ef database update --project src/Connapse.Web`
- Check that the database user has CREATE TABLE permissions

### Search Returns No Results

1. **Check embeddings are configured:** Settings > Embedding > Test Connection
2. **Check documents are indexed:** File status should be "Ready" (not "Pending" or "Failed")
3. **Check minimum score:** Lower `MinimumScore` in Settings > Search (default 0.5 may be too high for some models)
4. **Check the right container:** Search is always scoped to a single container
5. **Check cross-model search:** If you switched embedding models, enable `EnableCrossModelSearch` or re-embed

### Ingestion Fails

**"Embedding service unavailable":**
- Verify Ollama/OpenAI/Azure OpenAI is reachable
- Test connection in Settings > Embedding

**File stuck in "Pending":**
- Check ingestion worker logs for errors
- Verify the file type is in the allowed extensions list
- Check queue depth: `GET /api/settings/reindex/status`

**"413 Entity Too Large":**
- Increase `MaxFileSizeMb` in Settings > Upload

### Authentication Issues

**Can't log in (first time):**
- If no users exist, the login page should show a setup form
- If using env vars, check `CONNAPSE_ADMIN_EMAIL` and `CONNAPSE_ADMIN_PASSWORD`

**PAT not working:**
- Send as `X-Api-Key: cnp_<token>` header
- Check the token hasn't been revoked: `GET /api/v1/auth/pats`
- PATs are case-sensitive

**JWT expired:**
- Use the refresh endpoint: `POST /api/v1/auth/token/refresh`
- Access tokens expire in 60-90 minutes

### Cloud Identity Issues

See [[AWS-SSO-Setup]] and [[Azure-AD-Setup]] for provider-specific troubleshooting.

### Performance

**Slow search:**
- Check if cross-encoder reranking is enabled (adds 200-500ms)
- Reduce `TopK` for faster results
- Ensure pgvector indexes exist (auto-created when 10+ vectors per model)

**Slow ingestion:**
- Increase `ConcurrentIngestions` in Upload settings
- Use a faster embedding provider (OpenAI is typically faster than local Ollama)
- Check Ollama GPU acceleration is working

**High memory usage:**
- Large PDF files are fully loaded during parsing
- Reduce `BatchSize` in Embedding settings
- Consider splitting very large documents before upload
