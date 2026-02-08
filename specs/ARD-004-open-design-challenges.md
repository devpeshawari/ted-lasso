# ARD-004: Open Design Challenges (Brainstorming)

**Status:** Open Discussion
**Date:** 2026-02-07

---

## Purpose

This document captures unresolved design challenges that have surfaced during the Prompt Reviewer design process. These are hard problems that don't have clear answers yet — they need to be thought through before implementation begins.

This is a living brainstorming document. Problems, sub-questions, and potential approaches will be added as the design evolves.

---

## Challenge 1: Code Restructuring & File Movement

### The Problem

Our prompt-to-code mapping relies on `file_path` as the primary key to link prompts to the code they generated. But code gets restructured constantly:

- Files get **renamed** (`utils.py` → `helpers.py`)
- Files get **moved** (`src/utils.py` → `src/common/utils.py`)
- Directories get **reorganized** (entire folder structures change)
- Functions get **extracted** from one file into another
- Files get **merged** or **split**

In all these cases, the logic and functions stay the same — but our stored `file_path` is now wrong. The mapping is broken.

### Sub-Problems

- **Move detection:** How do we distinguish a file move (same content, new path) from a delete + create (genuinely different file)? Git can detect renames, but only if committed.
- **Record updates:** When a file moves, do we update all historical records to point to the new path? Or keep old records as-is and just link them?
- **Function-level splits:** If `users.py` had 5 functions and gets split into `user_fetch.py` and `user_update.py`, how do we track which prompt generated which function across the split?
- **Refactor classification:** A restructure changes files but not behavior. This is a refactor. But our change classification might see it as "new file" if the path is new. How do we avoid false classifications?

### Critical Constraint: No Git at Hook Time

When our PostToolUse hook fires, the code has been **written to disk but not committed**. This means:
- `git log --follow` won't detect renames — it only works on committed history
- `git diff --name-status` won't show renames for uncommitted changes reliably
- Any git-based move detection is only available **retroactively** (after the developer commits), which is too late for real-time review

This rules out git as a real-time move detection mechanism. We need an approach that works at the moment the hook fires, using only what we have: the file path, the code content, and our own stored records.

### Open Questions

- [ ] Should we track at the file level or the function/class level?
- [ ] Should we use content hashing to identify "same code, different path"?
- [ ] Do we need a manual "link" command where a developer says "this file was moved from X to Y"?
- [ ] Can we reconcile moves retroactively after commit, as a background process?

### Potential Approaches (To Be Evaluated)

- **Content hash tracking:** Hash the code content. When a Write arrives, check if the same hash exists at a different (now-deleted) path. If yes, it's a move. Works at hook time — no git needed.
- **Function-level identity:** Track by function/class signatures instead of file paths. When code appears at a new path, extract signatures and match against known records. Functions survive moves.
- **Deferred reconciliation:** At hook time, treat the new path as new. Later (post-commit or on a schedule), use `git log --follow` to retroactively link records across renames. Accurate but delayed.
- **Hybrid identity:** content_hash + function_signatures as the primary identity, file_path as a convenience field. If the identity matches but path differs, flag as move.

### Proposed Solution: Content-Addressable Snapshot Store

Inspired by how git works internally. Git identifies content by its hash, not by its file path. We apply the same principle — but lighter, since we don't need to store full content.

**How it works:** Every time the PostToolUse hook fires on a Write/Edit, we create a snapshot record:

| Field | Purpose | Git analogy |
|-------|---------|-------------|
| `content_hash` | SHA-256 of the code content — the identity | Blob |
| `file_path` | Where the file lives right now | Tree entry |
| `prompt` | Extracted from transcript | Commit message |
| `timestamp` | When this snapshot was created | Commit timestamp |
| `parent` | Previous snapshot of this file (if any) | Parent commit |
| `session_id` | From hook data | Author |

**Why it works at hook time:** We only use our own stored records + the filesystem. No git dependency. No commits needed.

**Move detection at hook time:**
1. Write arrives at a new path (e.g., `helpers.py`)
2. Hash the content → `abc123`
3. Check our snapshot store: does hash `abc123` exist at a different path (e.g., `utils.py`)?
4. Check disk: does `utils.py` still exist?
5. If hash matches AND old path is gone → it's a move. Update the mapping.

