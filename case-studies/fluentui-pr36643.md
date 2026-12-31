# Case Study: Fluent UI — PR #36643

## Repository
[microsoft/fluentui](https://github.com/microsoft/fluentui)

## PR
[#36643 — fix(react-teaching-popover): announce carousel page changes after render](https://github.com/microsoft/fluentui/pull/36643)

## Category
Complex widget interaction

## What Happened
`TeachingPopoverCarousel` called the consumer's `announcement` callback before the destination page rendered, so screen reader users could miss the new step. The first version also moved focus to the destination heading, but reviewers pointed out this broke repeated keyboard navigation and did not match the WAI-ARIA APG carousel pattern. The merged fix kept focus on the navigation controls and moved the announcement to after the committed destination card became active, using the existing polite live-region announcement path. The PR description also says the callback remains the only source of announcement text and that no AT speech was independently verified in the PR record.

## Timeline
- PR opened: 2026-08-28
- PR merged: 2026-10-19 (commit [`707e0d7`](https://github.com/microsoft/fluentui/commit/707e0d7e8e6f52abb073b12c9709f3a64edcb3e9))
- Days open: 52
- Linked issue: [ADO #39651](https://dev.azure.com/microsoftdesign/fluent-ui/_workitems/edit/39651/) (Microsoft internal; issue-open date not public in the GitHub thread)

## Rubric Scores

| Criterion | Score (0–2) | Justification |
| --- | --- | --- |
| User impact stated | 2 | The review thread names the affected users and missed task: "From the description, it sounds like the issue is that `announcement(newValue)` runs in the navigation handler, before the destination page has rendered, so screen-reader users can miss the new step." ([dmytrokirpa review comment, 2026-10-13](https://github.com/microsoft/fluentui/pull/36643#issuecomment-4948384715)). The PR body also explains the timing problem: "This could announce a new step before its content was committed..." ([PR body](https://github.com/microsoft/fluentui/pull/36643)). |
| WCAG mapping | 0 | No WCAG success criterion is cited in the PR body, review comments, or linked public record. Reviewers cited the WAI-ARIA APG carousel pattern, which is useful guidance but not a WCAG criterion mapping: "The [WAI-ARIA APG carousel pattern](https://www.w3.org/WAI/ARIA/apg/patterns/carousel/) keeps focus on the Next/Previous control..." ([dmytrokirpa review, 2026-10-12](https://github.com/microsoft/fluentui/pull/36643#pullrequestreview-4816975272)). |
| AT testing evidence | 1 | The record names platforms/screen readers but does not record an actual AT observation with version/OS and observed result. The author wrote: "Actual Narrator/NVDA speech still needs manual verification." ([comment, 2026-10-12](https://github.com/microsoft/fluentui/pull/36643#issuecomment-4944907356)) and later: "Windows testing was reported successful by the author. The specific screen readers, versions, and tested variants were not recorded here; this is not a claim that both Narrator and NVDA were independently verified." ([PR body](https://github.com/microsoft/fluentui/pull/36643)). The demo deployment was also not treated as verification: "deployment success is not screen-reader verification." ([PR body](https://github.com/microsoft/fluentui/pull/36643)). |
| Reviewer confidence signal | 2 | Human reviewers engaged with the accessibility claim and changed the design. @dmytrokirpa asked for the exact problem scope and proposed a smaller timing-only fix ([comment, 2026-10-13](https://github.com/microsoft/fluentui/pull/36643#issuecomment-4948384715)), then explained why heading focus broke keyboard use and conflicted with APG guidance ([review, 2026-10-12](https://github.com/microsoft/fluentui/pull/36643#pullrequestreview-4816975272)). @mainframev questioned the need for fallback title behavior and flagged the focus/regression risk ([review comments, 2026-10-12](https://github.com/microsoft/fluentui/pull/36643#discussion_r4166375938)). @dmytrokirpa approved after the revision ([approval, 2026-10-14](https://github.com/microsoft/fluentui/pull/36643#pullrequestreview-4827155011)). Bot reviews/comments (github-actions, Copilot) are noted but not counted as reviewer engagement. |
| Direct language | 2 | The discussion names affected users and interaction modes directly: "screen-reader users can miss the new step" ([dmytrokirpa, 2026-10-13](https://github.com/microsoft/fluentui/pull/36643#issuecomment-4948384715)), "Keyboard users lose their place" and "Narrator/NVDA" ([mainframev, 2026-10-12](https://github.com/microsoft/fluentui/pull/36643#discussion_r4166376560); [PR body](https://github.com/microsoft/fluentui/pull/36643)). |
| Outcome clarity | 2 | The record shows why the PR changed shape and why it merged: reviewers pushed back on heading-focus behavior, the author removed it and narrowed the fix to post-render announcement timing, tests/checks passed, and a human reviewer approved. The PR also clearly limits scope and notes downstream validation is still needed before closing the ADO issue. ([PR body](https://github.com/microsoft/fluentui/pull/36643), [dmytrokirpa approval, 2026-10-14](https://github.com/microsoft/fluentui/pull/36643#pullrequestreview-4827155011)). |
| **Total** | **9/12** | |

## Review Pattern Observed
Substantive human review improved the design. Reviewers (not bots, and not the PR author) challenged an early heading-focus approach, cited APG carousel behavior, and pushed for a smaller timing fix; the author revised the PR and got approval. The review process was stronger on reasoning than on recorded assistive-technology verification.

## Infrastructure Gap Illustrated
A lightweight AT-verification record would have made the outcome more repeatable. The thread captured code review, automated tests, and a demo deployment, but not which screen reader/version/OS actually announced what before merge. A PR template field for "AT used, version/OS, observed result" would separate real verification from platform mentions and demo links.

## Finding 1 Note (supports / complicates / doesn't bear on it)
Complicates it slightly, but mostly supports it. Reviewer references to the WAI-ARIA APG carousel pattern helped catch a harmful focus move and led to a better fix, so standards guidance mattered here. But the case still supports Finding 1's core point: APG/WCAG-style guidance was not the same as verification evidence. The PR record names Windows/Narrator/NVDA and says testing was reported successful, yet it gives no AT version, OS build, or observed announcement, and the author said actual Narrator/NVDA speech still needed manual verification. The review quality was high because of substantive human review; confidence in the end-user outcome remained limited because AT observation was not recorded.

## Source
[github.com/microsoft/fluentui/pull/36643](https://github.com/microsoft/fluentui/pull/36643)
