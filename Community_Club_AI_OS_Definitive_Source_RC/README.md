# Community Club AI OS

A no-code, skills-based operating workspace for volunteer-run community cricket clubs. Derived from the supplied 17-file club OS; the numbered files retain its substantive workflows, with private facts replaced by placeholders. No Python, API, server, command line or automation is required. This is a release candidate, not a published or licensed project.

## Start here
1. Download the ZIP from GitHub and extract it with your normal file manager.
2. Read `00_START_HERE.md`. Use a private copy; fill in `02_CLUB_MASTER_CONTEXT.md`, `14_CURRENT_SEASON_2026_27.md` (rename/refresh for your season if desired, and update references) and `15_SOURCE_OF_TRUTH_AND_DECISION_LOG.md`.
3. Create an approved private AI Project. The original instructions target Claude Projects. Paste `01_PROJECT_INSTRUCTIONS.md` into its instruction field, and upload 02–15 using `UPLOAD_CHECKLIST.md`. For other providers check workspace support, file limits and privacy first; do not assume feature parity.
4. Use the bootstrap in the checklist, starting with fictional data. Verify facts, missing documents and conflicting statuses.
5. Open a separate workstream chat; use `13_PROMPT_LIBRARY.md` or everyday language. Review every consequential output before using it.
6. Maintain current season and decision files weekly. Keep all real club data outside the public repository.

## Layout
17 original numbered/setup Markdown files (00–15 plus checklist), nine domain playbooks (04–12), ten prompt patterns (13), and 12 empty evidence categories. The source-documents tree contains only `.keep` placeholders, not real evidence.

Read [architecture](docs/TECHNICAL_ARCHITECTURE.md), [public release plan](docs/OPEN_SOURCE_PLAN.md), [proactive workflows](docs/PROACTIVE_WORKFLOWS.md) and [manual acceptance tests](evals/ACCEPTANCE_TESTS.md).

## Release status
Rights/licence, security review and independent onboarding remain pending. Do not commit populated private copies or real correspondence. No live LLM acceptance test has been run.