**Cost:** ~500 bytes per snapshot. One hash computation (microseconds). One DB lookup.

**Key difference from git:** Git stores compressed full content because it needs to reconstruct any historical file state. We only store the hash — the actual code is already on disk and in git. We just need the hash for identity and the prompt for traceability.

**Limitation:** If a file is moved AND edited simultaneously, the hash won't match exactly. For these cases, fall back to function signature matching (extract function/class names and match against known records).

---

## Challenge 2: Multi-Project, Multi-User/Agent Scope

### The Problem

The Prompt Reviewer doesn't exist in isolation. Real-world usage involves:

- **One developer, multiple projects:** A developer works on Project A and Project B. Each has its own codebase, docs, and conventions.
- **One project, multiple developers:** 10 developers on the same project, each writing different prompts for different features.
- **AI agents as users:** An AI agent (not a human) generates code via prompts. It should be reviewed too.
- **Multiple AI tools:** One developer might use Claude Code, another uses Copilot, another uses Cursor.

### Sub-Problems

- **Data scoping:** Where does the review database live? Per-project (in the repo)? Per-user (in their home directory)? Central server?
- **Cross-contamination:** If reviews are stored centrally, how do we prevent Project A's data from leaking into Project B's analysis?
- **Team analytics:** For team-level reports ("our prompt quality is improving"), we need to aggregate across users within a project. How do we identify and group by user?
- **Agent identity:** When an AI agent generates code, who is the "user"? The agent? The human who configured the agent? How do we label these reviews?
- **Tool-agnostic capture:** We designed for Claude Code hooks, but what about code generated by other tools? Do we need a generic capture API?

### Open Questions

- [ ] Should review data live inside the project repo or in a separate location?
- [ ] How do we identify the user/agent who wrote the prompt?
- [ ] Should there be a central server for team analytics, or can each developer have local data that gets aggregated?
- [ ] How do we handle the same developer contributing to multiple projects?
- [ ] Do AI agents get their own "user profile" in the system?

### Potential Approaches (To Be Evaluated)

- **Project-scoped storage:** Database lives in the project (e.g., `.prompt-reviewer/reviews.db`). Each project is isolated. Team analytics aggregate at query time.
- **User-scoped storage:** Database lives in the user's home directory. Reviews tagged with project ID. Cross-project patterns visible per-user.
- **Hybrid:** Local per-project storage for fast access + sync to central server for team analytics.
- **Identity via session:** Use Claude Code's `session_id` to group reviews by session, and tag sessions with user/agent identity.

---

## Challenge 3: Context Preservation Across Changes

### The Problem

Code is not static. A single file might be shaped by:

- 10 different prompts from 5 different developers over 3 months
- Manual edits that weren't AI-generated at all
- Refactors that moved code around
- Bug fixes that traced back to the original prompt

The "current state" of the code is the result of all this accumulated change. When we review a new change, we need to understand this history — but maintaining an accurate, up-to-date picture of "who prompted what" across all this chaos is extremely hard.

### Sub-Problems

- **Accumulated authorship:** Line 50 was originally generated by Prompt A, then modified by Prompt B, then the file was refactored by Prompt C. Who "owns" line 50 now? All three?
- **Manual edits:** A developer manually edits a file without using any AI tool. Our tracking doesn't capture this. Now our records think the file is still in the state from the last AI-generated version.
- **Source of truth conflict:** Our review database says file X was generated by Prompt Y. But the developer has since manually changed 80% of the file. Is our record still meaningful?
- **Context window:** When the agent reviews a new change, how much history does it need? Just the last prompt? The last 5? The entire history of the file?
- **Stale data:** Over time, our stored records become increasingly out of sync with the actual code. How do we detect and handle staleness?

### Open Questions

- [ ] Is git the source of truth, with our database as a supplementary layer? Or does our database become the source of truth?
- [ ] How do we handle files that have been significantly manually edited after AI generation?
- [ ] Should we periodically "reconcile" our records with the actual state of the codebase?
- [ ] How far back in history should the agent look when reviewing a change?
- [ ] Should we mark records as "stale" after a certain number of manual edits?

