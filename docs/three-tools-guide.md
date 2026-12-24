# Three Tools for Accessible Pull Requests

This guide is for maintainers, contributors, students, and accessibility testers. You can use it without being an accessibility specialist. It shows three small text files. Their job is to make one check ordinary: before a change is accepted, someone tries it the way a disabled person would, and writes down what happened.

The examples use **Nimbus**, a small free toolkit for building websites. Nimbus is invented. So are Sam, Meera, and every detail of the Theme menu. Nothing in that story is a result from a real test.

The seven real cases are written up in the [case studies folder](../case-studies/), and in plain language in [The Seven PRs, Explained](../seven-prs-explained.md). This guide uses only the scores and facts recorded there. It does not rescore anything.

## Why these tools exist

Accessibility fixes are often merged after someone reads the code, or after automated tests pass. An automated test checks that the program did what the author wrote. Hearing a screen reader, or trying a physical phone, is a separate check.

A screen reader speaks what is on the screen, or sends it to a Braille display. VoiceOver is built into Apple devices. NVDA is a free screen reader for Windows. TalkBack is the screen reader built into Android phones.

A pull request is a proposed change waiting to be accepted. Merging means accepting it into the project.

The [review rubric](../review-rubric.md) scores that decision, on the review, out of 12. Six questions, 0 to 2 points each:

1. **User impact.** Who was affected, and what could they not do?
2. **WCAG mapping.** Which numbered rule is this change meant to meet?
3. **Verification evidence.** Did a second person try a real screen reader or a real device, and write down the tool, the version, and what they observed, before the change was accepted?
4. **Reviewer confidence.** Did a reviewer engage with the accessibility claim? An empty approval, or no review, scores low.
5. **Direct language.** Are the people named, for example "NVDA users on Windows"? The word "accessibility" on its own is too vague to score full marks.
6. **Outcome clarity.** Can a newcomer tell why the change was accepted, stalled, or turned down, without guessing?

WCAG means the Web Content Accessibility Guidelines, from the W3C. A success criterion is one numbered rule, such as 4.1.2 Name, Role, Value. WCAG has three levels. A is the baseline. AA includes every A rule and adds more. AAA is stricter. A project names a level to say which bar it is aiming at.

The seven case studies show the same gap. Bootstrap's one-time-password fix had the strongest written reasoning in the set and scored 7 out of 12. Nobody recorded a screen reader. The author merged it in about 13 and a half hours. Problems were reported within a week. The follow-up is the one case that scores 2 for verification: the maintainer had no iPad and asked someone who did to re-test. MUI scores highest, 9 out of 12. A reviewer used VoiceOver and left a short comment, with no version and no note of what they heard. An outside Bootstrap fix waited about eleven months with no review. Storybook's language fix had a careful automated review and an empty human approval. Nobody recorded a screen reader. In the VS Code case, the report said only the accessibility tester could close it. Someone else closed it three days after the fix was merged. A contrast reading arrived a week after that.

These files ask for the missing pieces in writing. A filled form, with nobody listening, is still a gap.

One invented fix runs through the guide. Nimbus has a Theme menu. Sighted people see the word Theme and the choice Light or Dark. A screen reader says "button" and stops. The listener cannot tell what the control is for, whether the menu is open, or which theme is selected. Sam writes the fix and has no screen reader set up. Meera can run VoiceOver and NVDA for a check. She does not use a screen reader every day. Nimbus has no Android device, so the project cannot test TalkBack.

## The accessibility pull request template

### What it is

A pull request opens with a description box. A template is text that appears in that box, with headings and checkboxes.

This one asks who is affected, what they could not do, which WCAG rule applies if the author knows it, and how the change was tried. The answers stay on the pull request. That is the record the rubric scores.

### When to use it, and who uses it

Use it when a change affects how someone uses the software: names and labels, keyboard behaviour, contrast, focus, or what a screen reader says.

The contributor fills their part when they open the pull request. The reviewer fills the test block before anyone merges. The maintainer leaves the pull request open while that block still says "Not yet", unless the author has written why there is no screen or device to try.

GitHub inserts a template on its own when `pull_request_template.md` is on the default branch, in the repository root, in `docs/`, or in `.github/`. A file at `.github/PULL_REQUEST_TEMPLATE/accessibility.md` is how a project keeps more than one template. Open that one by adding `?template=accessibility.md` to the compare URL. Pick one path, and name it in the other two files.

### Which rubric questions it helps with

