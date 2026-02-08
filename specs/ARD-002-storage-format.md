# ARD-002: Storage Format for Prompt-Code Pairs

**Status:** Proposed
**Date:** 2026-02-07
**Decision:** Pending

---

## Context

Once we capture prompt-code pairs (see ARD-001), we need to store them in a format that supports:

1. **Retrieval** — The Prompt Reviewer agent needs to read pairs for analysis
2. **Search** — Finding similar past prompts/issues for pattern detection
3. **Aggregation** — Team-level reports on prompt quality trends
4. **Durability** — Data persists across sessions and survives restarts
5. **Simplicity** — Easy to set up

The storage choice affects what kind of memory (short-term vs long-term) the agent can use and how the system evolves.

---

## Options Evaluated

### Option A: JSON Files (Flat File Storage)

**How it works:** Store each prompt-code pair as a JSON file in a designated directory.

**Structure:**
```
data/reviews/
├── 2026-02-07_001.json
├── 2026-02-07_002.json
└── ...
```

**Schema:**
```json
{
  "id": "uuid",
  "timestamp": "2026-02-07T10:30:00Z",
  "prompt": "Write a function to fetch user data...",
  "generated_code": "def fetch_user(id): ...",
  "file_path": "src/api/users.py",
  "language": "python",
  "review": {
    "issues": [...],
    "prompt_gaps": [...],
    "score": 4,
    "improved_prompt": "..."
  }
}
```

| Pros | Cons |
|------|------|
| Zero infrastructure — just files | No search capability (must scan all files) |
| Human-readable, easy to inspect | Slow at scale (100+ files) |
| Version controllable with git | No relationships between records |
| Simple to implement | No aggregation without custom code |
| Easy to backup and share | Concurrent access issues |

**Best for:** Small teams, quick prototyping, easy inspection
**Scales to:** ~500 records before performance degrades

---

### Option B: SQLite Database

**How it works:** Store pairs in a local SQLite database. Single file, no server needed, full SQL query support.

**Schema:**
```sql
CREATE TABLE reviews (
  id TEXT PRIMARY KEY,
  timestamp DATETIME,
  prompt TEXT,
  generated_code TEXT,
  file_path TEXT,
  language TEXT,
  score INTEGER,
  improved_prompt TEXT
);

CREATE TABLE issues (
  id TEXT PRIMARY KEY,
  review_id TEXT REFERENCES reviews(id),
  description TEXT,
  severity TEXT,
  category TEXT,
  prompt_gap TEXT
);
```

| Pros | Cons |
|------|------|
| No server needed — single file database | No semantic search (text only, no embeddings) |
| Full SQL query support — aggregation, filtering | Requires SQL knowledge for complex queries |
| Fast reads and writes | Binary file — not human-readable |
| Handles concurrency better than flat files | Not version-controllable with git |
| Built into Python (sqlite3 module) | Schema migrations needed as structure evolves |
| Scales well for structured data | |

**Best for:** Structured data, reporting and analytics
**Scales to:** Millions of records

---

### Option C: Vector Database (Chroma / FAISS)

**How it works:** Store prompt-code pairs as embeddings in a vector database. Enables semantic search — find similar prompts even if wording is different.

**How it works in practice:**
```python
# Store
vectordb.add_texts(
    texts=["Write a function to fetch user data from API"],
    metadatas=[{"code": "def fetch_user...", "score": 4, "issues": "..."}]
)

# Search — finds semantically similar prompts
results = vectordb.similarity_search(
    "Create a method to get customer info from the backend"
)
# Returns the "fetch user data" entry because meaning is similar
```

| Pros | Cons |
|------|------|
| Semantic search — find similar prompts by meaning | More complex setup |
| Powers the agent's long-term memory | Requires embedding model (cost per embedding) |
| Find patterns across differently-worded prompts | Not great for structured queries or aggregation |
| Essential for "learning from past reviews" feature | Data not human-readable |
| Can be local (Chroma) or cloud (Pinecone) | Overhead for small datasets |
| | Embedding quality affects search quality |

**Best for:** Learning and pattern detection, long-term memory
**Scales to:** Millions of vectors

---

### Option D: Structured Markdown Logs

**How it works:** Append each review to a markdown log file. One file per day/week. Human-readable documentation of all reviews.

**Structure:**
```markdown
# Reviews — 2026-02-07

## Review #001 — 10:30 AM
**Prompt:** Write a function to fetch user data
**File:** src/api/users.py
**Score:** 4/10

### Issues Found
- No error handling (Critical)
- Hardcoded URL (Warning)

### Prompt Gaps
- Missing: error handling requirements
- Missing: configuration context

### Improved Prompt
> Write a Python function to...

---

## Review #002 — 11:45 AM
...
```

