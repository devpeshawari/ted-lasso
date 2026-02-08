# Prompt Reviewer Agent — Workflow

**Status:** Draft
**Date:** 2026-02-07

---

## System Context

*Who interacts with the agent and where does it sit in the workflow?*

```
┌───────────┐        ┌─────────────┐        ┌────────────────┐
│           │ prompt  │             │ code   │                │
│ Developer │───────>│  Claude Code │──────>│ Generated Code  │
│ (VS Code) │        │  (AI Model)  │        │ (files on disk) │
│           │        │              │        │                │
└───────────┘        └──────┬──────┘        └───────┬────────┘
                            │                        │
                            │ PostToolUse hook fires  │
                            │ on Write/Edit           │
                            ▼                        │
                   ┌─────────────────┐               │
                   │  Hook Script    │               │
                   │  Receives:      │               │
                   │  • tool_input   │◄──────────────┘
                   │  • transcript   │
                   │  • cwd          │
                   └────────┬────────┘
                            │ extracts prompt + code
                            ▼
      ┌──────────────┐   ┌─────────────────────────────────┐
      │  Project Docs │──>│                                 │
      │  (SPECS/)     │   │     PROMPT REVIEWER AGENT       │
      └──────────────┘   │                                 │
                         │  Analyzes the full chain:      │
      ┌──────────────┐   │  Docs → Prompt → Code          │
      │  Git History  │──>│                                 │
      └──────────────┘   └────────────────┬────────────────┘
                                          │
                                          ▼
                                 ┌────────────────┐
                                 │ Review Report   │
                                 │                │
                                 │ Sent to:       │
                                 │ • Developer    │
                                 │ • Storage      │
                                 │ • Dashboard    │
                                 └────────────────┘
```

### External Systems

| System | Role | Interaction |
|--------|------|-------------|
| **Claude Code (VS Code)** | Generates code from prompts | Fires `PostToolUse` hook on every Write/Edit |
| **Hook Script** | Data extraction | Parses hook JSON stdin + transcript file to extract prompt and code |
| **Project Docs (SPECS/)** | PRD, TRD, Feature List | Agent reads these to check SDD compliance |
| **Snapshot Store** | Change tracking | Content-addressable snapshots track prompt-to-code mappings and detect moves |
| **Storage (JSON/SQLite)** | Review persistence | Agent writes review results for history and analytics |

### Triggers

| Trigger | When | Data Source |
|---------|------|------------|
| Manual CLI command | Developer runs `prompt-review` | Developer provides prompt + code |
| Claude Code `PostToolUse` hook | Fires on every file Write/Edit | Hook stdin JSON + transcript JSONL |
| Post-commit reconciliation | After AI-generated code is committed | Links snapshots to commit hashes for audit trail |

### Hook Data Available

| Field | Source | Access |
|-------|--------|--------|
| `tool_input.file_path` | Hook stdin JSON | Direct — what file was changed |
| `tool_input.content` | Hook stdin JSON | Direct — full code content (Write) |
| `tool_input.old_string/new_string` | Hook stdin JSON | Direct — what changed (Edit) |
| `cwd` | Hook stdin JSON | Direct — project root (to find SPECS/) |
| `transcript_path` | Hook stdin JSON | Indirect — path to JSONL conversation file |
| User prompt | Transcript JSONL | Parse file, extract last user message |
| Full conversation | Transcript JSONL | Parse file for complete context |

---

## Major Workflow Phases

*What are the high-level phases the agent goes through?*

```
INPUT (prompt + code + project path)
  │
  ▼
┌──────────────────────────────┐
│  PHASE 1: Doc Context Check  │  Does documentation exist?
│                              │  Is it complete? Was it used?
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│  PHASE 2: Change             │  New code or modification?
│  Classification              │  If modified: bug fix, feature, or refactor?
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│  PHASE 3: Code Analysis      │  Static analysis + LLM review
│                              │  Find bugs, issues, quality problems
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│  PHASE 4: Full-Chain         │  Map issues: Code → Prompt → Docs
│  Correlation & Reporting     │  Score, suggest, generate report
│                              │
└──────────────┬───────────────┘
               │
               ▼
            OUTPUT
            (Review Report)
```

