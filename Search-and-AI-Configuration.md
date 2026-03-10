# Search and AI Configuration

This guide covers search modes, embedding providers, and LLM provider setup.

## Search Modes

| Mode | Description | Best For |
|------|-------------|----------|
| **Semantic** | Vector similarity using embeddings | Conceptual queries ("how does authentication work?") |
| **Keyword** | Full-text search using PostgreSQL tsvector | Exact terms ("API key configuration error") |
| **Hybrid** | Both combined with score fusion | Most queries (default, recommended) |

### Hybrid Search Pipeline

```
User Query
  |
  +-- Vector Search (cosine similarity via pgvector)
  |     Returns top-K by embedding similarity
  |
  +-- Keyword Search (PostgreSQL tsvector + GIN index)
  |     Returns top-K by ts_rank
  |
  +-- Score Fusion (Convex Combination or DBSF)
  |     Min-max normalizes inputs independently, then:
  |     score = alpha * normVector + (1 - alpha) * normKeyword
  |
  +-- (Optional) Cross-Encoder Reranking
  |     Rescores top results with query-chunk similarity model
  |
  +-- MinScore Filter -> AutoCut -> TopK Limit
        Returns final results
```

### Fusion Methods

Connapse offers two score fusion methods for hybrid search:

| Method | Description | When to Use |
|--------|-------------|-------------|
| **Convex Combination** (default) | Min-max normalizes each retriever's scores to [0,1], then alpha-weighted sum | General purpose, predictable behavior |
| **DBSF** | Distribution-Based Score Fusion — normalizes using mean ± 3σ instead of min-max | When outlier scores compress other results |

**Fusion Alpha** controls the balance between semantic and keyword results:
- `1.0` = semantic only (keyword hits score 0)
- `0.5` = equal weight (default)
- `0.0` = keyword only (semantic hits score 0)

### AutoCut

When enabled, AutoCut automatically trims results after the largest score gap, keeping only the top relevance cluster. Applied after MinScore filter, before TopK limit.

**How it works:**
1. Finds the two largest gaps between consecutive scores (sorted descending)
2. Only cuts if the largest gap is **meaningful** (>10% of total score range) **AND dominant** (>2× the second-largest gap)
3. Prevents false cuts on evenly-spaced score distributions

### Cross-Encoder Reranking

Cross-encoder models score (query, document) pairs directly, producing more accurate relevance rankings than fusion alone. All supported providers return [0,1] relevance scores used directly (no additional normalization).

| Provider | Example Model | Notes |
|----------|--------------|-------|
| **TEI** | `BAAI/bge-reranker-large` | Self-hosted via HuggingFace Text Embeddings Inference. Requires Base URL. |
| **Cohere** | `rerank-v3.5` | Cloud API. Requires API key. |
| **Jina** | `jina-reranker-v3` | Cloud API. Requires API key. |
| **Azure AI Foundry** | (deployment-specific) | Cloud API. Requires Base URL + API key. |

### Cross-Model Search

When you switch embedding models, existing vectors become incompatible with new queries. **Cross-Model Search** handles this:

- **Setting:** `EnableCrossModelSearch` in Search settings
- **Behavior:** When enabled and legacy vectors exist, Semantic mode auto-overrides to Hybrid
- **Why:** Keyword search is model-agnostic and covers documents with old vectors

Check which models have vectors: **Settings > Search** shows an embedding model summary table, or query the API:
```http
GET /api/settings/embedding-models
GET /api/containers/{id}/search/models
```

### Search Settings

Configure via **Settings > Search** in the Web UI or the API:

| Setting | Default | Description |
|---------|---------|-------------|
| Mode | `Hybrid` | Default search mode |
| TopK | `10` | Number of results returned |
| MinimumScore | `0` | Minimum similarity threshold (0.0-1.0). Set to 0 by default -- TopK is the primary result limiter. |
| FusionMethod | `ConvexCombination` | `ConvexCombination` or `DBSF` |
| FusionAlpha | `0.5` | Semantic weight for fusion (0.0 = keyword only, 1.0 = semantic only) |
| AutoCut | `false` | Trim results after largest score gap |
| Reranker | `None` | `None` or `CrossEncoder` |
| EnableCrossModelSearch | `false` | Auto-override to Hybrid when legacy vectors exist |
| CrossEncoderModel | -- | Model name for cross-encoder reranking |
| CrossEncoderProvider | `TEI` | `TEI`, `Cohere`, `Jina`, or `AzureAIFoundry` |
| CrossEncoderTopN | `0` | Results to rescore (0 = all) |
| CrossEncoderTimeoutSeconds | `30` | Reranker request timeout |

---

## Embedding Providers

Connapse supports three embedding providers. Configure in **Settings > Embedding**.

### Ollama (Default, Local)

| Setting | Default | Description |
|---------|---------|-------------|
| Provider | `Ollama` | -- |
| Base URL | `http://ollama:11434` | Ollama server URL |
| Model | `nomic-embed-text` | Embedding model name |
| Dimensions | `768` | Vector dimensions |
| Batch Size | `4` | Concurrent embedding requests |
| Timeout | `30` | Seconds per request |

