# SK-005: Run audits feed skill changes in this repo

**Status:** Proposed · **Date:** 2026-12-04 · **Deciders:** Saraav

The catalog half of platform **ADR-042** (run audit summaries and skill health). The platform
side — the audit builder, the `run_audits` / `run_audit_events` tables, the gate-trigger and
reason-code capture, the `BB_FRICTION:` line in the runner prompt, and the Audit, Run Audit and
Performance views — is ADR-042 and is not in this repo. Builds on SK-002 (one role per skill),
platform ADR-029 (automatic `skills.version`) and ADR-032 (skills are edited only here).

## Context

ADR-042 gives every run an audit: which workflow ran, how long the agent worked versus how long
the run waited for people, what went well per step, which loops happened and why, and whether a
person stepped in because the **policy** asked or because a **runtime result** needed them. Per
skill it aggregates first-pass rate, human touches, loops, reason codes and the agent's own
`BB_FRICTION` notes, split by skill version.

The point of all that is to change skills so they need fewer human touches. Skills only change
here, so this repo needs three things the audit can rely on:

1. Reviewer skills' verdicts must say **what kind** of problem sent work back. Today a loop's
   cause is a free-text summary ("Record date is undefined (FR-033/034/038/041)"), which a person
   can read but a `GROUP BY` cannot count. In the MYD-1 run, `sdlc-plan-prd-write` looped three
   times on `sdlc-plan-prd-review` findings, and the audit can only show the three summaries.
2. A path from "the Performance view says this skill needs work" to a reviewed change in this
   repo, with the evidence attached.
3. A way to tell, a release later, whether the change helped.

## Decision

1. **Reviewer skills tag every blocking finding with a category.** Each `role: reviewer` skill's
   report already lists findings with severity and evidence. Each blocking finding also gets one
   `category` from a small shared vocabulary: `undefined_term`, `contradiction`,
   `missing_coverage`, `scope`, `unverifiable`, `format`, `quality`, `other`. The reviewer's
   closing summary starts with the counts, e.g. `Blocking: 2 undefined_term, 1 contradiction.`
   The runner already stores the summary, and ADR-042's builder parses that first line into the
   loop event. A reviewer with no blocking findings writes `Blocking: none.` The vocabulary lives
   in a new shared note, `shared/_SHARED-review-categories.md`, copied into every reviewer skill
   through `shared-map.yaml`; `tools/check.py` checks that each reviewer's `SKILL.md` references
   it. A later change can add a category; renaming one breaks history, so don't.
2. **Skills do not report friction themselves.** The `BB_FRICTION:` instruction is part of the
   runner's prompt (ADR-042 D5), the same way `BB_OUTCOME:` and `BB_REVIEW:` are. No `SKILL.md`
   is edited for it, and no skill writes a friction file.
3. **Improvements arrive as an issue with the audit brief.** The platform's Performance view
   produces a Markdown "improvement brief" (skill, version, window, metrics, top loop categories,
   send-back reason codes and comments, friction notes, each linked to its run). This repo gets a
   `skill-improvement` issue template with those headings. A PR that changes a skill because of a
   brief links the issue, and its description says which metric it expects to move.
4. **Release notes name the briefs.** When a release ships skill changes that came from a brief,
   the release notes list `skill: issue #, expected effect`. ADR-029 bumps `skills.version` on
   any content change, so the Performance view's by-version table shows whether the change worked
   once enough runs have used it.
5. **Later, a skill writes the first draft.** `sdlc-ops-skill-improve` (`role: author`) takes an
   improvement brief as its run input, reads the target skill's folder, and proposes a `SKILL.md`
   / template change as a PR to this repo. A person reviews and merges it; nothing merges itself.
   It ships with ADR-042 P3 and the learning module's P3, not before the briefs have proved
   useful by hand.

## Consequences

- Every reviewer skill gains one rule and one shared reference (a version bump each, by
  ADR-029's content rule). Their `verify.yaml` checks gain one assertion that the summary starts
  with `Blocking:`.
- Loops become countable by cause, so "needs attention" can say *what* to fix, not only *that*
  the skill loops.
- The issue template and release-note rule are cheap process, and they are what lets a by-version
  comparison be read as cause and effect.
- Risk: a reviewer forced to pick a category may pick `other` too often. The Performance view
  shows the `other` share; a high share means the vocabulary needs a new entry.

## Phasing

| Phase | In this repo | Platform (ADR-042) |
|---|---|---|
| P0 | — | Audit builder, gate trigger, reason codes, run Audit tab |
| P1 | Shared review categories + reviewer skill updates + check | `BB_FRICTION`, project Run Audit tab |
| P2 | `skill-improvement` issue template, release-note rule | Performance view, improvement brief |
| P3 | `sdlc-ops-skill-improve` | Learning module P3 |

## Open questions

1. Is the category list right for every reviewer (`prd-review`, `epic-review`, `epics-review`,
   `story-review`, `code-review`, `tests-verify`)? `tests-verify` may want `failing_test` and
   `missing_test` instead of `missing_coverage`.
2. Should the issue template live here or in the platform repo? Here, because the change it asks
   for lands here.