- Questions 1 and 5. Who is affected, and what they could not do, in words a stranger can follow.
- Question 2. A line for the criterion, and a line for "I do not know it yet."
- Question 3. Screen reader or device, version, and the words heard or seen before and after. Full marks need a second person, writing that down before the merge. The author's note alone stays short of a 2.
- Question 6. A note back to the person who reported the problem, so the outcome is written down where anyone can find it.
- Question 4. A named block where the reviewer says what they tried. An empty approval still fails the question. The block gives them a place to write.

### Worked example: the Nimbus Theme menu

Nimbus is invented. This is the Theme menu used in the rest of the guide.

Sam's change gives the control three things a screen reader can use. The name is Theme. The role is a pop-up button, which means the control opens a menu. The state is collapsed or expanded, plus the selected theme.

The rule Sam cites is **WCAG 4.1.2 Name, Role, Value**. A control needs a name, a role, and its current state, and the screen reader needs to hear when the state changes. It is a Level A rule. Nimbus aims at WCAG 2.2 AA, which includes the Level A rules.

Sam ticks "Not yet" and writes: "Asking Meera to try VoiceOver on iPhone and NVDA on Windows before this is merged."

Meera tries the preview and writes:

- VoiceOver on iPhone, iOS 26.2, Safari. Before: "button". After, menu closed: "Theme, pop-up button, collapsed, Light". Menu open: "Theme, pop-up button, expanded". After choosing Dark: "Theme, pop-up button, collapsed, Dark".
- NVDA 2026.1, Firefox, Windows 11. Before: "button". After, menu closed: "Theme button collapsed Light".

Those sentences belong to the invented example. They are the words Meera writes in the story.

She posts on the original report: "A fix is ready. On VoiceOver, iOS 26.2, and on NVDA 2026.1, I heard the theme name and whether the menu was open. Please say if you still hear only 'button'." She merges. Sam does not.

### The file, ready to copy

Save this as `.github/pull_request_template.md` if it should appear on every pull request. Save it as `.github/PULL_REQUEST_TEMPLATE/accessibility.md` if people should open it with `?template=accessibility.md`. Delete lines that do not apply. If you do not know an answer, write "Not known yet" and name the person you are asking.

```markdown
# Accessibility change

## What changed

- [ ] Screen-reader announcement
- [ ] Keyboard use
- [ ] Focus, meaning where the keyboard goes next
- [ ] Colour or contrast
- [ ] Something else:

What did you change, in a few sentences?

## Who is affected

Name the people and the task. "Fixes accessibility" is too vague to score well.

- [ ] Screen-reader users
- [ ] Keyboard-only users
- [ ] People who need stronger contrast or larger text
- [ ] Someone else:

What they could not do before:

What they can do after this change:

## Accessibility rule, if you know it

WCAG is the Web Content Accessibility Guidelines. A success criterion is one numbered rule.

- [ ] I know the rule. Number and name:
- [ ] I do not know the rule yet. Please help name it.

## How it was tested

Name the tool or device, the version, and what the person observed. Automated tests may be listed beside this. Full credit on the rubric needs a second person to record the check before the change is accepted.

- [ ] Not yet. I am asking this person to test before merge:
- [ ] A second person checked it. Details are below.
- [ ] No screen or device is involved. Reason:

Screen reader and version:

Browser and version:

Device or computer, and system version:

Who tested:

Words heard or seen before the fix:

Words heard or seen after the fix:

Steps they followed:

## Please re-test

- [ ] Re-test requested before merge
- Who:
- What they should try:

## Note back to the person who reported it

- [ ] Not yet
- [ ] Posted. Link to that comment:

What you told them, including which version will contain the fix:
```

### Before and after

**Before.** Sam's pull request is titled "Fix theme menu a11y". The description talks about the code. It names no person, no rule, and no screen reader. Sam merges it that afternoon. The next week the reporter says VoiceOver still announces "button". The visible word Theme was already on the page. The announcement never included the name or the state. That is the shape of the Bootstrap one-time-password case: capable code, no recorded screen-reader check, merged by the author, and interaction problems reported afterwards.

**After.** "Not yet" is ticked and Meera is named. Merging before she writes would be a visible choice. She adds the versions and the sentences she heard, posts on the original report, and then merges.

### Common mistakes

- Merging while "Not yet" is still ticked.
- Writing "tested with a screen reader" and leaving out the version and the words heard. The MUI case had a real VoiceOver check written too briefly for anyone else to repeat.
- The author filling the test block and counting themselves as the second person.
- Stopping at "fixes accessibility", with no person and no task.

## The ACCESSIBILITY.md file

### What it is

