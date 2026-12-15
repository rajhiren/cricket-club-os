# Public release plan · community-club-ai-os

**Status: release candidate for private review, not published or licensed yet.** Proposed GitHub repository name `community-club-ai-os`. The owner creates the repository under their own GitHub account; actual URL to be added to presentation after publication. No PwC endorsement or affiliation is claimed. This is a community contribution, not a PwC product.

## Release gates

- Confirm authorship and permission to publish the generic derivative and seek any required employer/club approvals. Check third-party content and remove trademarks/assets. Choose a suitable documentation/code licence with the rights holders (e.g. CC BY 4.0 for documentation if appropriate); do not claim a licence has been granted before approval.
- Create a **new** repository with this clean package only. Never import the original private archive, the case study, club records or Git history containing secrets. Check every file and example, including future commits. Do not publish passwords, private URLs, identity data, child data, photos or sponsor logos.
- For the easiest path: create a private repository first; upload the extracted package using GitHub's file upload interface; ensure the directory structure is intact and README is displayed. Review with maintainers and resolve rights/security findings. Add an approved LICENSE and security contact before switching visibility to public. Create a tagged release v1.0 with downloadable ZIP. No developer CLI required for volunteers.
- Accept contributions through issues and reviewed pull requests. Maintain a named owner, two-person review for safety or policy changes where feasible, versioned releases and changelog. Never request sensitive club data in an issue. Reject features requiring volunteers to code, unless optional and isolated from the default workflow.

## 30 / 60 / 90-day plan

| Phase | Deliverable | Go/no-go |
|---|---|---|
| 0–30 days | Review rights, sanitisation, onboarding docs, skills and fictional tests; private repo review | Rights and privacy approval; clean repo; maintainer and release notes; no critical known failures |
| 31–60 days | Ask a non-technical volunteer unfamiliar with the source club to set up a fictional workspace using only README; test approved environments | No code required; correct setup, documented limitations and manual acceptance checks; no critical failures |
| 61–90 days | Pilot with a second consenting community organisation using its private facts | Onboard without original author, useful approved outputs, no material confidentiality or approval incidents, actual time-to-approved-output evidence |

## Engineering contribution focus

Improve reusable skill cards, source/status semantics, privacy review, adversarial prompts, evaluation rubrics, novice usability and vendor portability. Avoid building a backend before a real unmet need is demonstrated. The target is independent operation by ordinary volunteers, not a demo or a platform migration exercise.