### Phase Summary

| Phase | Purpose |
|-------|---------|
| Phase 1 | Check if the developer followed SDD — docs exist, complete, referenced |
| Phase 2 | Classify whether this is new code, a bug fix, a feature, or a refactor |
| Phase 3 | Find code-level issues (bugs, style, security, missing functionality) |
| Phase 4 | Trace every issue back through the chain and produce the report |

---

## Detailed Decision Flows

*Step-by-step logic within each phase, including every branch and decision.*

## Phase 1: Doc Context Check

```
START
  │
  ▼
Scan project for SPECS/ folder
  │
  ├── SPECS/ not found
  │   └── Finding: "No SPECS folder exists. SDD not followed."
  │       Severity: Critical
  │       └── Continue to Phase 2
  │
  └── SPECS/ found
      │
      ▼
  Check for required docs:
  ┌─────────────────────────────────────────────┐
  │ For each doc (PRD.md, TRD.md, FEATURE-LIST.md): │
  │                                                  │
  │   Does file exist?                               │
  │   ├── NO → Finding: "{doc} is missing"           │
  │   │        Severity: Warning                     │
  │   │                                              │
  │   └── YES → Is it complete?                      │
  │             │                                    │
  │             │  PRD must have:                     │
  │             │  □ Problem statement                │
  │             │  □ Target users                     │
  │             │  □ Goals                            │
  │             │  □ Success metrics                  │
  │             │                                    │
  │             │  TRD must have:                     │
  │             │  □ Architecture                     │
  │             │  □ Components                       │
  │             │  □ Tech stack                       │
  │             │  □ Data flow                        │
  │             │                                    │
  │             │  Feature List must have:            │
  │             │  □ Feature entries                  │
  │             │  □ Acceptance criteria              │
  │             │                                    │
  │             ├── Incomplete                        │
  │             │   └── Finding: "{doc} missing       │
  │             │        sections: {list}"            │
  │             │        Severity: Warning            │
  │             │                                    │
  │             └── Complete ✓                        │
  └─────────────────────────────────────────────┘
      │
      ▼
  Check if docs were referenced in the prompt:
  │
  ├── Prompt explicitly mentions docs
  │   ("per PRD section 3", "as specified in TRD")
  │   └── Finding: "Docs properly referenced" ✓
  │
  ├── Prompt content aligns with docs
  │   (requirements match even without explicit reference)
  │   └── Finding: "Prompt aligns with docs (implicit)" ✓
  │
  └── Prompt ignores existing docs
      (requirements don't match or docs not reflected)
      └── Finding: "Docs exist but were not
           referenced in prompt"
           Severity: Warning
  │
  ▼
Output: Doc Compliance Findings
  └── Continue to Phase 2
```

## Phase 2: Change Classification

