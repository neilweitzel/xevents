# ADR 0047: Per-attempt capture telemetry in private receipts

Status: accepted

Date: 2026-12-21

Approval: operator authorized this change on 2026-12-21 after reviewing the
calibration analysis and security validation, approving public ADR landing
and private implementation via squash-merged pull requests.

## Context

ADR 0046 introduced a bounded retry for transient capture failures and made
refusal codes specific (`source_timeout`, `source_unreachable`,
`source_fetch_failed`), but deliberately left the private receipt schema
unchanged. The codes therefore exist only in the private run summary and an
Actions error annotation, both ephemeral. A persisted failure receipt
records five keys (`at`, `poller_version`, `publication_authorized`,
`schema`, `status`) and nothing about how the capture failed.

A full-history calibration analysis on 2026-12-21 (513 private intake
commits, 219 observations, 199 receipts, 168 coverage reports, 163 release
outcomes, spanning 2026-09-23 to 2026-12-21) established what that omission
costs:

- Exactly 6 failure receipts exist in 89 days (2.7% of due capture
  attempts). Every resolved failure recovered on the next delivered run
  (median 6.0h across all five resolved; one recovery, on 2026-10-25, was a
  manual dispatch, and the scheduled-only median is 6.4h). The failure
  record is too sparse and too coarse to tune anything against.
- Of 127 post-ADR 0046 complete captures, zero show a duration consistent
  with a 15-second timeout recovering on retry (that requires > 20s
  strictly, about 21.6s with a typical 1.6s recovery attempt; the observed
  maximum is 13.9s). At most 2 of the 127 could have involved any retry at
  all, and those 2 are indistinguishable from slow single-attempt
  responses. The persisted record cannot show whether the ADR 0046 retry
  loop has ever saved a run.
- Attempt count, per-attempt outcome, per-attempt elapsed time, and HTTP
  status class are recorded nowhere, for successes or failures. Coverage
  reports are written only for complete captures, so failed and partial
  runs carry no persisted stage timing at all.
- Consequently the ADR 0046 parameters (3 attempts, 15s timeout, 5s pause,
  non-retry of non-200 statuses) are uncalibratable from store data today,
  and the store contains zero evidence of whether the source has ever
  returned a transient HTTP 5xx or 429 to the poller.

The parameters may be right. The project currently has no way to know.

## Decision

- Private capture receipts move to a bumped schema, identified by
  `schema: "xevents-private-intake-receipt/v2"`. Observation transaction
  envelopes keep their existing schema and closed key sets untouched; no
  telemetry is embedded in them. This amends two clauses of ADR 0046: the
  receipt-schema clause ("The private receipt schema is unchanged") and
  the receipt-emission clause (an exhausted failure was the only capture
  outcome that wrote a receipt). ADR 0046's retry policy, budgets,
  capture-clock advancement, and observation chain semantics are
  unchanged.
- Storage contract: telemetry is carried by linked private receipts, one
  per capture outcome. Receipts for completed captures carry status
  `capture_ok` or `capture_partial`; failure receipts keep status
  `capture_failed`. Every capture receipt carries a `sequence` link field
  holding the committed observation's sequence number, or null when no
  observation was committed (any `capture_failed`).
- The bumped schema applies to every receipt type, including
  `cadence_guard`, `publication_deferred`, `capacity_blocked`, and
  `replay_failed`. All receipts under the bumped schema record
  `trigger_event` (below). The capture telemetry fields (`final_code`,
  `attempts_configured`, `attempts_used`, `capture_elapsed_ms`,
  `sequence`, and `attempts`) appear only on capture receipts (statuses
  `capture_ok`, `capture_partial`, `capture_failed`), the only outcomes
  where a capture was attempted or refused.
- All fields are fixed enums or integers. No exception text, URLs, IP
  addresses, headers, or response bodies are recorded, preserving the
  zero-leak diagnostic boundary ADR 0046 kept.
- Top-level fields on capture receipts:
  - `trigger_event`: one of `schedule`, `workflow_dispatch`, `other`,
    supplied from the run context (the Actions event name, normalized;
    `other` outside Actions, including CLI runs).
  - `final_code`: one of `ok`, `partial`, `source_timeout`,
    `source_unreachable`, `source_fetch_failed`, `payload_invalid`,
    `store_refused`.
  - `attempts_configured`: integer.
  - `attempts_used`: integer, 0..attempts_configured. Zero, with
    `attempts` empty, occurs only when `final_code` is `store_refused`
    before any fetch was attempted (policy, limit, or history checks that
    precede the fetch inside the capture transaction).
  - `capture_elapsed_ms`: integer wall-clock milliseconds inside the
    fetch only, isolated from post-capture store verification time.
  - `sequence`: integer or null, as above.
- `attempts` array, one element per attempt used, each containing only:
  - `attempt`: integer, 1-indexed.
  - `elapsed_ms`: integer.
  - `pause_before_ms`: integer, the pause applied before this attempt
    (0 for attempt 1; the configured pause for retries). This records the
    pause as applied, not a wall-clock measurement of the sleep.
  - `outcome`: one of `ok`, `timeout`, `connect_error`, `dns_error`,
    `incomplete_body`, `tls_error`, `http_non_200`, `redirect`,
    `policy_refused`, `other_transport`. The non-retried DNS gates
    (empty or capacity-refused resolution) map to `policy_refused`;
    `dns_error` is reserved for resolution failure in the retried class.
  - `http_status_class`: one of `200`, `3xx`, `429`, `4xx_other`, `5xx`,
    `other`, or null when no HTTP status line was received. `other`
    covers any received status outside those classes (for example a
    non-200 2xx or 1xx). When an attempt fails after a 200 status line
    was received (encoding, media, size, incomplete-body, or body-read
    deadline refusals), `http_status_class` is `200`.
