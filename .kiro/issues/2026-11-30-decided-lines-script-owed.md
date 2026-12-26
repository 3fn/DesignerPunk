# Owed: the script that lists every `**Decided**:` line at a release, for Peter's sample (ballot 1 F-4)

**Date**: 2026-11-30
**Owner**: Thurgood (owner of `scripts/completion-claims/**`; drafter of ballot `2026-11-29-delegation-decision-classes`)
**Filed by**: Thurgood, under rule 10, in the PR that records the ruling: PR #900, ballot `2026-11-29-delegation-decision-classes`, which carries Peter's words in its § 13 (items 20 and 21).
**Consulted**: Stacy, whose counts read the list (`stacy-f4-script.md`, spliced in the ballot's § 12, Round 7): "a plain phase-1 script, owned by Thurgood, reading summary docs and PR bodies from fixed sources, printing malformed lines and `unavailable` rather than dropping them, with a seeded draw of five beside Peter's free picks; my counts read its list." She names its test cases.
**Class**: P2 obligation (guard) · owed-act *(set 2026-11-30, Thurgood, rule 12. Once the ballot applies, RELEASE-FLOW phase 1 and Stacy's delegation read both rest on a list that only this script produces; until it exists, the step records `decided-lines: owed`, so the instrument is weaker than the rule that names it.)*
**Trigger**: `release:next:phase-1` — the event that owes the close is the next release's S: the script merged, or, if ballot `2026-11-29-delegation-decision-classes` has not yet applied, this record re-ruled to the release after, with a dated reason. *(Set 2026-11-30, Thurgood, owner, rule 9. Rule 1 gives a P2 that rides another change `release:next:phase-1`.)*
**Ruling**: Peter, ballot `2026-11-29-delegation-decision-classes` F-4, received 2026-11-30T04:37:29Z: **"Re: 3, (b) with the list from a script, plus a default number of lines or pick freely"**; and 2026-11-30T04:46:06Z: **"Re: 2, As you and the seats recommend, please"** (the seats' recommendation: a seeded random draw of five, seed S's SHA, with his own picks recorded apart).

---

## What is owed

`scripts/completion-claims/decided-lines.ts`, with its test in `scripts/completion-claims/__tests__/`, doing what the ballot's Item 20 says:
- `--from <previous v* tag> --to <S>`: every line beginning `**Decided**:` at column 0, outside fenced code, in the bodies of the PRs whose squash commits lie on the first-parent line in that range (read with `gh pr view <n> --json body`, never from the squash message), and in the lines that range adds to `docs/specs/**/task-*-summary.md`;
- one row per line: its number, its source (PR or path), the PR's `Agent:` seat, and the line verbatim; then a count;
- a malformed line, a body edited after its merge, and one `unavailable` line when `gh` has no credentials are all printed, and none is dropped;
- `--draw 5 --seed <S>`: min(5, N) lines drawn by the script from the seed, never by a model.

It is not a required check and touches no `.github/**` path.

## Done when

- The script and its test merge, Stacy's test cases among them, before the first release whose window starts after the ballot's application. That PR adds rule 5's outcome line and moves this file to `archive/`.
- Or the ballot is rejected, or ratified without F-4 (b), so nothing needs the list. The PR that records that outcome closes this record as moot.

*Signed: Thurgood, 2026-11-30.*
