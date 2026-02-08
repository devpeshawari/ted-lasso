# Prompt Reviewer Agent — Feature List

**Last Updated:** 2026-02-07

---

## Feature Status Legend

| Status | Meaning |
|--------|---------|
| Planned | Defined but not yet started |
| In Progress | Currently being built |
| Done | Completed and working |
| Deferred | Pushed to a later version |

---

## Features

| # | Feature | Priority | Status | Description | Acceptance Criteria |
|---|---------|----------|--------|-------------|-------------------|
| F-001 | Manual prompt-code input | High | Planned | Accept a prompt + code pair via CLI or function call | Agent accepts prompt string and code string as input |
| F-002 | LLM-based code analysis | High | Planned | Use LLM to identify bugs, issues, and quality problems in generated code | Returns list of issues with severity (critical/warning/suggestion) and category |
| F-003 | Prompt-code correlation | High | Planned | Map each code issue to what was missing or wrong in the prompt | Each issue has a corresponding prompt deficiency explanation |
| F-004 | Prompt quality score | Medium | Planned | Score the prompt on dimensions like clarity, completeness, constraints | Returns a score (1-10) with breakdown by dimension |
| F-005 | Improved prompt suggestion | Medium | Planned | Generate a rewritten version of the prompt that addresses all gaps | Output includes a complete improved prompt |
| F-006 | Structured report output | Medium | Planned | Format findings into a readable report | Report includes: issues table, prompt gaps, score, improved prompt |
| F-007 | JSON storage of reviews | Low | Planned | Save each review as a JSON file for future reference | Reviews persisted to `data/reviews/` directory |
| F-008 | Claude Code hooks integration | High | Planned | Automatically capture prompt-code pairs via Claude Code hooks | Pairs captured without manual developer input |
| F-009 | Static analysis integration | High | Planned | Run linters/type checkers before LLM review | Static tool results feed into LLM analysis |
| F-010 | Python static analysis | High | Planned | Support ruff + mypy for Python code | Linting and type-check results included in review |
| F-011 | Doc existence check | High | Planned | Scan project SPECS folder to verify PRD, TRD, Feature List exist for the feature being coded | Report flags missing docs as SDD violation |
| F-012 | Doc completeness check | High | Planned | Verify docs have required sections (PRD: problem, users, goals; TRD: architecture, stack; etc.) | Report flags incomplete docs with specific missing sections |
| F-013 | Doc reference detection | Medium | Planned | Detect whether the prompt references or aligns with existing docs | Report shows if docs were used/ignored in the prompt |
| F-014 | Change classification | High | Planned | When existing AI-generated code is modified, classify as bug fix, new feature, or refactor using snapshot diff | Each change labeled with classification and reasoning |
| F-015 | Bug fix trace-back | High | Planned | When a change is classified as bug fix, trace back to the original prompt and flag the deficiency | Original prompt record updated with known gap |
| F-016 | Change history chain | Medium | Planned | Maintain a history of all changes per file linking prompts to diffs over time | Each file has a chronological log of prompt-code pairs |
| F-017 | Project conventions support | Medium | Planned | Accept project-specific rules/standards as context | Agent considers custom conventions when reviewing |
| F-018 | SQLite storage | Medium | Planned | Migrate from JSON to SQLite for querying and aggregation | Reviews queryable by date, score, language, issue type |
| F-019 | SDD compliance report | Medium | Planned | Summary report of docs-before-code adherence across reviews | Shows percentage of reviews with proper docs in place |
| F-020 | Review history dashboard | Low | Planned | Simple summary of past reviews and trends | CLI command to view review stats |
| F-021 | Vector DB memory | High | Planned | Store prompt-issue patterns as embeddings for semantic search | Similar past issues surfaced during new reviews |
| F-022 | Pattern detection | High | Planned | Identify recurring prompt mistakes across reviews | Report shows "you frequently miss X" insights |
| F-023 | Team-level analytics | Medium | Planned | Aggregate prompt quality trends across the team | Dashboard shows team prompt score trends over time |
| F-024 | JavaScript/TypeScript support | Medium | Planned | Add ESLint + TypeScript static analysis | JS/TS code reviewed with same quality as Python |
| F-025 | Commit-linked tracking | Low | Planned | Post-commit reconciliation to link snapshots to git commits for audit trail | Snapshots associated with commit hashes after commit |
| F-026 | Pre-generation prompt review | High | Planned | Analyze prompts before sending to the LLM for code generation | Prompt flagged with suggestions before code is generated |
| F-027 | Auto-enhance prompts | Medium | Planned | Automatically improve prompts based on learned patterns | Enhanced prompt generated with one-click apply |
| F-028 | Prompt templates library | Medium | Planned | Curated templates for common coding tasks based on learned best practices | Templates available for common patterns |
| F-029 | Multi-agent architecture | Low | Planned | Split into Code Analyst, Prompt Analyst, and Reporter agents | Agents coordinate via orchestrator |
| F-030 | Prompt fusion | Medium | Planned | When a file undergoes multiple AI-generated feature additions, fuse prompts into a cumulative prompt that represents the file's full intent | Cumulative prompt stored in snapshot, used as context for future reviews |

---

*Features will be updated as development progresses and priorities shift.*
