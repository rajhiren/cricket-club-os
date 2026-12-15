# Technical architecture

## Actual logical design (not internal provider mechanics)
```mermaid
flowchart TD
 U[Volunteer request] --> I[01 Project instructions]
 I --> C[02 Master context / 14 Season / 15 Decisions]
 I --> S[04–12 Domain playbooks]
 E[03 Document rules / private evidence] --> C
 P[13 Prompt library] --> S
 C --> D[Draft]
 S --> D
 D --> H{Authorised review}
 H -->|Approve| O[Operational output]
 H -->|Correct| C
```

The source hierarchy in 01 prefers approved constitution, policy, committee decisions and signed agreements, then current governing-body/funder requirements, approved season budget/settings, current trackers, older records, general practice. This is guidance; statutory and mandatory rules must be observed regardless of document order. File 15 compares approval and date, escalates unresolved conflicts and records decisions. File 03 defines dated names, status, owner and review date; permanent concise knowledge versus task-specific evidence. No programmatic enforcement or retrieval guarantee.

## File map
- 00 and checklist: onboarding/bootstrap.
- 01: roles, instructions, authority and QA.
- 02/14/15: private identity, dated state, decision log.
- 03: document taxonomy and lifecycle.
- 04–12: governance; cricket; finance/pricing; sponsorship; grants; marketing; volunteers/child safety; meetings; strategy/KPIs.
- 13: ten reusable prompts.
- source-documents/: empty folder taxonomy; populate only privately.

## Handover
Copy public files, personalise private context, paste instructions, upload 02–15, run manual tests, then use separate workstream chats. Save confirmed corrections in 14/15 and update relevant domain guidance when enduring. Retain superseded copies privately. No automatic learning or model retraining.

## Portability
Plain Markdown is portable; Claude is the original target. Other AI workspaces require separate validation of instruction handling, file limits, retrieval, sharing and rights. Keep human approval and use task-level evidence as needed.
