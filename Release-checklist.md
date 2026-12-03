# Live sync release checklist

Use GitHub Releases for accepted versions. Tag the reviewed commit and include links to the issues, pull requests and verification evidence. Keep the GitHub Projects `Release` field aligned with the corresponding release.

- **v0.1 · Setup and diary sync.** Synthetic snapshot, private owner setup, verified first import and repeat, daily scheduling and duplicate checks.
- **v0.2 · Goals and sync monitoring.** Report thresholds, missing-run checks and failure or recovery notifications. Confirm the scope against the accepted changes before cutting the tag.

- [x] Development workbook has separate example data and daily, weekly, monthly, quarterly and yearly reports.
- [x] Synthetic checks cover planned versus eaten values, missing data, a recorded zero, duplicate source identifiers, calendar boundaries and retry after failed writeback.
- [ ] Fitatu confirms the access route for an automated personal sync and the terms for distributing its setup. [Fitatu terms, VI.4(a)](https://www.fitatu.com/en/regulations)
- [x] In a fresh private workbook, import a populated diary with the owner session and compare the daily reports with the imported entries.
- [ ] For a supported live release, verify an empty source day and the eaten marker directly against Fitatu.
- [x] Repeat the real import by timer and verify the imported dates remain unique and the reports match.
- [ ] Verify a scheduled run can refresh an expired session using supported owner access.
- [x] Install the daily trigger and verify a successful time-driven import in Sync Runs.
- [ ] Link each implementation issue and PR to requirements and checks. Verify GitHub Actions on the proposed merge.
- [ ] Review the exact public content and destination, including Git diff, staged and untracked delivery files, reachable history, assets and metadata. Record only synthetic or redacted evidence.

## Private Google Sheets acceptance

A single disposable workbook passed a clean v0.1 setup and an in-place v0.2 upgrade using synthetic Fitatu responses. The v0.1 timed probe logged success. The upgrade preserved calorie goals and unique diary dates, repaired a historical gap, and installed both recurring triggers. Controlled timed runs delivered one warning and one recovery email. CI covered the 36-hour threshold and missing-ledger safety.

[PR #13](https://github.com/kseniyabaranava/fitatu-data-sync/pull/13) merged after these checks. A separate [provider-access check](https://github.com/kseniyabaranava/fitatu-data-sync/issues/3) remains open for publishing the live sync.

### Real-data retest

On 4 December 2026, a fresh authorized session completed the v0.1 first import and timed repeat in a private Google Sheets copy. After an in-place v0.2 upgrade, the ledger still contained seven unique diary dates, all five daily nutrition values matched the imported entries on each date, and both calorie goal settings remained effective. A deliberate failure produced one warning despite a repeat. The subsequent time-driven import fetched real records and delivered one recovery email. Test credentials and triggers were removed afterward.

The provider-access issue remains open for formal authorization of a publicly supported automated sync.

## v0.2 upgrade acceptance

- [x] In a private v0.1 copy, set a default calorie goal and dated override, and verify both still apply after upgrading.
- [x] Upgrade in place and verify real dates remain unique. Verify historical gap repair separately with a seeded gap.
- [x] With synthetic test data, confirm that a failed historical read is logged separately and does not prevent the recent import from completing.
- [x] In the synthetic run, run **Enable daily import** twice. Verify one daily trigger and one six-hour health trigger remain.
- [x] In a fresh v0.2 private copy, verify a real import, repeat without duplicate dates, and warning and recovery delivery with time-driven runs.
- [x] In the real-data upgrade copy, verify one warning for two controlled failures and one recovery notice after a successful timed import.

## Final template and cleanup

- [x] Keep one canonical published Google Sheets demo with synthetic reports and bound scripts.
- [x] Verify that a native copy opens on synthetic reports, includes both scripts and shows the Fitatu Sync menu.
- [x] Publish the template link in the portfolio release notes and keep the setup guide and verification record in the Wiki.
- [x] Remove test triggers and credentials and move disposable Drive copies to the Trash. Preserve the canonical demo.
- The private Development workbook remains separate from the demo. MAIN was left untouched.
