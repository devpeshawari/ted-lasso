# ARD-001: Prompt-Code Pair Capture Method

**Status:** Proposed
**Date:** 2026-02-07
**Decision:** Pending

---

## Context

The Prompt Reviewer Agent needs access to prompt-code pairs — the original prompt a developer wrote and the code that was generated from it. Without this data, the agent has nothing to review.

The team currently uses **Claude Code in VS Code IDE** for code generation. The capture method must fit naturally into this workflow without adding significant friction for developers.

This is the most critical architectural decision for the agent. The capture method determines what data we have, how clean it is, and how much developer effort is required.

---

## Options Evaluated

### Option A: Claude Code Session Logs

**How it works:** Claude Code stores conversation history internally. Parse these logs to extract prompt-code pairs after the fact.

**Mechanism:**
- Claude Code saves session data in `~/.claude/` directory
- Parse session files to extract user messages (prompts) and tool calls (file writes/edits)
- Match prompts to the code changes they produced

| Pros | Cons |
|------|------|
| Data already exists, no extra work for developers | Session log format is internal and may change between versions |
| Captures everything automatically | Logs contain intermediate steps, not just final code — noisy |
| No changes to developer workflow | Tied to Claude Code's internal storage format |
| Historical data available retroactively | Parsing logic needs maintenance as Claude Code updates |
| | Multi-turn conversations make it hard to map which prompt led to which code change |

**Effort:** Medium — need to reverse-engineer log format and build parser
**Reliability:** Medium — depends on Claude Code's internal format stability
**Developer friction:** None

---

### Option B: Git-Based Tracking

**How it works:** Use git commits as the source of truth. Each AI-generated commit includes the prompt that generated it in the commit metadata.

**Mechanism:**
- After code is generated, developer commits with a tagged message
- Convention: commits from AI include the prompt in the message body or a co-located metadata file
- A post-commit hook or CI step extracts the prompt-code pair from the diff + message
- Alternative: use `git notes` to attach prompts to commits without polluting commit messages

| Pros | Cons |
|------|------|
| Uses existing tooling (git) | Relies on developers following the convention |
| Every change is already tracked | Only captures committed code, not discarded attempts |
| Easy to review historically | Prompt must be manually added to commit message |
| Works with any AI tool, not just Claude Code | Multi-file changes make pair extraction complex |
| Integrates naturally with code review process | Doesn't capture the iterative prompt refinement process |
| Can be enforced via commit hooks | |

**Effort:** Low — conventions + simple hook/script
**Reliability:** Medium — depends on developer discipline
**Developer friction:** Low-Medium — requires adding prompt to commit

---

### Option C: Wrapper/Proxy

**How it works:** Route all LLM API calls through a logging proxy that captures every request (prompt) and response before forwarding them.

**Mechanism:**
- Set up a local proxy server that intercepts API calls to Claude/OpenAI
- Log every request payload (contains the prompt) and response payload (contains the generated code)
- Store pairs in a database with timestamps and metadata
- Claude Code can be configured to use a custom API endpoint

| Pros | Cons |
|------|------|
| Captures everything automatically | Requires infrastructure setup and maintenance |
| No developer effort after setup | Adds latency to every API call |
| Works with any AI tool that calls APIs | Security concern — proxy sees all API traffic including keys |
| Captures raw prompt-response pairs perfectly | Complex to set up correctly (TLS, auth forwarding) |
| Includes failed/discarded attempts too | Over-captures — logs everything, including non-code conversations |
| | Privacy implications — all prompts are stored |

**Effort:** High — proxy infrastructure, security, maintenance
**Reliability:** High — captures at the API level, nothing is missed
**Developer friction:** None (after initial setup)

---

### Option D: Claude Code Hooks

**How it works:** Claude Code supports hooks — shell commands that execute in response to events like tool calls. Write hooks that fire when code is written/edited, capturing the conversation context alongside the code change.

**Mechanism:**
- Register hooks for `Write`, `Edit`, and `Bash` tool events in Claude Code
- When triggered, the hook receives the tool call details (what file was changed, what was written)
- Hook script saves the tool call data + recent conversation context to a log file
- Post-process logs to build prompt-code pairs

| Pros | Cons |
|------|------|
| Automatic — fires on every code generation event | Tied specifically to Claude Code (not other AI tools) |
| Integrated into existing workflow | Hook only sees the tool call, not full conversation context easily |
| No developer effort after setup | Hook API capabilities may be limited |
| Captures at the right moment (when code is actually written) | Need to correlate hooks with the prompts that triggered them |
| Low latency impact | Requires Claude Code hook system knowledge |
| Can be version-controlled and shared across team | |

**Effort:** Medium — hook development, context correlation logic
**Reliability:** Medium-High — automatic but limited to what hooks expose
**Developer friction:** None

---

### Option E: Manual Input

**How it works:** Developers manually submit prompt-code pairs to the Prompt Reviewer when they want a review. Copy-paste the prompt and point to the generated code.

**Mechanism:**
- CLI command or simple UI: `review --prompt "Write a function..." --file src/utils.py`
- Developer provides the prompt and the file/code that was generated
- Agent runs analysis on the provided pair
- Results returned immediately

| Pros | Cons |
|------|------|
| Simplest to build — no capture infrastructure needed | Requires manual effort every time |
| Works with any AI tool | Developers will skip it when busy |
| Developer controls what gets reviewed | Only captures what developers choose to submit |
| No privacy concerns — opt-in | Misses the prompts that most need review (ones developers don't realize are bad) |
| Great for initial validation | Doesn't scale — adoption drops over time |
| Can be built in a day | No historical data accumulation without discipline |

**Effort:** Very Low — simple CLI/interface
**Reliability:** Low — depends entirely on developer participation
**Developer friction:** High — manual step every time

---

## Comparison Matrix

| Criteria | Session Logs | Git-Based | Proxy | Hooks | Manual |
|----------|:-----------:|:---------:|:-----:|:-----:|:------:|
| **Effort to build** | Medium | Low | High | Medium | Very Low |
| **Developer friction** | None | Low-Med | None | None | High |
| **Capture completeness** | High | Medium | Very High | Medium-High | Low |
| **Data quality** | Medium (noisy) | High (clean) | High | Medium-High | High |
| **Tool independence** | No (Claude only) | Yes | Yes | No (Claude only) | Yes |
| **Maintenance burden** | High | Low | High | Medium | Low |
| **Privacy risk** | Medium | Low | High | Medium | Low |
| **Scales to team** | Yes | With discipline | Yes | Yes | No |

---

## Recommended Approach

Since the team uses Claude Code in VS Code, the recommended capture methods are:

- **Option E (Manual)** — For initial validation and on-demand reviews. Simplest to build, lets us validate the review logic first.
- **Option D (Hooks)** — For automatic capture within Claude Code. Removes developer friction while staying integrated. Primary capture method.
- **Option B (Git-Based)** — For historical tracking and audit trail. Works even when hooks aren't available, gives permanent traceability.

These methods complement each other and can be used together — manual for ad-hoc reviews, hooks for automatic capture, git-based for long-term tracking.

---

## Decision

**Pending** — Awaiting team evaluation of the above options.

---

## References
- [SPEC.md](./SPEC.md) — Prompt Reviewer Agent specification
- Claude Code hooks documentation