`ACCESSIBILITY.md` sits at the root of the repository, beside the readme. It states what the project aims at, which assistive technologies it can test, how to report a barrier, how quickly it aims to reply, how a fix is tested, and who to contact.

Assistive technology means tools people use to operate a computer or phone. A keyboard-only user moves through the interface with the keyboard, often because a mouse is painful or impossible. They usually press Tab to move from control to control.

The file is a public promise. It does not hold the merge button in place. In the VS Code case, a clear written rule was still bypassed three days after the fix was merged. What the file does give a contributor is a sentence they can point to when a report goes quiet.

### When to use it, and who uses it

Maintainers write it once and update it when the team's devices or reviewers change. Contributors read it before they report a barrier or open a fix. Reviewers use it as the standard for the pull request in front of them.

### Which rubric questions it helps with

- Questions 3 and 4. It names who reviews, and it says someone other than the author tries the screen reader or device before a merge.
- Questions 1 and 5. It asks reporters to name the people and the task. A rough report still counts.
- Question 6. It says what reply a reporter should expect, including a first response, and it tells the project to say in public when it cannot run the test.

The conformance line supports question 2. Each pull request still names its own criterion in the template.

### Worked example: the Nimbus Theme menu

The reporter reads the file first. It asks for the people, the task, and the screen reader, browser, and device. They write: "I use VoiceOver on iPhone. On the Theme menu I only hear 'button'. I cannot tell which theme is selected, or whether the menu opened."

Sam reads it too. Meera is the person to ask. She can test VoiceOver and NVDA. The project has no TalkBack result to offer. The first reply on the report, inside the 14 days the file names, is: "Meera will listen before we merge."

### The file, ready to copy

This is Nimbus's statement. Nimbus is invented. Replace the name, the people, the tools, and the time limit so the file matches your project. Save it at the root as `ACCESSIBILITY.md`.

```markdown
# Accessibility at Nimbus

Nimbus is an invented project. Replace this file before you use it.

## Our aim

Pages and components from Nimbus should meet WCAG 2.2 Level AA. WCAG is the Web Content Accessibility Guidelines. Level A is the baseline. Level AA includes every Level A rule and adds more. Level AAA is stricter. AA is the bar Nimbus uses.

When a change maps to one numbered rule, cite it. Example: 4.1.2 Name, Role, Value.

## Assistive technology we can test

We can test:

- NVDA with Firefox on Windows
- VoiceOver with Safari on iPhone

We have no Android device, so we do not test TalkBack, the screen reader built into Android.

No maintainer uses a screen reader every day. Meera can run VoiceOver and NVDA for a check. She is named in `a11y-signals.yml`. If a report needs a setup we lack, we say so on the issue or pull request and ask for help.

## How to report a barrier

Open an issue. Use the accessibility report form if the repository has one. Tell us:

- Who is affected
- What you were trying to do
- What you expected, and what happened
- The assistive technology, browser, device, and versions if you know them

A rough report is useful. A missing version is still useful. If you need another format, say so in the issue. There is no separate email address.

## What to expect from us

We aim to send a first reply within 14 days. The reply might be a review. It might be "we cannot test this here."

Each check on a fix is written down in its pull request.

## How fixes are tested

Accessibility pull requests use the accessibility template. Before the change is accepted, someone other than the author tries it with a screen reader or device from the list above, and writes down:

- the tool and version
- the browser and device
- what they heard or saw before and after

If nobody on the team has that setup, we say so in the pull request and ask. We wait for that answer when the change depends on it.

## Contacts

Mention @your-reviewer on the issue or pull request. Replace @your-reviewer with the GitHub name of the person who has agreed to be asked.
```

### Before and after

**Before.** There is no statement. The report says "dropdown broken for a11y" and names no screen reader. Sam cannot tell whether the project wants a VoiceOver pass or a same-day merge. The outside contributor on Bootstrap's dialog focus fix waited about eleven months. A written reply aim would have given them a sentence to quote. The VS Code case shows the limit of that sentence: the closure rule was already written, and someone else closed the report three days after the fix was merged.

**After.** The report names VoiceOver on iPhone and the task. Sam can see who is able to listen, and can see that a TalkBack claim would be false. The reporter has a 14-day aim to ask about if the thread goes quiet.

### Common mistakes

- Listing TalkBack, or any other tool, when nobody can run it.
- Leaving the names Nimbus and Meera in a file you meant to adapt.
- Treating the 14-day line as if it merged or blocked anything on its own.
- Letting this file and `a11y-signals.yml` disagree about reviewers, tools, or the reply aim.

## The a11y-signals file

### What it is