### Potential Approaches (To Be Evaluated)

- **Git as source of truth:** Always defer to git for the current state of code. Our database only tracks the prompt-to-commit mappings. Git blame + our records = full picture.
- **Staleness detection:** Compare stored content_hash with current file hash. If different and no AI-generated change recorded, mark as "manually modified."
- **Layered history:** Don't try to maintain a single "current state." Instead, maintain a chronological log of all changes (AI and manual), and let the LLM reason about the full history when needed.
- **Scoped context:** When reviewing a change, only look at: (1) the current change, (2) the most recent previous AI-generated version, and (3) the original generation prompt. Don't try to load the entire history.

### Proposed Solution: Source of Truth Separation

The key insight: our snapshots and git answer **different questions**. They should not compete.

| Question | Source of truth |
|----------|---------------|
| What code **actually exists** right now? | Git / filesystem (always) |
| What prompt **generated** that code? | Our snapshot store |
| What **patterns** have we seen before? | Our snapshot store |

**Our snapshots are metadata about prompts, not a replacement for git.** They should never override what git/filesystem says about the actual state of code.

**Staleness detection at hook time:** Before using any historical snapshot as context for a new review, verify it against reality:

1. Look up existing snapshots for this `file_path`
2. Read the current file from disk, hash it
3. If hash matches latest snapshot → snapshot is **active**, use it as context
4. If hash doesn't match → snapshot is **stale**, don't use as context for the new review
5. Create the new snapshot as the fresh record

Cost: one file read + one hash comparison = microseconds.

**Snapshot status states:**

| Status | Meaning |
|--------|---------|
| `active` | Content hash matches what's on disk — snapshot reflects reality |
| `stale` | File exists but content has diverged (manual edits, or another dev's work) |
| `orphaned` | File no longer exists at this path (deleted, git reset, branch abandoned) |

**Abandoned work scenario:**
- Dev 1 prompts → code written → snapshots created
- Dev 1 does `git reset` or branch is deleted — code never reaches main
- Dev 2 starts working on the same feature from scratch
- Hook fires for Dev 2 → system checks Dev 1's snapshots against disk → hashes don't match → marks them **stale** → treats Dev 2's work as fresh

**Stale snapshots aren't useless.** They still contain prompt quality data and patterns ("Dev 1 prompted X, the code had issues Y and Z"). That's valuable for learning/analytics. They just shouldn't be used as **code context** for Dev 2's review.

---

## Cross-Cutting Concerns

These challenges are deeply interconnected:

- **Challenge 1 + 3:** If a file is restructured (Challenge 1), our context preservation (Challenge 3) breaks because the history is now split across multiple paths.
- **Challenge 2 + 3:** With multiple users/agents modifying the same file (Challenge 2), context preservation (Challenge 3) becomes exponentially harder — whose prompt "owns" what?
- **Challenge 1 + 2:** When one developer restructures code that another developer's prompts generated (Challenge 1 + 2), the original developer's review history needs to be updated.

These need to be solved together, not in isolation.

### How the Proposed Solutions Address These

The content-addressable snapshot store + source of truth separation work together to address the interconnections:

- **Challenge 1 + 3:** Content hash survives file moves. History follows the code regardless of path changes — if the hash is the same, the snapshot chain is preserved even when the file_path changes.
- **Challenge 2 + 3:** Staleness detection handles multi-user divergence. Each dev's work is verified against the actual file on disk before being used as context. Abandoned or overwritten work is automatically detected and marked stale.
- **Challenge 1 + 2:** Hash-based identity means it doesn't matter *who* moved the file. The content identity stays the same regardless of which developer performed the restructure.

---

## References
- [TRD.md](./TRD.md) — System architecture
- [ARD-002](./ARD-002-storage-format.md) — Storage format (directly affected by these challenges)
- [AGENT-WORKFLOW.md](./AGENT-WORKFLOW.md) — Phase 2 change classification (affected by Challenge 1)

---

*This document is a living brainstorm. Add problems, questions, and approaches as they surface.*
