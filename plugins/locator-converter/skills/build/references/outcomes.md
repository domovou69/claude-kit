# Outcomes and the report contract

**Rule 1:** never a silent wrong locator. Every input ends with exactly one status, and the user can see which.

| Status | Meaning | Comes with |
| --- | --- | --- |
| **exact** | The target selects the same elements in the same order on the pinned platform, proven on the oracle | the locator |
| **close** | The target can differ in a known, documented way (order at different depths, a widened set on rare data, a runtime value) | the locator and warnings: what can differ and when |
| **unsupported** | No exact or close form is known | a reason, and a rewrite hint when there is one |
| **ignored** | Not a locator for this tool: the other platform, not the source language, already converted. Left out of percentages | a reason |

When unsure, `unsupported`. A locator that is left alone still works (it keeps its old strategy); a wrong one breaks a
test silently or, worse, makes it pass on the wrong element. Do not use "skipped" as a status: it mixes "cannot be
converted" with "converted, but the file was left alone", and users need to tell these apart. Where the other references say "skip a form", the
status is `unsupported`; CORRECT-SKIP stays the name of a scoring verdict.

## Two questions, two fields

What happened to the **locator** is the status. What happens to the **code** is a separate field. Every `exact` and
`close` record of a scan has exactly one of:

- `edit`: the file is changed in write mode, and would be in preview: the new string, and the new call when the strategy
  changes too;
- `blocked`: the file is left alone, with a code and a message; the locator is there to be put in by hand.

## Deciding the class of a form

1. No reference row and no oracle result → unsupported ("not verified").
2. Oracle `EQUAL` on every trap screen → exact.
3. Oracle differs in a way you can describe in one sentence that a user can act on → close, with that sentence as
   the warning. Decide each close form with the user and record the decision in the plan.
4. Oracle differs in any other way → unsupported, with the reason.

`exact` can depend on the call: a form that finds the right first element but another list is exact in `findElement` and
close in `findElements` or in a call the scanner does not know. `convert()` cannot see the call, so it returns
`findElement: true` next to `close`, and the scanner decides.

An `unsupported` locator that has an exact form is a **GAP**; a conversion that differs without a matching warning is
**WRONG** (see [scoring](scoring.md)).

## The contract

Three converters (XPath to iOS class chain, to `UiSelector`, to Android class chain) share one contract:
[`contract/` in xpath-to-android-class-chain](https://github.com/domovou69/xpath-to-android-class-chain/tree/main/contract),
with a JSON Schema, examples that must pass and fail, and small sources with the expected status and code. A new converter
copies the folder and runs it in its tests **before** the scanner is written: moving three finished tools to one shape
cost a stage each.

```js
// Library: convert(xpath, opts) returns one result. `locator` is the plain value: no prefix, no source escaping.
{ status: 'exact', strategy, locator, warnings: [], findElement: true }
{ status: 'close', strategy, locator, warnings: ['…'], findElement: false }
{ status: 'unsupported', reason: { code: 'no-equivalent', message: '…' }, hint: '…' }
{ status: 'ignored', reason: { code: 'other-platform', message: '…' } }

// Scanner: one record per locator found
{ file, line, xpath, status, strategy, locator, warnings, edit: { string, call: { from, to } } }
{ file, line, xpath, status, strategy, locator, warnings, blocked: { code: 'needs-loose', message: '…' } }
```

| Field | Codes |
| --- | --- |
| `reason`, unsupported | `no-equivalent`, `invalid-xpath`, `check-failed` (the converter's own check rejected its output), `unreadable-string` |
| `reason`, ignored | `other-platform`, `not-xpath`, `already-converted` |
| `blocked` | `no-call`, `call-not-supported`, `client-not-supported`, `string-not-writable`, `needs-loose` |

Codes are stable; tests, reports and the scoring script group by them. Messages are free text and may change.

## Command line

`<tool> <file-or-folder> [--write] [--loose] [--json] [--help] [--version]`

- Preview by default. `--write` saves `exact` only; `--loose` also saves `close`.
- `--loose` decides what is **written**, not how a locator is converted: `convert()` gives the exact form, else the
  closest one. It never replaces an exact result with a wider one.
- `needs-loose` is given only when nothing else blocks the record, so `--loose` is sure to write it.
- `--json` prints the report to stdout; warnings for people go to stderr.
- Exit code: 0 done, 1 wrong arguments, 2 some files could not be read or written.

An LLM asked to convert without rules tends to produce loose forms without saying so: on Android, 55 of 65
case-insensitive answers matched the converter's loose output exactly. The difference between a converter and a model is
the warning.

## Messages

- Reasons and warnings name the trap, not the code path: `"contains() is case-sensitive; textContains is not"`,
  `"position counts breadth-first on the device"`, `"descendant test would also match the element itself"`.
- The warning must name the difference that can happen. A warning about quotes on a result whose arguments changed places
  is a silent wrong locator.
- The console prints a summary line per status and lists every locator that is not written, with file and line.