```
START
  │
  ▼
Is this file new or does it already exist?
  │
  ├── NEW FILE (no existing snapshot)
  │   └── Classification: NEW CODE
  │       └── Store as new snapshot
  │           └── Continue to Phase 3
  │
  └── EXISTING FILE (has snapshot in our store)
      │
      ▼
  Compare current content against previous snapshot
      │
      ▼
  Was the previous version AI-generated?
  (Check prompt-code pair logs)
      │
      ├── NO (human-written code being modified by AI)
      │   └── Classification: NEW AI CONTRIBUTION
      │       └── Store as new prompt-code pair
      │           └── Continue to Phase 3
      │
      └── YES (AI-generated code being modified)
          │
          ▼
      Retrieve: original prompt + new prompt + diff
          │
          ▼
      LLM classifies the change:
          │
          ├── BUG FIX
          │   Signal: Change fixes something that should
          │           have worked correctly from the start
          │   Examples:
          │     - Adding missing error handling
          │     - Fixing incorrect logic
          │     - Adding missing validation
          │   │
          │   ▼
          │   Trace back to original prompt:
          │   → Flag the gap in the original prompt
          │   → Update original record with known deficiency
          │   → Log pattern: "{prompt type} should include {missing thing}"
          │   └── Continue to Phase 3
          │
          ├── NEW FEATURE
          │   Signal: Change adds genuinely new functionality
          │           not implied by original requirements
          │   Examples:
          │     - Adding caching
          │     - Adding a new endpoint
          │     - Adding analytics
          │   │
          │   ▼
          │   Fuse prompts:
          │   → Take the original prompt (from previous snapshot)
          │   → Take the new prompt (from current change)
          │   → Merge into a cumulative prompt that captures
          │     the full intent of the file
          │   → Store the fused prompt in the snapshot as
          │     cumulative_prompt
          │   │
          │   No blame on original prompt
          │   └── Continue to Phase 3
          │
          └── REFACTOR
              Signal: Same behavior, different structure
              Examples:
                - Renaming variables
                - Extracting functions
                - Changing patterns (sync → async)
              │
              └── Log it, minimal review needed
                  Optional: Flag if refactor suggests
                  original structure was poor
                  └── Continue to Phase 3
```

## Phase 3: Code Analysis

```
START
  │
  ▼
Run static analysis tools:
┌─────────────────────────────────┐
│ Python: ruff (lint) + mypy      │
│ JS/TS:  ESLint + tsc            │
│ Security: bandit/semgrep        │
└────────────┬────────────────────┘
             │
             ▼
Collect static findings:
(syntax errors, type issues, known
 vulnerabilities, style violations)
             │
             ▼
Did static analysis find critical issues?
├── YES → Include in findings, continue to LLM
└── NO  → Continue to LLM
             │
             ▼
Send to LLM:
- The prompt
- The generated code
- Static analysis results (grounding data)
- Language
- Project conventions (if provided)
- Request: Deep review for logic errors,
  missing functionality, architectural issues.
  Do NOT duplicate static findings.
             │
             ▼
LLM returns: Additional issues not caught
by static analysis
             │
             ▼
Merge: Static findings + LLM findings
Deduplicate overlapping issues
             │
             ▼
Output: Complete issue list with
severity + category + source (static/LLM)
└── Continue to Phase 4
```

## Phase 4: Full-Chain Correlation & Reporting

```
START
  │
  ▼
For each code issue found in Phase 3:
  │
  ▼
┌────────────────────────────────────────────┐
│  PROMPT CORRELATION                         │
│                                             │
│  Ask LLM: "Given this issue and the         │
│  original prompt, what was missing from     │
│  the prompt that caused this?"              │
│                                             │
│  Possible answers:                          │
│  • Requirement not stated                   │
│  • Requirement ambiguous                    │
│  • Contradictory instructions               │
│  • Missing context                          │
│  • Prompt was fine, model error             │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌────────────────────────────────────────────┐
│  DOC CORRELATION                             │
│                                             │
│  For each prompt gap identified above:      │
│                                             │
│  Was this information available in docs?     │
│  ├── YES, doc had this info                 │
│  │   → "Prompt didn't use available docs"   │
│  │                                          │
│  ├── NO, doc exists but missing this info   │
│  │   → "Doc is incomplete — missing {info}" │
│  │                                          │
│  └── NO, doc doesn't exist                  │
│      → "No doc exists to provide {info}"    │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌────────────────────────────────────────────┐
│  SCORING                                    │
│                                             │
│  Prompt Quality Score (1-10):               │
│  • Clarity      — Was it clear?             │
│  • Completeness — Were requirements stated? │
│  • Constraints  — Were limits/rules given?  │
│  • Context      — Was project context used? │
│  • Doc Usage    — Were docs referenced?     │
│                                             │
│  Overall = weighted average                 │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌────────────────────────────────────────────┐
│  REPORT GENERATION                          │
│                                             │
│  Compile final report:                      │
│  1. Doc compliance summary                  │
│  2. Change classification (if applicable)   │
│  3. Code issues table                       │
│  4. Prompt deficiency mapping               │
│  5. Doc deficiency mapping                  │
│  6. Prompt quality score with breakdown     │
│  7. Suggested improved prompt               │
│                                             │
│  Output to:                                 │
│  • Developer (CLI/IDE display)              │
│  • Storage (JSON/SQLite)                    │
│  • Dashboard                                │
└────────────────────────────────────────────┘
```

