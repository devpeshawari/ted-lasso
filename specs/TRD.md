# Prompt Reviewer Agent — Technical Requirements Document

**Status:** Draft
**Date:** 2026-02-07

---

## 1. System Overview

The Prompt Reviewer is a ReAct-based AI agent that performs a three-way analysis across the **Docs → Prompt → Code** chain. It checks whether documentation existed and was referenced, analyzes generated code for issues, classifies code changes (bug fix vs new feature vs refactor), and traces deficiencies back through the full  .

---

## 2. Architecture

```
┌──────────────┐   ┌─────────────┐   ┌──────────────┐   ┌─────────────────┐
│  Project     │   │   Prompt    │──>│  AI Model    │──>│  Generated Code │
│  Docs        │   │  (input)    │   │  (Claude,    │   │  (output)       │
│  (PRD, TRD,  │   │             │   │   GPT, etc)  │   │                 │
│  Features)   │   └──────┬──────┘   └──────────────┘   └────────┬────────┘
└──────┬───────┘          │                                       │
       │                  │                                       │
       │                  │    ┌──────────────────────┐           │
       │                  └───>│  PROMPT REVIEWER     │<──────────┘
       └──────────────────────>│  AGENT               │
                               │                      │
                               │  1. Check docs       │
                               │  2. Classify change  │
                               │  3. Analyze code     │
                               │  4. Trace to prompt  │
                               │  5. Trace to docs    │
                               │  6. Report findings  │
                               └──────────┬───────────┘
                                          │
                                  ┌───────▼───────┐
                                  │  Review Report │
                                  │  - Doc gaps    │
                                  │  - Code issues │
                                  │  - Prompt gaps │
                                  │  - Suggestions │
                                  └───────────────┘
```

---

## 3. Agent Components

### 3.1 Reasoning Engine
- Pattern: **ReAct** (Reasoning + Acting)
- Model: Claude or GPT-4 (TBD — must support tool use)
- May evolve into multi-agent (Code Analyst + Prompt Analyst + Reporter) in later versions

### 3.2 Tools Required

| Tool | Purpose |
|------|---------|
| `check_docs_exist(project_path)` | Scan for PRD, TRD, Feature List in SPECS folder |
| `check_doc_completeness(doc_path)` | Verify doc has required sections and content |
| `check_doc_referenced(prompt, docs)` | Detect if docs were referenced or used in the prompt |
| `get_file_history(file_path)` | Look up previous snapshot and compute diff against current content |
| `classify_change(original_prompt, new_prompt, diff, doc_findings)` | Classify change as bug fix, new feature, or refactor (doc findings help inform classification) |
| `prompt_fusion(old_prompt, new_prompt)` | Merge sequential prompts into a cumulative prompt that captures the full intent of the file |
| `analyze_code(code, language)` | Run static analysis on generated code |
| `compare_prompt_to_code(prompt, code, issues)` | LLM-based correlation of issues to prompt gaps |
| `generate_report(findings)` | Format the final review report |
| `search_memory(pattern)` | Look up past prompt issues |
| `store_finding(pattern, issue)` | Save new patterns for learning |

### 3.3 Memory Strategy

| Type | Strategy |
|------|----------|
| Short-Term | Prompt-code pair + analysis results in context |
| Long-Term (Structured) | SQLite for structured review history, querying, and aggregation |
| Long-Term (Semantic) | Vector DB for semantic search and pattern learning |

### 3.4 Input/Output

**Input:**
- Prompt (string)
- Generated code (string or file path)
- Language (string)
- Project path (to locate SPECS folder and snapshot store)
- Project conventions (optional, file path)

**Output:**
- Doc compliance report (docs exist? complete? referenced?)
- Change classification (new code / bug fix / feature / refactor)
- List of code issues with severity and category
- Mapping of each issue to prompt deficiency or doc gap
- Prompt quality score
- Suggested improved prompt

---

## 4. Key Technical Decisions

Detailed evaluations in the linked ARDs:

| Decision | ARD | Current Recommendation |
|----------|-----|----------------------|
| How to capture prompt-code pairs | [ARD-001](./ARD-001-capture-method.md) | Manual + Hooks + Git-based |
| How to store review data | [ARD-002](./ARD-002-storage-format.md) | JSON + SQLite + Vector DB (layered) |
| How to analyze code | [ARD-003](./ARD-003-code-analysis.md) | Hybrid (Static + LLM) |
| Open design challenges | [ARD-004](./ARD-004-open-design-challenges.md) | File movement, multi-project/user scope, context preservation |

---

## 5. Technology Stack (Proposed)

| Component | Technology | Reasoning |
|-----------|-----------|-----------|
| Agent framework | LangGraph or custom ReAct loop | Production-grade, flexible state management |
| LLM | Claude (Anthropic) | Team already uses Claude Code |
| Static analysis | ruff, mypy (Python); ESLint, TS (JavaScript) | Mature, open-source, well-supported |
| Storage (structured) | JSON files + SQLite | Zero setup for JSON, full SQL with SQLite |
| Storage (semantic) | Chroma | Local, open-source, easy setup |
| Language | Python | Primary language for agent frameworks |

