# ARD-003: Code Analysis Strategy

**Status:** Proposed
**Date:** 2026-02-07
**Decision:** Pending

---

## Context

The Prompt Reviewer Agent needs to analyze generated code to find issues before it can trace those issues back to prompt deficiencies. The analysis strategy determines:

- What kinds of issues we catch (bugs, style, security, logic errors)
- How reliable the detection is
- How fast the review completes
- How much it costs per review

This decision is independent of how we capture pairs (ARD-001) or store them (ARD-002).

---

## Options Evaluated

### Option A: Static Analysis Tools Only

**How it works:** Run existing linters, type checkers, and security scanners on the generated code. Use their output as the list of issues.

**Tools by language:**

| Language | Linting | Type Checking | Security | Style |
|----------|---------|---------------|----------|-------|
| Python | ruff, pylint | mypy, pyright | bandit, semgrep | black, isort |
| JavaScript/TS | ESLint | TypeScript compiler | npm audit, semgrep | prettier |
| Go | golangci-lint | built-in | gosec | gofmt |
| Java | checkstyle, SpotBugs | built-in | SpotBugs security | google-java-format |

**What it catches:**
- Syntax errors
- Type mismatches
- Unused variables/imports
- Known security vulnerabilities (SQL injection, XSS patterns)
- Style violations
- Common anti-patterns

**What it misses:**
- Logic errors ("code works but does the wrong thing")
- Missing functionality ("code should also handle X but doesn't")
- Architectural problems ("this approach won't scale")
- Context-specific issues ("this violates our project conventions")
- Subtle bugs that are syntactically valid

| Pros | Cons |
|------|------|
| Deterministic — same code always produces same results | Only catches surface-level issues |
| Fast — runs in seconds | Cannot understand intent (what the code should do) |
| Free — open-source tools | Misses logic errors and missing functionality |
| Well-established and trusted | Cannot compare code against the prompt |
| No LLM cost | High false-positive rate for some tools |
| Language-specific expertise built in | |

**Best for:** Catching syntactic and known pattern issues
**Cost per review:** Free (compute only)

---

### Option B: LLM-Based Review Only

**How it works:** Send the generated code (along with the prompt) to an LLM and ask it to review the code for issues.

**Prompt to the reviewer LLM:**
```
You are a code reviewer. Given the following prompt and the code
it generated, identify all issues with the generated code.

Original prompt: {prompt}
Generated code: {code}
Language: {language}

For each issue, provide:
- Description of the issue
- Severity (critical, warning, suggestion)
- Category (bug, security, performance, style, missing feature)
- What was missing from the prompt that caused this issue
```

**What it catches:**
- Everything static tools catch, plus:
- Logic errors
- Missing functionality (comparing code against prompt intent)
- Architectural concerns
- Edge cases the code doesn't handle
- Context-aware issues
- Prompt-code correlation (why the code is wrong given the prompt)

**What it misses:**
- Can hallucinate issues that don't exist (false positives)
- May miss subtle language-specific bugs that linters catch reliably
- Non-deterministic — different results on different runs

| Pros | Cons |
|------|------|
| Understands intent — can compare code vs what was asked | Non-deterministic — results vary between runs |
| Catches logic errors and missing features | Can hallucinate (flag non-issues) |
| Can directly map issues to prompt deficiencies | Costs money per review (API calls) |
| Understands context and conventions | Slower — seconds to minutes per review |
| No tool setup per language | May miss language-specific edge cases |
| Works for any programming language | Quality depends on the model used |
| Can suggest improved prompts natively | |

**Best for:** Understanding intent, catching logic errors, prompt-code correlation
**Cost per review:** ~$0.01-0.10 depending on code size and model

---

### Option C: Hybrid Approach (Static + LLM)

**How it works:** Run static analysis first for deterministic, reliable issue detection. Then send the code, the prompt, AND the static analysis results to an LLM for deeper review and prompt correlation.

**Pipeline:**
```
Generated Code
     │
     ▼
┌──────────────────┐
│  Static Analysis │  ← Fast, deterministic, free
│  (ruff, ESLint,  │
│   mypy, bandit)  │
└────────┬─────────┘
         │ Issues found: [list]
         ▼
┌──────────────────┐
│   LLM Review     │  ← Deep analysis, intent comparison
│   Input:         │
│   - Prompt       │
│   - Code         │
│   - Static issues│
│   - Conventions  │
└────────┬─────────┘
         │
         ▼
   Final Report
   - All issues (static + LLM-found)
   - Prompt deficiency mapping
   - Improved prompt suggestion
```

**Why this is powerful:**
- Static tools catch what they're good at (syntax, types, known patterns) — reliably and for free
- LLM focuses on what it's good at (intent, logic, missing features, prompt correlation) — without duplicating static tool work
- Static results give the LLM grounded facts to reason about, reducing hallucination
- The LLM can correlate BOTH its own findings AND static tool findings back to the prompt

| Pros | Cons |
|------|------|
| Best coverage — catches both surface and deep issues | More complex to implement |
| Static tools ground the LLM, reducing hallucination | Longer review time (static + LLM) |
| Clear separation of concerns | Need to manage two systems |
| Deterministic layer + intelligent layer | Higher cost than static-only |
| Static results are free, LLM adds incremental cost | Need to deduplicate issues from both sources |
| Can run static tools first and skip LLM if code is clean | |

**Best for:** Production-quality reviews, comprehensive analysis
**Cost per review:** ~$0.01-0.10 (static is free, only LLM adds cost)

---

## Comparison Matrix

| Criteria | Static Only | LLM Only | Hybrid |
|----------|:----------:|:--------:|:------:|
| **Surface-level bugs** | Excellent | Good | Excellent |
| **Logic errors** | None | Good | Good |
| **Missing features** | None | Good | Good |
| **Prompt correlation** | None | Excellent | Excellent |
| **Security issues** | Good (known patterns) | Moderate | Best |
| **Reliability** | Deterministic | Variable | Grounded |
| **Speed** | Fast (seconds) | Slower (5-30s) | Medium (10-40s) |
| **Cost per review** | Free | $0.01-0.10 | $0.01-0.10 |
| **Setup effort** | Medium (per language) | Low | Medium |
| **False positive rate** | Low-Medium | Medium | Lowest |
| **Language support** | Per-tool setup | Any language | Any language |

---

## Recommended Approach

**Option C: Hybrid** is the clear winner for this use case because:

1. The core value proposition of the Prompt Reviewer is **correlating code issues to prompt deficiencies**. Only the LLM can do this. Static tools alone cannot fulfill the agent's purpose.

2. But static tools provide **grounded, reliable issue detection** that makes the LLM review more accurate and reduces hallucination.

3. The cost difference between LLM-only and Hybrid is negligible — static analysis is free. Adding it only improves quality.

### Implementation Notes

The recommended implementation is the **full Hybrid approach**: static analysis for deterministic, reliable issue detection, followed by LLM for deeper review and prompt correlation. Project-specific conventions should also be fed as context to the LLM when available.

---

## Decision

**Pending** — Awaiting team evaluation.

---

## References
- [SPEC.md](./SPEC.md) — Prompt Reviewer Agent specification
- [ARD-001](./ARD-001-capture-method.md) — Capture method decision
- [ARD-002](./ARD-002-storage-format.md) — Storage format decision