`a11y-signals.yml` is a short status file in a fixed shape, schema version 0.1. The name sounds like a sticker. The tool is a file in the repository. It is separate from GitHub labels, the coloured tags on issues and pull requests. Labels can still help a queue. They are a different mechanism.

YAML is plain text. Indentation shows which lines belong together. People can read it. A program can read the same shape later.

The useful lines are the honest gaps. In the Bootstrap follow-up, the maintainer discovered in the thread that they had no iPad. This file is where a missing device is written down before that thread starts.

### When to use it, and who uses it

Maintainers write it and check it every few months, and again when a device or a reviewer joins or leaves. Contributors read it before they spend time on a fix, to see whether anyone can re-test their work. Reviewers use it to see if they are the named person.

Put `a11y-signals.yml` at the repository root. This research repository stores the schema and two examples under `signals/`, because the schema is maintained here. A project that adopts the file puts it at the root.

### Which rubric questions it helps with

- Question 3. `requires_at_verification` records whether a real check is required. `at_test_matrix` lists the setups the project can run. A pull request that needs anything off that list is a gap you can see on day one.
- Question 2. `requires_wcag_mapping` records whether each fix must name a rule.
- Question 4. `reviewers` names who may be asked. `has_at_experienced_reviewer` answers the schema's question: does a maintainer have hands-on assistive-technology experience, and do they review accessibility pull requests on that basis? Starting VoiceOver once is a weaker claim. Answer the question the schema asks.
- Question 6. `response_time_target_days` is the reply aim, in one line.

What a screen reader said on one pull request belongs in the template, not in this file.

### Worked example: the Nimbus Theme menu

Sam reads the file before opening the pull request. `has_at_experienced_reviewer` is false. The comment says Meera can run VoiceOver and NVDA, and that she does not use a screen reader every day. VoiceOver on iOS is on the test list, so Sam asks her, and leaves the template's test box as "Not yet".

A later report says TalkBack gets the same menu wrong. TalkBack is absent from the list. The comment says there is no Android device. The first reply, inside 14 days, says that and asks the reporter if they can re-test.

`last_reviewed: "2026-12-10"` means a maintainer checked the file on that day. The date is part of the invented example.

### The file, ready to copy

Save this at the root as `a11y-signals.yml`. Replace every Nimbus detail. Keep `schema_version: "0.1"`. Indentation matters. `null` has no quotes.

```yaml
# Invented example for Nimbus. Not a real repository.
# Replace names, addresses, and true/false values before use.
# Field names match a11y-signals schema 0.1.

schema_version: "0.1"

project:
  name: "nimbus-example/nimbus"
  repo_url: "https://example.com/nimbus"

conformance_target: "WCAG 2.2 AA"

accessibility_statement_url: "https://example.com/nimbus/ACCESSIBILITY.md"

review_capacity:
  # Does a maintainer have hands-on assistive-technology experience and
  # review accessibility pull requests on that basis?
  # Meera can run VoiceOver and NVDA for a check. She does not use a
  # screen reader every day. For this example the answer is no.
  has_at_experienced_reviewer: false
  reviewers:
    - github_handle: "your-reviewer"   # Meera, in the example story
      assistive_technologies: ["VoiceOver", "NVDA"]
  response_time_target_days: 14

at_test_matrix:
  - technology: "NVDA"
    platform: "Windows + Firefox"
    maintained: true
  - technology: "VoiceOver"
    platform: "iOS + Safari"
    maintained: true
  # No Android device. TalkBack is omitted on purpose.
  # Add a row only when someone can run that setup.

contribution_pathway:
  issue_template_url: ".github/ISSUE_TEMPLATE/accessibility.yml"
  pr_template_url: ".github/PULL_REQUEST_TEMPLATE/accessibility.md"
  contributing_guide_url: "CONTRIBUTING.md"
  requires_wcag_mapping: true
  requires_at_verification: true

last_reviewed: "2026-12-10"
```

What those fields mean:

- `schema_version` and `project` are required. The address uses example.com because Nimbus has no real repository.
- `conformance_target` is `WCAG 2.2 AA`, one of the values the schema allows.
- `reviewers` is a GitHub name plus the tools that person can run. A bare name does not match the schema's format.
- `response_time_target_days` matches the statement. Use `null` when you have no aim yet.
- The test matrix lists NVDA on Windows with Firefox, and VoiceOver on iOS with Safari. TalkBack is left out.
- The two `requires_` flags match the template. They record a rule. They do not perform the listening.
- `last_reviewed` is the day a maintainer last checked the file.

### Before and after

