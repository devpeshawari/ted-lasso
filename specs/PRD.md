# Prompt Reviewer Agent — Product Requirements Document

**Status:** Draft
**Date:** 2026-02-07
**Owner:** TBD

---

## 1. Problem Statement

When developers or AI agents use tools like Claude Code to generate code through prompts, the quality of the output is directly tied to the quality of the prompt. Currently:

- There is no systematic way to evaluate whether a prompt produced good or bad code
- When bugs, poor patterns, or low-quality code are found, there is no feedback loop to trace the issue back to the prompt that caused it
- Developers repeat the same prompting mistakes without knowing what went wrong
- Prompt quality across the team is inconsistent, leading to inconsistent code quality
- Time is wasted debugging code that could have been generated correctly with a better prompt
- Documentation (PRDs, TRDs, feature specs) that should inform prompts is often missing, incomplete, or ignored entirely
- SDD workflow adherence is inconsistent — some developers write docs first, others skip straight to prompting
- When AI-generated code is later modified to fix bugs, there is no way to trace back whether the original prompt or missing docs caused the issue

**Core Insight:** The problem is not always the model — it's often the prompt, and behind the prompt, it's often the missing or incomplete documentation. The full quality chain is **Docs → Prompt → Code**, and breakdowns can happen at any link.

---

## 2. Target Users

| User | How They Use It |
|------|----------------|
| Developers using Claude Code in VS Code | Get feedback on their prompts after generating code |
| Tech leads / reviewers | Review prompt quality trends across the team |
| AI agent builders | Improve prompts used by automated agents |

---

## 3. Goals

1. Create a feedback loop across the full chain: **Docs → Prompt → Code**
2. Help developers write better prompts by showing them exactly what was missing
3. Reduce bugs and rework caused by poorly prompted AI-generated code
4. Build institutional knowledge about effective prompting patterns
5. Enforce SDD workflow by detecting when documentation is missing, incomplete, or not referenced in prompts
6. Classify code changes (bug fix vs new feature vs refactor) and trace bug fixes back to the original prompt deficiency

---

## 4. Proposed Solution

Build an AI agent — the **Prompt Reviewer** — that acts as a quality gate across the full Docs → Prompt → Code chain. It:

1. **Checks documentation** — Verifies that relevant docs (PRD, TRD, Feature List) exist, are complete, and were referenced
2. **Captures** the prompt and the code it generated
3. **Analyzes** the generated code for bugs, issues, and quality problems
4. **Correlates** each code issue back to a specific deficiency in the prompt or in the documentation
5. **Classifies changes** — When existing AI-generated code is modified, determines if the change is a bug fix, new feature, or refactor. Traces bug fixes back to the original prompt deficiency.
6. **Reports** actionable feedback on how to improve prompts and documentation
7. **Learns** from patterns over time to provide increasingly specific guidance

---

## 5. Example Use Case

**Original Prompt:**
> "Write a function to fetch user data from the API"

**Generated Code:**
```python
def fetch_user(id):
    response = requests.get(f"http://api.example.com/users/{id}")
    return response.json()
```

**What the Prompt Reviewer Flags:**

| Code Issue | What Was Missing From the Prompt |
|------------|--------------------------------|
| No error handling | Didn't mention how to handle failures |
| Hardcoded URL | Didn't mention configuration or environment |
| No input validation | Didn't specify security or validation needs |
| No timeout | Didn't mention resilience requirements |
| HTTP instead of HTTPS | Didn't specify security protocol |

**Suggested Improved Prompt:**
> "Write a Python function to fetch user data from our REST API. Use the base URL from env var API_BASE_URL over HTTPS. Handle network errors and non-200 responses. Validate that user ID is a positive integer. Set a 10-second timeout. Add type hints."

---

## 6. Example: Doc-Awareness

**Scenario: Docs exist but weren't referenced**

PRD exists with detailed requirements (OAuth, session management).
Developer writes: "Build user authentication"
Generated code: Basic username/password only.

**What the Prompt Reviewer Flags:**

| Finding | Type |
|---------|------|
| PRD exists at `SPECS/PRD.md` but prompt didn't reference it | Doc not referenced |
| PRD specifies OAuth + session management, code only has basic auth | Requirement missed |
| TRD does not exist | Doc missing |

**Report:** "A PRD exists for authentication that specifies OAuth and session management, but the prompt didn't reference these requirements. No TRD was created before coding. The generated code only implements basic auth, missing documented requirements."

---

## 7. Example: Change Classification

**Scenario: Bug fix traced back to original prompt**

Original prompt: "Write a function to fetch user data"
Original code: `def fetch_user(id): ...` (no error handling)
Later prompt: "Add error handling to fetch_user"

**Agent classifies this as:** Bug Fix (not a new feature)

**Trace-back finding:** "The original prompt should have specified error handling requirements. This is a prompt gap, not a new requirement. Pattern learned: API-related prompts should always specify error handling."

---

## 8. Success Metrics

| Metric | Target |
|--------|--------|
| Reduction in bugs traced to AI-generated code | Measurable decrease over 3 months |
| Prompt quality scores improving over time | Team average score trending upward |
| Decrease in prompt-related rework cycles | Fewer "fix the AI output" iterations |
| Developer adoption | Team actively using the reviewer |
| SDD compliance rate | Increase in docs-before-code adherence |
| Bug fix ratio declining | Fewer changes classified as "bug fix" over time |

---

## 9. Constraints & Assumptions

- Team uses Claude Code in VS Code as the primary AI code generation tool
- The project follows SDD — documentation should exist before code, but adoption is currently inconsistent
- Reviews should not add significant friction to the developer workflow
- Start with on-demand reviews before automating
- Must support at least one programming language initially
- LLM API costs must stay reasonable per review

---

## 10. Open Questions

- [ ] Which programming languages to support first?
- [ ] Should reviews be on-demand or automatic?
- [ ] How to capture prompt-code pairs from the current workflow? (See [ARD-001](./ARD-001-capture-method.md))
- [ ] What project conventions should be encoded?

---

*This document will evolve as we design and build the agent.*
