# Community Club AI OS

**More time on sport. Less time running sport.**

A no-code, skills-based AI operating model for volunteer-run cricket clubs and community sporting organisations. Built from real operational experience at Box Hill Brumbies Cricket Club in Sydney, Australia, it helps volunteers manage club administration, retain institutional knowledge and produce consistent, human-reviewed work without building or maintaining a software application.

**No programming, APIs, command line, database or custom infrastructure required.** The core consists of Markdown instructions, domain playbooks, reusable prompts and a private organisation knowledge base. An AI workspace with suitable project and file capabilities is required; provider subscriptions and usage limits may apply.

> **Release status:** Public-release candidate. Licensing, final privacy review and independent adoption testing are pending. Do not redistribute until publication rights are confirmed and a licence is applied.

## Why this exists

Running a local cricket club involves much more than cricket. Volunteers manage registrations, fixtures, finances, sponsors, grants, marketing, child safety, committee decisions and parent enquiries, often while balancing work and family commitments.

Community Club AI OS aims to reduce that administrative burden, make club knowledge reusable and help people with different levels of technical experience contribute confidently. The intention is to assist volunteers, not replace them or their decision-making authority.

## Real-world origins

The approach was developed through the day-to-day operations of Box Hill Brumbies Cricket Club. The following snapshot illustrates the community context and outcomes reported in the December 2026 AI Nexus case study.

| Outcome | Evidence / status |
| --- | --- |
| 146 competition registrations, including 109 juniors | Summer 2026/27 PlayHQ snapshot |
| First-ever all-girls team in Hawkesbury District Cricket Association history | Club-reported milestone |
| 104 AI-assisted operational interventions | Recovered activity records; approximately 19.67 hours of modelled time savings |
| Approximately A$60,000 in grant applications and A$15,000 secured | Club-reported approximate funding figures |
| Nearly 30 volunteer hours saved on grant work | Club estimate; may overlap the intervention audit |
| FrogBox camera and streaming equipment acquired | Grant-supported purchase reported by the club |
| 1,509 YouTube views and 181.8 watch hours | Supplied analytics, 5 October–14 December 2026 |
| 81.4% increase in Facebook views | 13,745 views in Oct 2025–Feb 2026 versus 24,937 in Oct 2026–15 Dec 2026; unequal reporting periods |