---

## 6. Data Flow

```
1. INPUT
   Developer provides: prompt + code + language + project path

2. DOC CONTEXT CHECK
   → Scan project for SPECS/ folder
   → Check: Do PRD, TRD, Feature List exist?
   → Check: Are they complete (required sections present)?
   → Check: Were they referenced in the prompt?
   → Output: Doc compliance findings

3. CHANGE CLASSIFICATION
   → Is this a new file or modification to existing?
   ├── New file → Treat as new prompt-code pair
   └── Modified file → Look up previous snapshot + compute diff
       → Was previous version AI-generated? (check snapshot store)
       → Classify: Bug Fix | New Feature | Refactor
       → If Bug Fix → trace back to original prompt deficiency

4. CODE ANALYSIS (Static tools then LLM)
   → Static analysis: linting, type checking, security scan
   → LLM analysis: logic errors, missing features, architectural issues

5. FULL-CHAIN CORRELATION
   → Map code issues to prompt gaps (Prompt → Code)
   → Map prompt gaps to doc gaps (Docs → Prompt)
   → "This code has no error handling because the prompt didn't
      specify it, and the TRD doesn't exist to provide technical
      requirements"

6. REPORT GENERATION
   → Structured report: doc compliance, change classification,
     code issues, prompt gaps, doc gaps, score, improved prompt
   → Stored for future reference

7. PATTERN LEARNING
   → Store prompt-issue patterns in vector DB
   → Retrieve similar past patterns for richer feedback
```

---

## 7. Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| Review latency | < 30 seconds |
| Cost per review | < $0.10 (LLM API costs) |
| Availability | Local tool, no server dependency |
| Languages supported | Python first, then JavaScript/TypeScript |

---

## 8. Claude Code Hook Integration

This section documents how the Prompt Reviewer receives data from Claude Code via hooks.

### 8.1 Hook Configuration

Configured in the project's `.claude/settings.json` (committed to git, shared across team):

```json
{
  "hooks": {
    "postToolUse": [
      {
        "matcher": "Write|Edit",
        "command": "python /path/to/prompt-review-hook.py"
      }
    ]
  }
}
```

- **Event**: `PostToolUse` — fires after Claude Code writes or edits a file
- **Matcher**: `Write|Edit` — only triggers on file creation/modification, not reads or searches
- **Delivery**: Hook receives JSON via **stdin**

### 8.2 Hook Data Schema

**On a Write (new file or full overwrite):**
```json
{
  "session_id": "abc123",
  "transcript_path": "/home/user/.claude/projects/.../transcript.jsonl",
  "cwd": "/home/user/my-project",
  "hook_event_name": "PostToolUse",
  "tool_name": "Write",
  "tool_input": {
    "file_path": "/home/user/my-project/src/api/users.py",
    "content": "def fetch_user(id):\n    ..."
  },
  "tool_response": { ... },
  "tool_use_id": "xyz789"
}
```

**On an Edit (partial modification):**
```json
{
  "tool_name": "Edit",
  "tool_input": {
    "file_path": "/home/user/my-project/src/api/users.py",
    "old_string": "def fetch_user(id):",
    "new_string": "def fetch_user(id: int) -> dict:",
    "replace_all": false
  }
}
```

### 8.3 Data Extraction Map

| Data We Need | Source | How to Extract |
|-------------|--------|---------------|
| **Code content** (Write) | `tool_input.content` | Direct field access |
| **Code change** (Edit) | `tool_input.old_string` / `tool_input.new_string` | Direct field access |
| **File path** | `tool_input.file_path` | Direct field access |
| **Project directory** | `cwd` | Direct field access (used to locate SPECS/ folder) |
| **The prompt** | `transcript_path` | Parse JSONL file, find last user message |
| **Conversation history** | `transcript_path` | Parse full JSONL file |
| **Session ID** | `session_id` | Direct field access (for linking reviews to sessions) |

### 8.4 Prompt Extraction from Transcript

The prompt is NOT directly in the hook data. It must be parsed from the transcript file:

```python
import json

def extract_prompt(transcript_path):
    """Read the transcript JSONL and return the most recent user prompt."""
    user_messages = []
    with open(transcript_path) as f:
        for line in f:
            msg = json.loads(line)
            if msg.get("role") == "user":
                user_messages.append(msg["content"])
    return user_messages[-1] if user_messages else ""
```

### 8.5 Team Deployment

Since `.claude/settings.json` lives in the project repo:
1. Developer clones the repo — hooks are already configured
2. The hook script path must be accessible (bundled in the repo or installed as a package)
3. The agent must be reachable (localhost or server depending on deployment)
4. Zero per-developer setup beyond cloning the repo

---

## 9. Related Documents

- **[AGENT-WORKFLOW.md](./AGENT-WORKFLOW.md)** — Detailed step-by-step execution flows for each phase

---

*Technical details will be refined as ARD decisions are finalized and implementation begins.*
