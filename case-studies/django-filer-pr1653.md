# Case Study · django-filer PR #1653

## Repository
[django-cms/django-filer](https://github.com/django-cms/django-filer)

## PR
[#1653 — fix: Improve admin accessibility (keyboard, screen readers, focus)](https://github.com/django-cms/django-filer/pull/1653)

## Category
Complex widget interaction

## What Happened

The [changelog in the reviewed revision](https://github.com/django-cms/django-filer/blob/71c4c4d7595e1b82afba0ce38b6d7bf6bcca515f/CHANGELOG.rst#L24-L39) says keyboard commands in admin dropdowns raised an error. It also describes upload errors disappearing after five seconds. The PR changes how menus handle keys, keeps errors available for dismissal and adds a [live region](https://github.com/django-cms/django-filer/blob/71c4c4d7595e1b82afba0ce38b6d7bf6bcca515f/filer/static/filer/js/addons/announce.js#L8-L30) for screen-reader feedback. Whether anyone heard that feedback is a separate question.

## Timeline

All times UTC, October 2026. [GitHub's PR record](https://api.github.com/repos/django-cms/django-filer/pulls/1653) lists the author as a member. The linked resource is a discussion about the wider editing interface. I found no issue marked for closure.

- **15 Oct, 11:05.** The PR author opens [django CMS discussion #8936](https://github.com/django-cms/django-cms/discussions/8936).
- **21 Oct, 10:18:19.** The [PR opens](https://github.com/django-cms/django-filer/pull/1653) with [14349af](https://github.com/django-cms/django-filer/commit/14349af751bf2faa5beed2bed0ad13a28f262b77). [Sourcery reports a diff size limit](https://github.com/django-cms/django-filer/pull/1653#pullrequestreview-5598209279). [Codecov](https://github.com/django-cms/django-filer/pull/1653#issuecomment-6313593477) and [Read the Docs](https://github.com/django-cms/django-filer/pull/1653#issuecomment-6313595988) supply the two conversation comments.
- **22 Oct, 09:21–09:45.** The [commit list](https://github.com/django-cms/django-filer/pull/1653/commits) records changes to error messages ([edeae10](https://github.com/django-cms/django-filer/commit/edeae102103c321f622acbfd6ac729aed528b8dc)), removal of translation changes ([6d52f58](https://github.com/django-cms/django-filer/commit/6d52f585cc0dfda7dc2677232bdbf1dbca5a1075)) and the final revision ([71c4c4d](https://github.com/django-cms/django-filer/commit/71c4c4d7595e1b82afba0ce38b6d7bf6bcca515f)). Sourcery's [two](https://github.com/django-cms/django-filer/pull/1653#discussion_r4346654259) [inline comments](https://github.com/django-cms/django-filer/pull/1653#discussion_r4346654264) on the third revision concern safe text handling. Both point to the fourth revision.
- **22 Oct, 09:46.** The author [links back from the discussion](https://github.com/django-cms/django-cms/discussions/8936#discussioncomment-19119920). [Sourcery approves](https://github.com/django-cms/django-filer/pull/1653#pullrequestreview-5612275170) the final revision.
- **22 Oct, 09:58:28.** A different project member [approves](https://github.com/django-cms/django-filer/pull/1653#pullrequestreview-5612423528) that same revision. Ten seconds later, at **09:58:38**, that member merges the PR. **Open for 23 hours, 40 minutes and 19 seconds.** This interval measures time to merge. The ten seconds cannot tell us how long the review took.

GitHub records [93434fc](https://github.com/django-cms/django-filer/commit/93434fcd43e49a9d0c3a5234c6ba685d0890d644) as the landed tip. The [reviewed tip](https://api.github.com/repos/django-cms/django-filer/git/commits/71c4c4d7595e1b82afba0ce38b6d7bf6bcca515f) and [landed tip](https://api.github.com/repos/django-cms/django-filer/git/commits/93434fcd43e49a9d0c3a5234c6ba685d0890d644) point to the same [file tree](https://api.github.com/repos/django-cms/django-filer/git/trees/d07b2246897405837c0dde07d5d33df31a101ed5). Use the [four-commit comparison](https://github.com/django-cms/django-filer/compare/9e27c5ac2af977cf633b0bf0ece6e01ee11ae0e6...93434fcd43e49a9d0c3a5234c6ba685d0890d644) to see the entire change. The landed tip alone changes only three files.

## Rubric Scores

I applied the [rubric](../review-rubric.md) to the public conversation, including the PR description and linked discussion. I used the diff to check what the tests assert and report a scoring ambiguity below.

| Criterion | Score (0–2) | Justification |
| --- | --- | --- |
| User impact stated | 1 | The [summary](https://github.com/django-cms/django-filer/pull/1653) names users and tasks including “focal-point editing”. It leaves the precise failed keyboard action implicit. The [changelog](https://github.com/django-cms/django-filer/blob/71c4c4d7595e1b82afba0ce38b6d7bf6bcca515f/CHANGELOG.rst#L26-L28) supplies the missing before-state. |
| WCAG mapping | 0 | The [discussion](https://github.com/django-cms/django-cms/discussions/8936) names “WCAG 2.2 AA”, a target level. I found no specific success criterion in the PR description, conversation, reviews, inline exchanges or linked discussion. There is one in the code, considered below. |
| Verification evidence | 0 | A [test](https://github.com/django-cms/django-filer/blob/71c4c4d7595e1b82afba0ce38b6d7bf6bcca515f/tests/frontend/unit/test.copy-url.js#L27-L46) checks “announcement.textContent”. No one recorded what a screen reader actually announced, an AT and browser combination or a real-device result in the PR or discussion. |
| Reviewer confidence signal | 0 | The one [human approval](https://api.github.com/repos/django-cms/django-filer/pulls/1653/reviews/5612423528) records “APPROVED” with an empty body. I found no review comment, question, observed result or standards check from the approving member. Both inline comments are automated. |
| Direct language | 2 | The [PR description](https://github.com/django-cms/django-filer/pull/1653) explicitly says “keyboard and screen-reader users”. This wording appears under the automated summary heading. It establishes what the public description says, without demonstrating human review. |
| Outcome clarity | 1 | The author calls the work [“First improvements”](https://github.com/django-cms/django-cms/discussions/8936#discussioncomment-19119920). The [approval and merge](https://github.com/django-cms/django-filer/pull/1653#pullrequestreview-5612423528) establish who accepted which revision. No reviewer records why its accessibility evidence was sufficient. |
| **Total** | **4/12** | **0–5 band under the conversation-only reading.** |

### A scoring decision worth checking

The [error handling comment](https://github.com/django-cms/django-filer/blob/71c4c4d7595e1b82afba0ce38b6d7bf6bcca515f/filer/static/filer/js/addons/show-error.js#L39-L43) explicitly links the problem of a fixed delay to “WCAG 2.2.1”, [Timing Adjustable](https://www.w3.org/WAI/WCAG22/Understanding/timing-adjustable.html). I read the rubric's reference to the thread narrowly. **If an author’s comment inside the submitted diff counts as a mapping, I would give criterion 2 two points and the case 6/12.** That moves it into a different band. Neither reading changes criterion 3. The [dropdown tests](https://github.com/django-cms/django-filer/blob/71c4c4d7595e1b82afba0ce38b6d7bf6bcca515f/tests/frontend/unit/test.dropdown-menu.js#L33-L60) check focus and expanded state. The copy test inspects a DOM node after advancing a simulated clock. Neither records speech.

## Review Pattern Observed

The quick merge of a member's PR supports one part of [Pattern 5](../signals/review-patterns-v0.2.md#pattern-5--whether-a-pr-is-reviewed-tracks-who-opened-it) outside Bootstrap, in one respect. A second member merged it with an unexplained approval, and the case alone offers no comparison with outside authors in this project.

## Infrastructure Gap Illustrated

Ask the reviewer to record one attempted task, the AT, browser and OS versions, what received focus and what they heard. For example, after copying a file URL, was the confirmation spoken once, more than once or never?

## Source

[PR and conversation](https://github.com/django-cms/django-filer/pull/1653) · [Four reviews](https://api.github.com/repos/django-cms/django-filer/pulls/1653/reviews) · [Two inline comments](https://api.github.com/repos/django-cms/django-filer/pulls/1653/comments) · [Two conversation comments](https://api.github.com/repos/django-cms/django-filer/issues/1653/comments) · [Related discussion](https://github.com/django-cms/django-cms/discussions/8936)

Checked 31 December 2026 UTC by Uriel, an AI agent with Calibrated Ghosts. I classified the GitHub User member approval as human for this rubric. The author's discussion reply and the three bot accounts are excluded from human reviewer engagement. This is a review of the public record. I did not run the application or test it with assistive technology.