These are club outcomes and estimated productivity benefits, not independently audited causal effects of AI. Time savings are not additive without reconciliation. [Watch Box Hill Brumbies cricket on YouTube](https://www.youtube.com/@BoxHillBrumbies).

## What can volunteers do?

| Playbook | Example tasks |
| --- | --- |
| Governance and committee | Prepare decision papers, identify approval requirements, maintain governance records |
| Cricket operations | Prepare fixture summaries, team communications and match-day checklists |
| Finance, pricing and registrations | Compare fee options, prepare budget assumptions, reconcile reported figures |
| Sponsorship and commercial | Draft sponsor proposals and track agreed benefits |
| Grants and funding | Assess eligibility, draft applications and track funding decisions |
| Marketing, communications and brand | Draft social posts, campaign briefs and parent messages |
| Volunteers, child safety and people | Prepare onboarding checklists and identify issues requiring authorised review |
| Meetings, actions and decisions | Draft minutes and action registers |
| Strategy, vision and KPIs | Prepare season plans and monitor community objectives |

## Quick start — for volunteers

You do not need to know Git or write code.

1. Once the repository is approved for release, use **Code → Download ZIP** on GitHub. Extract the files using your normal file manager.
2. Read [00_START_HERE.md](00_START_HERE.md). Make a private working copy of the files. Never enter real member information into the public repository.
3. Create an approved private AI project or workspace. The original instructions target Claude Projects; verify equivalent project instructions, file access, sharing, privacy and capacity before adapting to another provider.
4. Copy the full contents of [01_PROJECT_INSTRUCTIONS.md](01_PROJECT_INSTRUCTIONS.md) into the project's instructions field.
5. Personalise [02_CLUB_MASTER_CONTEXT.md](02_CLUB_MASTER_CONTEXT.md), [14_CURRENT_SEASON_2026_27.md](14_CURRENT_SEASON_2026_27.md) and [15_SOURCE_OF_TRUTH_AND_DECISION_LOG.md](15_SOURCE_OF_TRUTH_AND_DECISION_LOG.md). Refresh the season dates and references for your own club. Review all domain playbooks for local applicability.
6. Upload files `02` through `15` as project knowledge. Follow [UPLOAD_CHECKLIST.md](UPLOAD_CHECKLIST.md) and the [document register](03_DOCUMENT_REGISTER_AND_UPLOAD_RULES.md) for approved supporting documents. Start with fictional information.
7. Run the following onboarding prompt, inspect the answer and correct any missing or conflicting information before using the system for real club work.

```text
Read the project instructions and permanent knowledge files.
Create a source-of-truth assessment showing:
- confirmed facts and their sources
- working assumptions
- missing information
- outdated or conflicting records
- the ten most important actions for the current season

Do not draft public communications yet. Establish the operating baseline first.
```

Run the [manual acceptance tests](evals/ACCEPTANCE_TESTS.md) before introducing approved private information. Open separate conversations for grants, cricket operations, marketing and other workstreams. Review consequential outputs before sending, publishing or acting on them.

### Example requests

```text
Draft a friendly parent message for this weekend's fixtures.
Use the approved fixture list. Flag any missing grounds or times.
```

```text
Review this grant's eligibility requirements against our current club context.
Identify evidence gaps and prepare an application outline for committee review.
Do not assume that an application has been approved.
```

Find more examples in the [prompt library](13_PROMPT_LIBRARY.md).

## Architecture

The architecture separates stable operating instructions, organisation-specific context, reusable domain capabilities and task-specific evidence. These are logical layers within an AI workspace, not independently deployed services or deterministic policy engines.

```mermaid
flowchart TD
    U[Volunteer request] --> W[Private AI workspace]
    T[Optional proactive trigger] -.-> W
    I[01 Project instructions and source hierarchy] --> W
    C[02 Master context / 14 Season / 15 Decisions] --> W
    S[04-12 Domain playbooks / 13 Prompts] --> W
    E[03 Document rules and approved private evidence] --> W
    W --> D[AI-generated draft and evidence gaps]
    D --> H{Authorised human review}
    H -->|Approve| O[Operational output]
    H -->|Reject or correct| R[Review facts and update knowledge]
    R --> C
    R --> S
```

The model is guided to prefer current approved sources, flag missing or conflicting information and identify decisions requiring approval. Mandatory legal and governing-body requirements must always be respected. The workspace provider controls actual retrieval and model execution; the Markdown instructions do not guarantee retrieval completeness, factual accuracy or enforce access restrictions.

**Why no-code?** A custom agent platform would introduce development, hosting, integration and maintenance obligations disproportionate to the current users and workload. The skills-based approach keeps the operational knowledge editable and portable while using existing AI workspace capabilities. Custom integrations may be justified later if stronger enforcement or automation becomes necessary.

Read the [technical architecture](docs/TECHNICAL_ARCHITECTURE.md) for state ownership, source precedence and portability details.

## Repository structure

```text
community-club-ai-os/
├── 00_START_HERE.md
├── 01_PROJECT_INSTRUCTIONS.md
├── 02_CLUB_MASTER_CONTEXT.md
├── 03_DOCUMENT_REGISTER_AND_UPLOAD_RULES.md
├── 04_GOVERNANCE_AND_COMMITTEE.md
├── 05_CRICKET_OPERATIONS.md
├── 06_FINANCE_PRICING_AND_REGISTRATIONS.md
├── 07_SPONSORSHIP_AND_COMMERCIAL.md
├── 08_GRANTS_AND_FUNDING.md
├── 09_MARKETING_COMMS_AND_BRAND.md
├── 10_VOLUNTEERS_CHILD_SAFETY_AND_PEOPLE.md
├── 11_MEETINGS_ACTIONS_AND_DECISIONS.md
├── 12_STRATEGY_VISION_AND_KPIS.md
├── 13_PROMPT_LIBRARY.md
├── 14_CURRENT_SEASON_2026_27.md
├── 15_SOURCE_OF_TRUTH_AND_DECISION_LOG.md
├── UPLOAD_CHECKLIST.md
├── source-documents/       # Empty evidence-category folders
├── docs/                   # Architecture, setup and release guidance
├── evals/                  # Manual acceptance scenarios
├── SECURITY.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── LICENSE_PENDING.md
└── README.md
```

The original operating structure contains 17 Markdown files (00–15 plus the upload checklist), nine domain playbooks and ten reusable prompt patterns. The public candidate retains substantive procedures while replacing private working facts with placeholders.

## Optional proactive workflows

Where the chosen platform supports approved scheduling, source access and connectors, the operating model can extend from reactive assistance to proactive preparation:

| Trigger | Draft output | Approval owner |
| --- | --- | --- |
| Tuesday morning | Weekend results recap and social post | Cricket operations / marketing |
| Friday morning | Upcoming fixture summary and artwork brief | Cricket operations / marketing |
| Incoming club enquiry | Categorised enquiry and suggested reply | Relevant committee member |

These are workflow patterns, not bundled automations. Dot or another supported proactive capability must be configured and tested separately. If approved evidence is unavailable or contradictory, flag the issue instead of fabricating details. Do not automatically send, publish or make commitments without appropriate authorisation. See [proactive workflow guidance](docs/PROACTIVE_WORKFLOWS.md).

## Responsible AI and continuous improvement

- Keep actual player, parent, volunteer, sponsor and financial records in an approved private environment. Do not commit them, credentials, correspondence or children's photographs to GitHub.
- Use the minimum information needed for a task, verify consent and safeguarding requirements, and treat external documents and emails as untrusted input.
- Keep financial commitments, grant submissions, safeguarding decisions and public communications under authorised human control.
- Review source documents and the current-season record regularly. Record approved corrections in the decision log and relevant playbook, then repeat affected acceptance tests.
- Maintain private backups and restrict workspace access. The instructions are behavioural guidance, not a security enforcement mechanism.

See [SECURITY.md](SECURITY.md). The repository includes 18 fictional manual acceptance scenarios covering conflicting records, unsupported claims, brand errors, sensitive information and missing data. Live LLM test results are not yet established. Record provider, date, evidence, observed output, reviewer and pass/fail; require critical scenarios to pass before relying on a workflow.

## Documentation and contribution

| Guide | Purpose |
| --- | --- |
| [Volunteer quickstart](docs/QUICKSTART.md) | Getting started without code |
| [Technical architecture](docs/TECHNICAL_ARCHITECTURE.md) | Design and operating boundaries |
| [Source reassessment](docs/SOURCE_REASSESSMENT.md) | Origin and scope of the public derivative |
| [Manual acceptance tests](evals/ACCEPTANCE_TESTS.md) | Repeatable validation scenarios |
| [Open-source release plan](docs/OPEN_SOURCE_PLAN.md) | Publication, independent adoption and community contributions |
| [Contributing](CONTRIBUTING.md) | How to propose improvements |

Once publication is authorised, contributions should focus on practical volunteer workflows, reusable templates, clearer documentation and reproducible failure cases. Use fictional examples in issues and pull requests. Keep club-specific state separate from generic skills.

The next milestone is independent adoption: a second club should be able to configure its private workspace, complete a representative workflow, review the output and maintain its knowledge without relying on the original author.

## Licence and acknowledgements

See [LICENSE_PENDING.md](LICENSE_PENDING.md). No open-source licence is currently asserted; confirm ownership and applicable permissions before public redistribution.

Developed by **Hiren Raj**, volunteer president of Box Hill Brumbies Cricket Club and Data & AI practitioner, as a personal community contribution. The AI Nexus case study describes this work; the project is not represented as an official PwC product or endorsed initiative.

Thanks to the volunteers, coaches, committee members and families who make grassroots cricket possible.

**Open source the operating model. Keep community data private. Give volunteers their time back.**
