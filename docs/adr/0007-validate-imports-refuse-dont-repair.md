# ADR-0007 — Validate every imported row: refuse, don't repair

- **Status:** Accepted (owner, 2026-12-28)
- **Date:** 2026-12-28
- **Deciders:** Owner
- **Scope:** Backend

## Context
The Worker already validates reports before storing them (Kinlines `services/usage-api/src/validate.ts`). But D1
can hold rows the Worker never checked (an account takeover, Kinlines T17; a hand-made file import), and the
insights SQL assumes the format's ranges (`days ≤ of ≤ 7`, known ratings). The Kinlines rule is "refuse, never
repair" (T5).

## Options considered
1. **Trust D1**: least code; a bad row could break a query or slip junk into the insights.
2. **Validate again, refuse bad rows, keep them aside** (chosen): the same rules as the Worker, in Java.
3. **Validate and fix** (clamp ranges, drop unknown fields): hides problems and changes data silently.

## Decision
**Option 2.** Each row is checked before anything is stored:
- **The row:** `report` a UUID; `until` a real date; `received_at` parses; `flags` only `markup`, `formula`,
  `script`, `prompt`; `body` valid JSON at most 16 KB; `body.report` / `body.until` equal the row's columns.
- **The body:** the rules of usage-report-format.md "Validation and storage", ported rule by rule from
  `validate.ts` (format 1 or 2, `prefs` required in 2 and refused in 1, field types and ranges, key pattern,
  counts 0–10 000, parts and ratings from the lists, comment ≤ 2 000 characters, no unknown top-level field). A
  format other than 1 or 2 is refused as `unknown_format` (a newer app needs a newer tool).
- **The comment** must already be clean (NFC, no control characters but line breaks, no bidi controls or
  zero-width spaces): the Worker cleaned it, so an unclean one means the row didn't come through the Worker.
- **Refused** rows are stored in `refused_row` with a short reason code (`bad_uuid`, `days_over_of`, …), the
  source key and the raw text; the run continues. Never fixed, never silently dropped.
- Implemented as a plain Java class (`UsageReportValidator`) with **one unit test per rule**, no Spring needed.
  Bean Validation (`@NotNull`, `@Size`) is used for REST request bodies, not for this: the rules are cross-field and
  must name a reason.
- The rule list is compared with `validate.ts` when Kinlines changes the format; differences are listed here.

## Consequences
- Positive: the insights can rely on the format; odd rows are visible (`GET /api/imports/refused`).
- Negative / trade-offs: the rules exist twice (TypeScript in the Worker, Java here) and must be kept in step.
- Follow-ups: the crash report rules (crash-report-format.md) in milestone 4.
