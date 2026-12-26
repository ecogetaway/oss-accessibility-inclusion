# Product Accessibility QA Template

**Version 0.1, draft.** No product team has tried it yet. If you use it, please [tell us what worked and what did not](https://github.com/ecogetaway/oss-accessibility-inclusion/issues/new/choose).

![Product accessibility QA in five parts: the change, the checks, the human check by a second person, the score out of 12, and the decision. The four decisions are not ready, needs a human check, ready with follow-ups, and ready.](../docs/images/product-qa-overview.svg)

Use one copy for each change that people will see, hear or operate: a new feature, a redesign or a bug fix. It answers two questions:

1. **Can this change go out?** That is the decision.
2. **How good is the evidence behind that decision?** That is the score out of 12.

Keep the two apart. A well-documented change can still have a barrier that must stop it.

The six questions come from the [review rubric](../review-rubric.md) in our open source study. That rubric scores how pull requests were reviewed. This version rewords it for product teams and adds the checks and the decision.

## Part 1. The change

| Item | Fill in |
|:-----------------------|:---------------------------------------------|
| Product and version | |
| What changed | |
| Link to ticket, design or pull request | |
| Screens or steps affected | |
| Person responsible for the change | |
| Planned release date | |
| Accessibility target, such as WCAG 2.2 AA | |

**Does it affect anything a person sees, hears or operates?** Yes / No

If the answer is no, write the reason here and stop. No score is needed.

## Part 2. The checks

Write **Pass**, **Fail**, **Not checked** or **Does not apply**. Never leave a blank, and never write Pass for something nobody tried.

| Check | Result | Who or what checked it, and what happened |
|:--------------------------------------------|:-------------|:------------------------------|
| **Keyboard.** Every step can be completed without a mouse, and focus never gets stuck. | | |
| **Focus.** You can always see where you are, and the order makes sense. | | |
| **Names.** Every button, link and field has a name that says what it does, and images that carry meaning have a text description. | | |
| **Contrast.** Text and controls meet the contrast level in your target. | | |
| **Zoom.** At 200% text size and at 400% zoom, nothing is lost or cut off. | | |
| **Errors.** Mistakes are explained in words, not by colour alone. | | |
| **Movement and time.** Motion can be reduced, and time limits can be extended. | | |
| **Sound and video.** Video has captions, and nothing depends on sound alone. | | |
| **Automated scan.** Name the tool and version, and list what it found. | | |
| **Screen reader or real device.** A person completed the task with it. | | |

An automated scan or a bot can help with every row except the last, which needs a person. These are basic checks, not a full WCAG review.

## Part 3. The human check

| Item | Fill in |
|:-----------------------|:---------------------------------------------|
| Who tested (not the person who made the change) | |
| Screen reader or device, with version | |
| Browser and operating system, with versions | |
| Steps followed | |
| What they heard or saw | |
| Could they finish the task? | |
| Date | |

Use a role or initials if the tester prefers. Do not record a tester's disability or health details.

## Part 4. The score

Score only what is written down. If it is not in the record, it scores 0, even if someone remembers doing it.

| Question | 0 | 1 | 2 | Score |
|:----------------|:----------------|:--------------------|:----------------------|:-----|
| **1. User impact.** Who was affected, and what could they not do? | Not stated | The people or the task, but not both | Both are named | |
| **2. Accessibility rule.** Which WCAG rule does this relate to? | None named | WCAG is mentioned, but no specific rule | The rule's number and name | |
| **3. Test evidence.** Was it tried with a real screen reader or device? | No, or only automated or bot checks | Tried, but a detail is missing, or only by the person who made the change, or not on the final version before release | Before release, a second person tried the final version and recorded the tool or device, the version and the result | |
| **4. Reviewer.** Did a reviewer look at the accessibility claim? | No review, or approval only | Some useful questions or comments | They tested it, or examined the claim closely | |
| **5. Direct language.** Are the affected people named? | Only "accessibility" | Named once or loosely | Named clearly, such as "NVDA users" | |
| **6. Clear outcome.** Would a newcomer know what was decided and why? | No | Partly | Yes, including anything left open | |
| **Total out of 12** | | | | |

| Total | What it suggests |
|:----------|:------------------------------------------------------------|
| 10 to 12 | Strong evidence. The process looks repeatable. |
| 6 to 9 | Some good evidence, but it depends on individual people. |
| 0 to 5 | Little or no structured accessibility review. |

These bands come from a study of seven pull requests, so treat them as a guide. They have not been tested on product releases.

## Part 5. The decision

Work down the list and choose the first one that fits.

1. **Not ready.** A known problem stops someone from finishing a main task, or the human check failed.
2. **Needs a human check.** There is no complete record of a second person trying the final version with a real screen reader or device before release (question 3 scores below 2).
3. **Ready with follow-ups.** The human check passed. Smaller problems or unchecked items remain, and each has an owner and a date.
4. **Ready.** The human check passed, and every row in Part 2 is Pass or Does not apply.

| Item | Fill in |
|:-----------------------|:---------------------------------------------|
| Decision | |
| Reason, in one or two sentences | |
| Decided by (a person, never a bot) | |
| Date | |

| Follow-up | Who is affected | Owner | Due date |
|:------------------------------|:--------------------|:-------------|:-------------|
| | | | |
| | | | |

**Told the person who reported the problem?** Yes, with link / No / Nobody reported it

This record supports a product decision. It does not certify that the product meets WCAG or any law.

## Example

*Invented for illustration. The product, people and results are not real.*

**Change:** the date picker in a clinic booking form can now be used from the keyboard. **Affects people:** yes.

| Question | Score | Why |
|:------------------------|:------|:-------------------------------------------------|
| 1. User impact | 2 | "Keyboard-only users could not choose an appointment date." |
| 2. Accessibility rule | 2 | 2.1.1 Keyboard |
| 3. Test evidence | 0 | An automated scan passed. No person has tried it. |
| 4. Reviewer | 1 | The reviewer asked about the Escape key but did not test it. |
| 5. Direct language | 2 | "Keyboard-only users" |
| 6. Clear outcome | 1 | The fix is explained. The open question about Escape is not. |
| **Total** | **8** | |

**Decision:** Needs a human check. The score of 8 looks reasonable, but nobody has shown that a person can now book an appointment.

**Next step:** ask a colleague who did not build it to book an appointment using NVDA and the keyboard, then complete Part 3.