| Pros | Cons |
|------|------|
| Most human-readable format | No programmatic search or querying |
| Great for team documentation and knowledge sharing | Slow to parse at scale |
| Version controllable with git | No relationships between records |
| Can be browsed in any text editor or IDE | Manual parsing needed for the agent |
| Good for team reviews and retrospectives | Doesn't support long-term memory |
| | Concurrent writing is messy |

**Best for:** Documentation, team knowledge sharing, supplements other storage
**Scales to:** ~100 entries per file before readability drops

---

## Comparison Matrix

| Criteria | JSON Files | SQLite | Vector DB | Markdown Logs |
|----------|:---------:|:------:|:---------:|:------------:|
| **Setup effort** | Very Low | Low | Medium | Very Low |
| **Human-readable** | Yes | No | No | Best |
| **Search capability** | None | SQL (exact) | Semantic | None |
| **Aggregation** | No | Yes (SQL) | No | No |
| **Agent memory support** | Basic | Good | Best | No |
| **Git-friendly** | Yes | No | No | Yes |
| **Scale** | Small | Large | Large | Small |
| **Infrastructure** | None | None | Embedding model | None |

---

## Recommended Approach: Layered Storage

No single option covers all needs. The recommended approach layers them:

| Layer | Storage | Purpose |
|-------|---------|---------|
| **Basic** | JSON Files | Simple, get started fast, inspect results easily |
| **Structured** | SQLite | Querying, aggregation, team analytics |
| **Semantic** | SQLite + Vector DB | Semantic search, long-term learning, pattern detection |
| **All layers** | Markdown Logs (optional) | Supplementary — for human review and team sharing |

The key insight: start with JSON files for the MVP. When you need to query across reviews, add SQLite. When you need the agent to "learn" from past reviews, add a vector database alongside.

---

## Content-Addressable Snapshot Store

Regardless of which storage layer is active, every Write/Edit captured by the hook produces a **snapshot record**. This is the fundamental unit of storage — inspired by how git tracks content by hash rather than by file path.

### Snapshot Record

| Field | Purpose |
|-------|---------|
| `content_hash` | SHA-256 of the code content — primary identity key |
| `file_path` | Where the file lives at the time of the snapshot |
| `prompt` | The prompt that generated this code (extracted from transcript) |
| `cumulative_prompt` | The merged prompt representing the file's full intent (see below) |
| `timestamp` | When this snapshot was created |
| `parent` | Previous snapshot of this file (if any) — creates a history chain |
| `session_id` | Claude Code session that produced this change |
| `status` | `active`, `stale`, or `orphaned` |

### Why Content Hash as Identity

The `content_hash` (not `file_path`) is the primary identity. This means:

- **File moves are detected automatically.** Same hash at a new path + old path gone = move.
- **No dependency on git at hook time.** We only need our own store + the filesystem.
- **Staleness is checkable instantly.** Hash the current file on disk, compare to latest snapshot — if different, the snapshot is stale.

### How Snapshots Map to Storage Layers

| Layer | What gets stored |
|-------|-----------------|
| **JSON** | Each snapshot is a JSON file (one per Write/Edit event) |
| **SQLite** | Snapshots table with indexes on `content_hash`, `file_path`, and `session_id` |
| **Vector DB** | Prompt text from snapshots embedded for semantic search |

### Snapshot Status

Before using a snapshot as context for a new review, its status is verified:

| Status | Meaning | Action |
|--------|---------|--------|
| `active` | Content hash matches current file on disk | Use as context |
| `stale` | File exists but content has diverged | Don't use as code context (still useful for analytics) |
| `orphaned` | File no longer exists at this path | Don't use as code context |

### Cumulative Prompt (Prompt Fusion)

A file often evolves through multiple AI-generated changes. Each change has its own prompt, but no single prompt captures the full picture. The `cumulative_prompt` field solves this by maintaining a fused prompt that represents the file's complete intent.

| Scenario | How `cumulative_prompt` is set |
|----------|-------------------------------|
| **New file** (no parent snapshot) | `cumulative_prompt` = `prompt` (they're the same) |
| **Feature addition** (extends existing AI code) | `cumulative_prompt` = result of `prompt_fusion(parent's cumulative_prompt, new prompt)` |
| **Bug fix** (corrects existing AI code) | `cumulative_prompt` stays the same as parent's (bug fix is a correction, not new intent) |
| **Refactor** (same behavior, different structure) | `cumulative_prompt` stays the same as parent's |

The cumulative prompt is what future reviews compare against when evaluating whether the code fulfills its intended purpose.

---

## Decision

**Pending** — Awaiting team evaluation.

---

## References
- [SPEC.md](./SPEC.md) — Prompt Reviewer Agent specification
- [ARD-001](./ARD-001-capture-method.md) — Capture method decision (affects what data is available to store)
- [ARD-004](./ARD-004-open-design-challenges.md) — Design challenges that led to the snapshot store approach
