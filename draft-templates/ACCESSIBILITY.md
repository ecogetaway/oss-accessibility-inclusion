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