---

## Tool-Level Execution

*Exact tool calls, data structures, and ReAct traces.*

## Step 0: Data Ingestion (Hook → Agent)

Before the agent's own tools run, the hook script extracts data from Claude Code:

1. **Read hook data** — Parse the JSON received via stdin from the PostToolUse hook
2. **Extract code change** — Read `tool_name` (Write or Edit) and pull the relevant fields:
   - Write: `tool_input.content` gives the full file content
   - Edit: `tool_input.old_string` and `tool_input.new_string` give the change
   - Both: `tool_input.file_path` gives the file that was changed
3. **Extract project path** — Read `cwd` from hook data (used to locate SPECS/ folder)
4. **Extract prompt** — Open the `transcript_path` file, parse each JSONL line, collect all entries with `role: "user"`, take the last one as the prompt
5. **Infer language** — Map the file extension to a language name (e.g., `.py` → python, `.ts` → typescript)
6. **Send to agent** — Package all extracted data (prompt, code, file_path, project_path, language, tool_name, session_id) and pass it to the Prompt Reviewer agent

**This is Step 0 — it runs before any of the agent's own tools.** The agent receives the packaged input and begins its Phase 1-4 workflow.

---

## Phase 1 Tool Calls

**Step 1: `check_docs_exist(project_path)`**
- Scans the project for a SPECS/ folder
- Returns whether the folder exists and which docs (PRD.md, TRD.md, FEATURE-LIST.md) are present
- Each doc entry includes: exists (boolean) and file path

**Step 2: `check_doc_completeness(doc_path)` — for each existing doc**
- Reads the doc and checks for required sections
- Returns: doc name, complete (boolean), list of present sections, list of missing sections, completeness score (0-1)
- Example: PRD at 75% completeness with "Success Metrics" missing

