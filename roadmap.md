# Roadmap

Each section below records what that version delivered, so the counts in them are
historical. For the current corpus size and scores, the [README scoreboard](README.md)
is the single source — do not restate the count here.

## v0.1 — done
- Reusable templates: `ACCESSIBILITY.md`, accessibility issue template, accessibility PR template, `CONTRIBUTING.md` section.
- `review-rubric.md`: six scored criteria (0–2 each) operationalizing the method described in the README.
- Five case studies (Bootstrap ×2, MUI, VS Code, Storybook), each scored against the rubric.
- `signals/review-patterns-v0.2.md`: first cross-case synthesis.
- Issue and PR templates updated to require a WCAG mapping and an explicit AT-verification field — the two fields the case studies showed actually predict review quality.

## v0.2 — released 6 December 2026 (v0.2.0)
- [x] Issue and PR templates now require a WCAG mapping and an explicit AT-verification field.
- [x] **Sourced a stalled/rejected a11y PR** — [Bootstrap #41607](case-studies/bootstrap-pr41607.md), open 11 months with zero review, closed unmerged for unrelated architectural reasons. Result: the "a11y reviewed faster than i18n" pattern in v0.1 was a sampling artifact — see [Pattern 5](signals/review-patterns-v0.2.md#pattern-5--the-fast-review-pattern-in-v01-was-a-sampling-artifact-not-a-real-difference-from-i18n). The real driver looks like author identity (maintainer vs. outside contributor), not the accessibility domain.
- [x] **`a11y-signals.yml` schema drafted** ([`signals/a11y-signals.schema.yml`](signals/a11y-signals.schema.yml)), with two worked examples in [`signals/examples/`](signals/examples/) — mirrors the i18n-signals.yml concept in [oss-language-inclusion](https://github.com/ecogetaway/oss-language-inclusion). Still open: a validator tool (planned for Phase 3) and getting a real project to adopt it (Ecosystem Adoption target).
- [x] **Seventh case study added** — [Bootstrap #42524](case-studies/bootstrap-pr42524.md), a follow-up defect that surfaced within a week of an unreviewed merge. Scored 7/12.

Two items planned for v0.2 moved to v0.3 (listed below): the comparative note across the companion repos, and calibrating the rubric's score bands.

## v0.3 — next
- **Comparative note across the two companion repos** once both have enough case studies — a11y vs. i18n review patterns is the actual thesis of running two parallel studies. *(Moved from v0.2.)*
- Expand the rubric's score bands with real threshold data once there are 10+ case studies to calibrate against. *(Moved from v0.2.)*
- Test the maintainer-vs-contributor hypothesis from Pattern 5 against another project, to see if it holds outside Bootstrap.
- Source a case where an a11y PR was actively reviewed and rejected on the merits (not just closed for unrelated reasons), to separate "never reviewed" from "reviewed and rejected."

## Later
- Solicit case-study candidates and maintainer feedback through the issue labels described in the README's "How to Participate" section.
- Revisit whether the rubric needs a criterion specific to security review of contributed ARIA/markup, given the injection-risk note in the README's "Accessibility Review Gap" section.