- Any unexpected exception inside the capture transaction that is not one
  of the specific refusals above maps to `final_code: "store_refused"`.
- Two pieces of plumbing are part of this decision, stated plainly:
  - Attempt telemetry originates inside the fetch loop and receipts are
    written by the store, so telemetry crosses the client-to-store
    boundary on both success and failure paths, attached to the capture
    result or the refusal, never as raw exception data.
  - The transport currently discards the HTTP status of any non-200
    response at the moment it refuses it. The bounded transport layer
    therefore preserves the received status code for intake attempt
    classification. The shared fetch contract and media policy used by
    the name-scan gate are unchanged.
- No receipt reader or validator exists today. This change introduces a
  receipt validator that accepts both the historical v1 receipts and the
  bumped schema. Existing receipts are not rewritten; historical v1
  receipts remain valid permanently.
- Telemetry is private-only. Nothing in the block crosses the aggregation
  boundary; the public surface, the boundary write set, and publication
  semantics are unchanged. Private implementation documentation is
  updated in the same change with a cross-reference to this ADR, and any
  sealed configuration covering the touched modules is resealed as that
  process requires.

## Consequences

- Retry calibration becomes an empirical question. After roughly 20 to 30
  transient events recorded under the new schema, attempts, timeout, pause,
  and the transient-HTTP retry class can each be evaluated from the
  private store alone, and any parameter change would be proposed in a
  superseding ADR with that data behind it.
- Completed captures now write one additional private file each (the
  linked receipt), about 2 to 3 per day at current cadence. The failure
  path's file count is unchanged.
- `trigger_event` on every receipt type separates manual dispatches from
  scheduled runs in the persisted record, including guard-skipped runs,
  which scheduler-delivery measurement currently cannot do (one
  historical capture is known to be manual only from ADR 0046's prose).
- The receipt schema bump is a one-time cost paid by the new validator
  and any future receipt reader; the dual-schema acceptance window is
  permanent for historical receipts, which are immutable.
- This ADR does not address the capture guard or scheduler delivery. The
  same calibration analysis showed the guard is already calibratable from
  existing timestamps, and that worst-case capture gaps are dominated by
  scheduler non-delivery rather than by any parameter this project owns.

## Verification

Private tests exercise the real mechanisms across every boundary this
change touches:

- Loopback source scenarios through the real fetch and store path: a
  source that stalls past the deadline, refuses connections, returns a
  5xx (non-retried, `attempts_used` == 1, `final_code` ==
  `source_fetch_failed`), returns a 429, a permanent 4xx, and a redirect
  (each likewise single-attempt), and answers normally. Each produces a
  receipt whose telemetry matches the attempts actually made.
- The retried-success case the telemetry exists to observe: a source that
  fails transiently, then answers on attempt 2 or 3, yields one committed
  capture, `final_code` == `ok`, `attempts_used` > 1, and a non-zero
  `pause_before_ms` on the retry, with no failure receipt.
- Producer-to-validator coverage for the full enum surface: every
  `final_code` (including `partial`, `payload_invalid` after a successful
  fetch, and `store_refused` both pre-fetch with `attempts_used` == 0 and
  post-fetch), every per-attempt `outcome`, and every `http_status_class`
  including `other`. TLS and DNS failure classes, which the HTTP loopback
  seam cannot produce, are covered by unit-level classification tests and
  are not claimed as loopback coverage.
- The trigger boundary end to end: the Actions event name flows through
  the automation entry point into the persisted receipt for `schedule`,
  `workflow_dispatch`, and unset (CLI) contexts.
- Zero-leak assertions: receipts contain no exception text, URLs,
  addresses, headers, or source strings, including when the source
  response is crafted to inject them.
- The new validator accepts genuine historical v1 receipts unchanged and
  rejects malformed v2 receipts (unknown enum value, `attempts_used` not
  equal to the attempts array length, `attempts_used` == 0 for any
  `final_code` other than `store_refused`, unexpected keys). The
  name-scan gate's own test suite passes unchanged after the transport
  status-preservation change. Private CI pins this public decision.
- After merge, a real scheduled cycle's receipt is reported separately; a
  manual dispatch does not demonstrate scheduled-path behavior.

## Research basis

Calibration analysis of the private store, 2026-12-21 (operator's local
investigation workspace): gap, duration, fill, and failure-census
distributions over the full reachable history summarized in Context, plus
a code-level validation of this draft against the live private
implementation, whose findings (storage contract, enum coverage,
transport status retention, validator scope) are reflected in the
Decision above. Unsettled and marked UNVERIFIED: whether any historical
failure beyond 2026-12-20's confirmed `source_unreachable` was transport,
HTTP, or policy in origin; that is precisely what this ADR makes knowable
for future events. Nothing in this ADR relies on it.