**Step 3: `check_doc_referenced(prompt, docs)`**
- Compares the prompt against doc contents
- Returns: explicit references (direct mentions like "per PRD section 3"), implicit alignment (content matches without explicit reference), ignored docs (doc has info the prompt didn't use), and an overall referenced boolean

## Phase 2 Tool Calls

**Step 1: `get_file_history(file_path)`**
- Checks if the file has an existing snapshot in our store (by file_path or content_hash)
- If existing: returns the previous snapshot (original prompt, content_hash, timestamp) and the diff between previous and current content
- This data is needed to determine if the change is a bug fix, new feature, or refactor

**Step 2: `classify_change(original_prompt, new_prompt, diff, doc_findings)`**
- Takes the original prompt, the new prompt, the diff, and doc findings from Phase 1
- Doc findings help inform classification (e.g., if docs specify a requirement that the original prompt missed, a "fix" for that is more clearly a bug fix)
- LLM classifies the change as: bug_fix, new_feature, or refactor
- Returns: classification, confidence score (0-1), reasoning, and original prompt gap (if bug fix)
- Example: Adding error handling classified as bug_fix (92% confidence) because the original prompt should have specified error handling

**Step 3: `prompt_fusion(old_prompt, new_prompt)` — only for new_feature classification**
- Takes the previous cumulative prompt and the new prompt
- LLM merges them into a single cohesive prompt that captures the full intent of the file
- The fused prompt becomes the `cumulative_prompt` stored in the new snapshot
- This ensures that as a file evolves through multiple feature additions, a single prompt always reflects its complete purpose
- Example: Old prompt "Create a user API endpoint" + new prompt "Add caching to the user endpoint" → fused: "Create a user API endpoint with response caching"

## Phase 3 Tool Calls

**Step 1: `analyze_code(code, language)` — Static analysis**
- Runs language-appropriate static tools (Python: ruff + mypy, JS/TS: ESLint + tsc, Security: bandit/semgrep)
- Returns a list of issues, each with: description, severity (critical/warning/suggestion), category (style/security/etc.), line number, and source tool name

**Step 2: `compare_prompt_to_code(prompt, code, static_issues)` — LLM analysis**
- Sends the prompt, code, and static findings (as grounding data) to the LLM
- LLM performs deeper review for: logic errors, missing functionality, architectural issues
- Returns additional issues not caught by static tools, each with: description, severity, category, and the corresponding prompt gap that caused it
- Example issues: "No error handling for network failures" (prompt gap: didn't specify error handling), "Hardcoded API URL" (prompt gap: didn't mention configuration)

## Phase 4 Tool Calls

**`generate_report(doc_findings, change_classification, code_issues, prompt_correlations, doc_correlations)`**

Compiles all findings from Phase 1-3 into a structured report containing:

- **Doc compliance** — status (full/partial/none), missing docs, incomplete docs, whether docs were referenced
- **Change classification** — bug_fix, new_feature, or refactor (if applicable)
- **Issues list** — all code issues with severity and category
- **Prompt gaps** — each issue mapped to what was missing from the prompt
- **Doc gaps** — each prompt gap mapped to what was missing from the docs
- **Prompt quality score** — breakdown by dimension (clarity, completeness, constraints, context, doc_usage) plus overall score (1-10)
- **Improved prompt** — a complete rewritten prompt addressing all identified gaps

## ReAct Trace Example (Full Review)

```
Thought: I need to review a prompt-code pair. Let me start by
         checking if project documentation exists.
Action:  check_docs_exist("/path/to/project")
Observation: SPECS/ found. PRD exists, TRD exists,
             FEATURE-LIST missing.

Thought: PRD and TRD exist. Let me check if they're complete.
Action:  check_doc_completeness("SPECS/PRD.md")
Observation: PRD is 75% complete — missing Success Metrics.

Thought: Now check if docs were referenced in the prompt.
Action:  check_doc_referenced(prompt, docs)
Observation: Docs were not referenced. TRD specifies HTTPS
             but prompt didn't mention it.

Thought: Now classify the change. This is a modification to
         an existing file. Let me check our snapshot store.
Action:  get_file_history("src/api/users.py")
Observation: Active snapshot found. Previous version was
             AI-generated. Diff shows error handling was added.

Thought: Previous version had no error handling. This looks
         like a bug fix. Let me classify. I'll include the doc
         findings from Phase 1 to help inform the classification.
Action:  classify_change(original_prompt, new_prompt, diff, doc_findings)
Observation: Classification: BUG FIX (92% confidence).
             Original prompt should have specified error handling.
             TRD Section 5 mentions error handling requirements,
             confirming this was a known gap.

Thought: Now analyze the current code for any remaining issues.
Action:  analyze_code(code, "python")
Observation: Static analysis found 2 issues (type hints, no timeout).

Thought: Let me do a deeper LLM review.
Action:  compare_prompt_to_code(prompt, code, static_issues)
Observation: LLM found 1 additional issue (hardcoded URL).

Thought: I have all findings. Let me generate the report.
Action:  generate_report(all_findings)
Observation: Report generated. Score: 2/10. 5 issues found.
             3 traced to prompt gaps, 2 traced to missing docs.

Final Answer: [Structured review report delivered to developer]
```

---

## Cross-References

- **PRD** — [PRD.md](./PRD.md) — What we're building and why
- **TRD** — [TRD.md](./TRD.md) — System architecture and components
- **Feature List** — [FEATURE-LIST.md](./FEATURE-LIST.md) — What ships and when
- **ARD-001** — [Capture Method](./ARD-001-capture-method.md)
- **ARD-002** — [Storage Format](./ARD-002-storage-format.md)
- **ARD-003** — [Code Analysis](./ARD-003-code-analysis.md)

---

*This document will be updated as workflows are refined during implementation.*
