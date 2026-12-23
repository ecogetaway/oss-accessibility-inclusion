# FOSS United grant application notes: a11y-signals

Applicant: Sanjay Chari (Bengaluru, India), sole maintainer, OSS Infrastructure Initiative. Prepared 14 Dec 2026 and finalised 23 Dec 2026 against repository commit 59fe870 (10 Dec 2026). This page answers the questions in the FOSS United grants thesis (https://fossunited.org/grants/thesis). Facts link to their source. Where something is my judgement rather than a checked fact, it says so.

## What already exists (permalinks, commit 59fe870)

| Artefact | Link |
| --- | --- |
| Review rubric (6 criteria, 0-2 each, 12 points) | https://github.com/ecogetaway/oss-accessibility-inclusion/blob/59fe870eaa3414bb83a0c766c3da2d31dd245c20/review-rubric.md |
| Seven scored case studies (index) | https://github.com/ecogetaway/oss-accessibility-inclusion/blob/59fe870eaa3414bb83a0c766c3da2d31dd245c20/case-studies/README.md |
| Draft schema a11y-signals.yml v0.1 | https://github.com/ecogetaway/oss-accessibility-inclusion/blob/59fe870eaa3414bb83a0c766c3da2d31dd245c20/signals/a11y-signals.schema.yml |
| Two worked examples of the file | https://github.com/ecogetaway/oss-accessibility-inclusion/blob/59fe870eaa3414bb83a0c766c3da2d31dd245c20/signals/examples/ |
| Cross-case patterns (v0.2) | https://github.com/ecogetaway/oss-accessibility-inclusion/blob/59fe870eaa3414bb83a0c766c3da2d31dd245c20/signals/review-patterns-v0.2.md |
| Roadmap | https://github.com/ecogetaway/oss-accessibility-inclusion/blob/59fe870eaa3414bb83a0c766c3da2d31dd245c20/roadmap.md |
| Plain-language explainer | https://github.com/ecogetaway/oss-accessibility-inclusion/blob/59fe870eaa3414bb83a0c766c3da2d31dd245c20/docs/OSS-A11y-Simple-Explainer.md |
| Guide to the three tools (PR template, ACCESSIBILITY.md, signals file) | https://github.com/ecogetaway/oss-accessibility-inclusion/blob/59fe870eaa3414bb83a0c766c3da2d31dd245c20/docs/three-tools-guide.md |
| Templates | https://github.com/ecogetaway/oss-accessibility-inclusion/blob/59fe870eaa3414bb83a0c766c3da2d31dd245c20/draft-templates/ and https://github.com/ecogetaway/oss-accessibility-inclusion/blob/59fe870eaa3414bb83a0c766c3da2d31dd245c20/templates/ |
| Licence (Apache-2.0) | https://github.com/ecogetaway/oss-accessibility-inclusion/blob/59fe870eaa3414bb83a0c766c3da2d31dd245c20/LICENSE |
| Archived release (Zenodo DOI) | https://doi.org/10.5281/zenodo.24896418 |

Not built: the validator and GitHub Action. No project has adopted the file. No partners. 3 stars, 1 fork (14 Dec 2026).

## Thesis criteria, answered

1. **Indian origin; maintainers in India?** The maintainer is in Bengaluru and is the only one. The seven case studies cover non-Indian projects (Bootstrap, MUI, VS Code, Storybook). I would extend the corpus to Indian-origin projects; I have not yet identified which qualifying pull requests exist.
2. **Who is behind it; FOSS experience; full-time?** One person. Published in CACM Blog, DevOps.com and Bootcamp/Medium. Three merged Hindi localisation PRs (Open WebUI #23745, openstatus #2193, listmonk #3205); two PyPI tools (i18n-security-lint, readme-ci). My public open-source record starts in 2026, so it is short. I will work on this full-time; the INR 25,000/month maintainer line in the budget is a modest cost-offset stipend (I am self-funding the remainder), keeping the total ask at INR 6,00,000 while reserving INR 1,70,000 for assistive-technology advisers and an independent second scorer. I am not an accessibility specialist, which is why the budget pays advisers who use assistive technology.
3. **Use case; who can comment?** The use case is a contributor or maintainer asking whether a project can verify an accessibility fix with real assistive technology. No project or accessibility organisation has endorsed or adopted this work, so I name no one.
4. **Users and impact?** None yet. Impact so far is evidence only: seven scored cases (scores 4 to 9 out of 12; none reaches the 10-12 band).
5. **Crowded space? Alternatives?** Related prior art exists: mgifford/ACCESSIBILITY.md, a Markdown convention for stating a project's accessibility posture (https://github.com/mgifford/ACCESSIBILITY.md; it describes itself as experimental). My reading, from its README and template only, is that it does not score how pull requests were verified and has no machine-readable review-capacity file with a validator. That is my judgement, not a survey.
6. **Niche size?** Not quantified. I do not claim a number.
7. **Institutional, community or individual?** Individual.
8. **What support is needed?** Developer time and paid adviser time. Not infrastructure: GitHub, Zenodo and the project's own hosting cost nothing today.
9. **Funding elsewhere?** No funding received for this work. Requests made in December 2026, none confirmed: Mozilla Fellowship (letter of intent submitted 14 Dec 2026), Global Disability Innovation Hub / AT2030, APNIC Foundation, FLOSS/fund, and a round of Indian philanthropy and corporate CSR enquiries (including Cognizant Foundation, SBI Foundation, Tech Mahindra Foundation, and others). If another funder awards money for overlapping items, I will inform FOSS United and re-scope so nothing is double-funded.
10. **Sustainable in 5 years?** Not guaranteed. The plan is to publish the schema and rubric openly, invite a standards or community group to take stewardship, and keep all outputs under Apache-2.0 so others can continue without me. No group has agreed.
11. **Knowledge commons?** Yes. Rubric, schema, case studies and templates are open data and documents under Apache-2.0.

## Limits of the evidence

Seven pull requests are a convenience sample scored by one rater, so the findings are patterns in these cases, not rates. Part of the grant pays an independent second scorer for the new cases. The case-study scores in the Bootcamp article predate re-verification; the repository is current.

## Worked examples

**Rubric excerpt: criterion 3, verification evidence** (https://github.com/ecogetaway/oss-accessibility-inclusion/blob/59fe870eaa3414bb83a0c766c3da2d31dd245c20/review-rubric.md)

| Score | Meaning |
| --- | --- |
| 0 | No verification recorded. Automated unit tests do not count. |
| 1 | An AT or platform is named, but version/OS or observed result is missing; or the evidence predates the fix and was never repeated. |
| 2 | Named AT or platform, plus version/OS, plus what was observed, recorded by a second party before merge. |

**One scored case: MUI #48572, 9/12** (https://github.com/ecogetaway/oss-accessibility-inclusion/blob/59fe870eaa3414bb83a0c766c3da2d31dd245c20/case-studies/mui-material-ui-pr48572.md). Highest score in the corpus. A second person re-tested with VoiceOver before approving, but wrote only "tested the fix with VO+Chrome/Safari": no version, no OS, no observation, so criterion 3 scores 1 of 2. WCAG mapping scores 0. The best-reviewed case still lacks recorded evidence, which is the gap the file and validator address.

**This repository's own signals file, filled in honestly** (https://github.com/ecogetaway/oss-accessibility-inclusion/blob/59fe870eaa3414bb83a0c766c3da2d31dd245c20/signals/examples/oss-accessibility-inclusion.a11y-signals.yml): declares WCAG 2.2 AA as target, no AT-experienced reviewer, an empty AT test matrix and issue/PR templates that require a WCAG mapping and AT verification.

## What the grant would pay for

**Ask:** INR 6,00,000, one-time, over 12 months, paid in 4 milestone tranches of INR 1,50,000 (full-time commitment).

**Scope:** validator and GitHub Action for `a11y-signals.yml`; rubric v1.0 revised with paid assistive-technology advisers; ten new scored case studies (at least five Indian-origin projects, subject to qualifying pull requests existing); one community post or talk per quarter.

### Milestones (months from award)

| Milestone | Month | Tranche | Deliverables |
| --- | --- | --- | --- |
| M1 | Month 3 | INR 1,50,000 | Validator v0.1 published; assistive-technology advisers engaged; 3 new scored case studies |
| M2 | Month 6 | INR 1,50,000 | GitHub Action released and tested on 5 real public repo files; rubric v1.0-rc; 6 case studies cumulative |
| M3 | Month 9 | INR 1,50,000 | Rubric v1.0 published with credited adviser changelog; 8 case studies cumulative |
| M4 | Month 12 | INR 1,50,000 | 10 case studies cumulative; schema updated to match validator; public final report including what failed |

### Budget (INR 6,00,000 total)

| Line item | Basis | Amount (INR) |
| --- | --- | --- |
| Maintainer stipend (full-time) | Modest cost-offset of INR 25,000/month x 12 (self-funding the remainder) | 3,00,000 |
| Assistive-technology advisers | 3 advisers x 20 hours x INR 2,000/hour | 1,20,000 |
| Independent second scorer | 10 case studies x INR 5,000 | 50,000 |
| Test devices and software | Assistive-technology / device testing | 40,000 |
| Community engagement | Quarterly posts, talks, or workshops | 40,000 |
| Contingency and tax buffer | Buffer for taxes and unforeseen costs | 50,000 |
| **Total** | | **6,00,000** |

**Out of scope:** a standards-body proposal, a multi-project pilot programme, a field study, and any commercial audit service.
