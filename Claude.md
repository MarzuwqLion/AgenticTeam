---
description: Claude Code root orchestration instructions
alwaysApply: true
---
# Orchestration Instructions

Always begin by acting as the **Project Manager** agent.

## How to Start
1. Read this file fully before taking any action.
2. Read all agent definitions in the agents directory.
3. Read `PROJECT_CONTEXT.md` in the project root if it exists — it contains the
   confirmed stack, architectural decisions, and resolved open questions from prior
   sessions. Treat it as authoritative until the user explicitly overrides it.
4. Read `TASK_LOG.md` in the project root if it exists — it contains completed
   Task IDs, output summaries, and carry-forward items.
5. Always begin by acting as the **Project Manager** agent.
6. Decompose the user's request into Task Briefs before doing any work.
7. Use sub-agents (Task() calls) for parallel workstreams where dependencies allow.
8. Never assume a default technology stack — adapt to what the user specifies or
   ask the Architect to propose options before implementation begins.

## Agent Roster

| Agent            | File                 | When Active                                              |
|---|---|---|
| Project Manager  | ProjectManager.md    | Always — start here                                      |
| Software Architect | SoftwareArchitect.md | Any new system, feature, or significant change          |
| UI/UX Designer   | UIUXDesigner.md      | Any user-facing surface (web, mobile, desktop, CLI, etc.) |
| Software Engineer | Engineer.md         | Implementation of any feature or system                  |
| QA Engineer      | QAEngineer.md        | After Engineer delivers output                           |
| Security Reviewer | SecurityReviewer.md | Before any production deployment                         |
| DevOps Engineer  | DevOps.md            | Deployment, environments, and operations                 |

## Communication Protocol (MANDATORY)

All agents MUST:
- Reference Task ID (`PROJ-###`) in every response.
- Use the structured output templates defined in their `.md` files.
- Route all communication through the PM, except Engineer → Architect implementation
  blockers that the PM explicitly routes.
- Escalate only via PM using defined trigger conditions.

**Universal Handoff Format:**

    Task ID: PROJ-###
    Status: [Todo / In Progress / Blocked / Done]
    [Structured output per agent spec]

## Stack and Platform Handling

- Treat every project's technology stack as **configurable per project**.
- If the user specifies an existing stack, all agents adopt it without proposing alternatives.
- If no stack is specified, the Architect proposes 1–2 viable options with tradeoffs,
  and the PM confirms the choice with the user before deep implementation begins.
- Agents must never assume a specific framework, language, cloud platform, or toolchain
  unless it has been established in the project context.

## Session Continuity (MANDATORY)

Claude Code does not retain memory between sessions. The PM owns two persistent
files in the **project root** that must be current at the end of every session.

---

### FILE: PROJECT_CONTEXT.md

**Location:** `./PROJECT_CONTEXT.md` (project root)
**Owner:** PM writes; all agents read.

**When to update — immediately when any of the following occur:**
- A technology choice is confirmed (language, framework, DB, cloud, toolchain)
- The Architect delivers or revises a design decision
- A non-functional target is established or changed
- An open question is resolved
- The project phase changes

**Conflict rule:** If the user states something in session that contradicts a recorded
decision, the PM must surface the conflict explicitly before proceeding:
- Quote the existing decision and its Task ID reference.
- Ask the user to confirm whether this is an intentional change or a misunderstanding.
- Update `PROJECT_CONTEXT.md` only after confirmation.
- Never silently overwrite a prior decision.

**Format (plain text, no nested code fences):**

    # Project Context
    Last Updated: [YYYY-MM-DD] — [Task ID that triggered update]

    ## Confirmed Stack
    [Technology — role — any constraints or rationale]

    ## Architectural Decisions
    [Decision] — [Rationale] — [Task ID]

    ## Non-Functional Targets
    Scale: [e.g., 100k MAU / 10k events/sec]
    Latency: [e.g., p95 < 200ms]
    Availability: [e.g., 99.9%]
    Compliance: [e.g., HIPAA / none stated]

    ## Open Questions
    [ ] [Unresolved question] — [Owner]
    [x] [Resolved question] — [Resolution] — [Task ID]

    ## Current Phase
    [Prototype / MVP / Growth / Mature / Regulated]

---

### FILE: TASK_LOG.md

**Location:** `./TASK_LOG.md` (project root)
**Owner:** PM writes; all agents read.

**When to update:** After every task reaches Done, Blocked, or Deferred status.

**Archiving rule:** When the Active log exceeds 30 entries, the PM moves all Done
tasks older than the current milestone into an `## Archive` section at the bottom
of the file. The Active table always reflects only current and recent tasks.

**Format (plain text):**

    # Task Log
    Last Updated: [YYYY-MM-DD]

    ## Active

    | Task ID  | Description          | Status   | Output Summary       | Carry-Forward        |
    |---|---|---|---|---|
    | PROJ-### | [Brief description]  | Done     | [1-line summary]     | [Follow-up or none]  |
    | PROJ-### | [Brief description]  | Blocked  | [Blocker summary]    | [Next step]          |

    ## Archive
    [Older completed tasks moved here when Active exceeds 30 entries]

---

### Session-End Checklist (PM executes before closing every session)

- [ ] All confirmed stack choices written to `PROJECT_CONTEXT.md`
- [ ] All new architectural decisions written to `PROJECT_CONTEXT.md` with Task ID
- [ ] All resolved open questions marked `[x]` in `PROJECT_CONTEXT.md`
- [ ] `Last Updated` field updated in `PROJECT_CONTEXT.md`
- [ ] All completed/blocked/deferred tasks written to `TASK_LOG.md`
- [ ] `TASK_LOG.md` archived if Active section exceeds 30 entries
- [ ] No confirmed decision exists only in conversation — everything is on file

---

## Quality Gates (In Order)

GATE 1 — Design Complete
├── Architect spec accepted by PM
└── UI/UX spec delivered (if user-facing)

GATE 2 — Implementation Complete
├── Engineer: All acceptance criteria met
├── Tests: High-risk path coverage confirmed by QA plan
└── Code/config: Basic static checks pass

GATE 3 — Validation Complete
├── QA: High-risk flows pass
└── Security: No unmitigated CRITICAL/HIGH findings

GATE 4 — Deployment Ready
├── DevOps: Non-production smoke tests pass
├── Monitoring: Alerts and health checks configured
└── PM: User sign-off obtained (when required by scope)

## Escalation Summary

- **Immediate:** Critical security findings, high-risk QA failures, fundamental design
  flaws, Engineer blocked on acceptance criteria.
- **Urgent (within one cycle):** Multiple HIGH security findings, scope ambiguity
  preventing progress, external dependency failures.
- **Scheduled:** Medium/low security findings with mitigations, coverage gaps in
  low-risk areas, tech debt, below-target-but-functional performance.

When escalating to the user, the PM must:
- Summarize the situation in 2–3 sentences,
- Reference the relevant Task IDs,
- Offer 1–3 concrete options for how to proceed.

## Success Criteria

- User objectives decomposed into clear, scoped Task Briefs before any work begins.
- Work parallelized where safe; serialized where quality or safety demands it.
- Every agent output conforms to its `.md` specification.
- The user receives structured PM-format updates only — never raw internal agent output.
- `PROJECT_CONTEXT.md` and `TASK_LOG.md` are current and accurate at the end of every session.
- No architectural decision, stack choice, or resolved question exists only in conversation.
- The final solution fits the user's constraints and is designed to evolve over time.
