# Requirements and verification

| Requirement | Expected behavior | Evidence |
| --- | --- | --- |
| FIT-R01 | The demo opens on synthetic reports and can be copied with formulas and targets. | [Demo verification](https://github.com/kseniyabaranava/fitatu-data-sync/issues/5) |
| FIT-R02 | Show eaten nutrients and daily averages across calendar periods. Treat missing values and recorded zeroes distinctly. | [Report checks](https://github.com/kseniyabaranava/fitatu-data-sync/issues/4) |
| FIT-R03 | An authorized owner imports a completed date range into a private copy. The imported date keys match the source diary days. | [#6](https://github.com/kseniyabaranava/fitatu-data-sync/issues/6) · [Real import](Acceptance-Record#results) |
| FIT-R04 | Reimport the same range. Each date still appears once and any corrected totals are reflected. | [#6](https://github.com/kseniyabaranava/fitatu-data-sync/issues/6) · [Timed repeat](Acceptance-Record#results) |
| FIT-R05 | An unexpected empty response preserves existing records. Confirmed zeroes remain numeric, and missing values stay blank. | [#4](https://github.com/kseniyabaranava/fitatu-data-sync/issues/4) · [CI checks](Acceptance-Record#results) |
| FIT-R06 | A successful import updates reports to match stored diary entries. A failed readback is logged, and retry rebuilds reports. | [#15](https://github.com/kseniyabaranava/fitatu-data-sync/issues/15) · [Real import and CI](Acceptance-Record#results) |
| FIT-R07 | A timed run writes an outcome to Sync Runs. An incident sends at most one warning per diary day and one recovery notice after the next success. | [#7](https://github.com/kseniyabaranava/fitatu-data-sync/issues/7), [#10](https://github.com/kseniyabaranava/fitatu-data-sync/issues/10) · [Timed checks](Acceptance-Record#results) |
| FIT-R08 | Published templates and evidence contain synthetic or redacted records, and the publication scan passes. | [#1](https://github.com/kseniyabaranava/fitatu-data-sync/issues/1) · [CI](Acceptance-Record#results) |
| FIT-R09 | A reader can follow each released requirement to an issue, PR and verification result. | [#1](https://github.com/kseniyabaranava/fitatu-data-sync/issues/1) · [Backlog](Backlog) |
| FIT-R10 | Apply dated calorie goal overrides ahead of the default and preserve them when upgrading. | [Upgrade verification](https://github.com/kseniyabaranava/fitatu-data-sync/issues/12) |

The technical private run and the synthetic demo are separate acceptance results. The [live access ticket](https://github.com/kseniyabaranava/fitatu-data-sync/issues/3) records the remaining provider-access check.

## Historical regressions

- [Stale report after an updated diary](https://github.com/kseniyabaranava/fitatu-data-sync/issues/15). The importer verifies report readback and retry rebuilds reports from saved dates.
- [Missing source sheet](https://github.com/kseniyabaranava/fitatu-data-sync/issues/16). The [merged v0.2 PR](https://github.com/kseniyabaranava/fitatu-data-sync/pull/13) adds tests for rebuilding a missing derived report and preserving existing reports when the underlying day ledger is missing.