**Before.** Nothing says Nimbus can test VoiceOver and NVDA, or that it has no Android device. A TalkBack report arrives and sits, because each maintainer assumes someone else has a phone. The iPad note in the Bootstrap follow-up happened when a maintainer admitted the gap in the thread. This file is that admission, written earlier.

**After.** Sam knows to ask Meera about the Theme menu. A TalkBack report gets an honest reply. Someone who never opens `ACCESSIBILITY.md` can still see the same limits here.

### Common mistakes

- Writing a short version from memory, such as `project: "Nimbus"` or `reviewers: ["meera"]`. Schema 0.1 wants `schema_version`, a `project` object, and reviewers as handles with a tool list.
- Setting `has_at_experienced_reviewer` to true because someone once opened VoiceOver. Answer the schema question in the comment above.
- Adding TalkBack so the list looks longer. A missing row is the useful part.
- Changing `ACCESSIBILITY.md` and leaving this file, or `last_reviewed`, behind.

## How the three tools work together

Same invented fix, from report to merge.

1. Someone files an issue, using the path in `ACCESSIBILITY.md`. "I use VoiceOver on iPhone. The Theme menu only says 'button'. I cannot tell if it opened, or whether Light or Dark is selected."
2. A maintainer reads `a11y-signals.yml`. VoiceOver on iOS is listed. Meera is named. The experienced-reviewer flag is false, so this check is still outstanding. Android is irrelevant to this report.
3. Sam opens the pull request with the template. People affected: screen-reader users who cannot hear the Theme menu's name or state. Rule: 4.1.2 Name, Role, Value. Test block: "Not yet. Asking Meera."
4. Meera follows the re-test lines. She records iOS 26.2 with Safari, and NVDA 2026.1 with Firefox on Windows 11, and the sentences from the worked example. She writes them before the merge. She is the second person question 3 is asking for.
5. Her approval says what she listened to. That is the evidence question 4 looks for. Sam does not merge.
6. She posts the same result on the original issue and asks whether the reporter still hears only "button". The template's last box stays open until that comment has a link.

`ACCESSIBILITY.md` is the promise. The template is the promise applied to this fix. `a11y-signals.yml` is what the team can check today.

Someone in a hurry can still merge. The VS Code report had a written rule and was closed by the wrong person three days after the fix was merged. The files make that skip visible. A pull request left on "Not yet" is the situation the case study describes for Bootstrap's one-time-password change: accepting it means choosing to skip the check, in public.

## Quick-start checklist

About half an hour, if you replace the Nimbus details as you paste. The pasting itself is the short part.

- **About 10 minutes. Template.** Paste it into `.github/pull_request_template.md` on the default branch if every pull request should show it. Or paste it into `.github/PULL_REQUEST_TEMPLATE/accessibility.md` and tell people to add `?template=accessibility.md` on the compare URL. GitHub reads templates from the default branch.
- **About 10 minutes. `ACCESSIBILITY.md`.** Root of the repository. Remove Nimbus. Write the setups you can run, the ones you cannot, the person who agreed to be asked, and a reply aim you can keep. If you have no aim, say so in one sentence.
- **About 10 minutes. `a11y-signals.yml`.** Root of the repository. Keep `schema_version: "0.1"`. Use the same person, the same tools, and the same aim as the statement. Set `last_reviewed` to the day you checked the file.
- **Then read them together.** Reviewer, test list, reply aim, and gaps should match. Open one pull request and confirm the template text appears.

Set `requires_at_verification` to true when the team will wait for the check. A flag you ignore teaches people to ignore the file.

## Where to read more

- [Review rubric](../review-rubric.md). The six questions and the scores 0, 1, and 2.
- [Case studies](../case-studies/). The seven pull requests, each with a one-line reason for every score.
- [The Seven PRs, Explained](../seven-prs-explained.md). The same seven cases in plain language.
- [Simple explainer](OSS-A11y-Simple-Explainer.md). A short introduction to the whole project.
- [a11y-signals schema, version 0.1](../signals/a11y-signals.schema.yml). Copy these field names. Worked examples sit in [signals/examples](../signals/examples/). [This repository's own file](../signals/examples/oss-accessibility-inclusion.a11y-signals.yml) records this repository's gaps, including an empty reviewer list.
- [Pull request template already in this repository](../.github/PULL_REQUEST_TEMPLATE/accessibility.md) and [ACCESSIBILITY.md already in this repository](../ACCESSIBILITY.md). Those are the copies maintained with the research. The three files in this guide are the plain Nimbus examples. They are also saved on their own in [draft-templates](../draft-templates/).