**Setup:**
1. Start Ollama: `docker-compose --profile with-ollama up -d` or install locally
2. Pull a model: `ollama pull nomic-embed-text`
3. Configure in Settings > Embedding

**Popular models:** `nomic-embed-text` (768d), `all-minilm` (384d), `mxbai-embed-large` (1024d)

### OpenAI

| Setting | Default | Description |
|---------|---------|-------------|
| Provider | `OpenAI` | -- |
| API Key | -- | Your OpenAI API key |
| Model | `text-embedding-3-small` | Model name |
| Dimensions | `1536` | Vector dimensions (Matryoshka truncation supported for `text-embedding-3-*`) |

**Setup:**
1. Get an API key from [platform.openai.com](https://platform.openai.com)
2. Set Provider to `OpenAI`, enter API key and model
3. Click **Test Connection** to verify

**Models:** `text-embedding-3-small` (1536d, cheapest), `text-embedding-3-large` (3072d, highest quality)

> **Matryoshka truncation:** For `text-embedding-3-*` models, you can set a lower dimension (e.g., 512) to reduce storage while maintaining reasonable quality.

### Azure OpenAI

| Setting | Default | Description |
|---------|---------|-------------|
| Provider | `AzureOpenAI` | -- |
| Endpoint | -- | Azure OpenAI endpoint URL |
| API Key | -- | Azure OpenAI API key |
| Model / Deployment | -- | Deployment name |
| Dimensions | `1536` | Vector dimensions |

**Setup:**
1. Deploy an embedding model in Azure OpenAI Studio
2. Set Provider to `AzureOpenAI`, enter endpoint, API key, and deployment name
3. Click **Test Connection**

### Switching Embedding Models

When you change the embedding model:
1. Existing vectors become incompatible with new query vectors
2. You'll see a banner in Settings recommending re-embedding
3. Options:
   - **Re-Embed Now:** Triggers a reindex to re-embed all documents with the new model
   - **Skip -- Use Cross-Model Search:** Enables Hybrid fallback for old vectors

**Re-embedding via API:**
```http
POST /api/settings/reindex
GET  /api/settings/reindex/status   # { "queueDepth": 42, "isActive": true }
```

### Multi-Dimension Vector Support

Connapse supports mixed embedding dimensions:
- The vector column is unconstrained (no fixed dimension)
- Partial IVFFlat indexes are created per model when 10+ vectors exist
- Search queries filter by `model_id` and cast to the correct dimension

---

## LLM Providers

LLM providers power cross-encoder reranking. Configure in **Settings > LLM**.

### Ollama (Default, Local)

| Setting | Default | Description |
|---------|---------|-------------|
| Provider | `Ollama` | -- |
| Base URL | `http://ollama:11434` | Ollama server URL |
| Model | -- | LLM model name |

**Popular models:** `llama3.2`, `mistral`, `phi3`

### OpenAI

| Setting | Default | Description |
|---------|---------|-------------|
| Provider | `OpenAI` | -- |
| API Key | -- | OpenAI API key |
| Model | `gpt-4o-mini` | Model name |

### Azure OpenAI

| Setting | Default | Description |
|---------|---------|-------------|
| Provider | `AzureOpenAI` | -- |
| Endpoint | -- | Azure OpenAI endpoint |
| API Key | -- | Azure OpenAI API key |
| Model / Deployment | -- | Deployment name |

### Anthropic

| Setting | Default | Description |
|---------|---------|-------------|
| Provider | `Anthropic` | -- |
| API Key | -- | Anthropic API key |
| Model | `claude-sonnet-4-20250514` | Model name |

### Test Connection

For all providers, use **Test Connection** in the Settings page or the API:
```http
POST /api/settings/test-connection
{ "category": "Llm", "settings": { "provider": "OpenAI", "apiKey": "sk-...", "model": "gpt-4o-mini" } }
```

---

## Chunking Strategies

Configure in **Settings > Chunking**.

| Strategy | Description | Best For |
|----------|-------------|----------|
| **Semantic** | Embedding-similarity boundaries | Long-form prose, articles |
| **FixedSize** | Token-count chunks with overlap | General purpose, predictable size |
| **Recursive** | Split on paragraphs, then sentences, then words | Structured documents |

### Chunking Settings

| Setting | Default | Description |
|---------|---------|-------------|
| Strategy | `Semantic` | Default chunking strategy |
| MaxTokens | `512` | Maximum tokens per chunk |
| Overlap | `50` | Overlap tokens between chunks |
| SimilarityThreshold | `0.5` | Semantic chunker boundary threshold |

**Token counting:** Uses Tiktoken (cl100k_base tokenizer) for accurate counts.

---

## Supported File Formats

| Format | Extensions | Parser |
|--------|-----------|--------|
| PDF | `.pdf` | PdfPig |
| Word | `.docx` | OpenXML SDK |
| PowerPoint | `.pptx` | OpenXML SDK |
| Markdown | `.md` | Built-in |
| Plain text | `.txt` | Built-in |
| CSV | `.csv` | Built-in |
| JSON | `.json` | Built-in |
| XML | `.xml` | Built-in |
| YAML | `.yaml`, `.yml` | Built-in |

Configure allowed file types and max file size in **Settings > Upload**.
