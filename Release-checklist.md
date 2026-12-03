# Live sync release checklist

Use GitHub Releases for accepted versions. Tag the reviewed commit and include links to the issues, pull requests and verification evidence. Keep the GitHub Projects `Release` field aligned with the corresponding release.

The [portfolio demo release](https://github.com/kseniyabaranava/fitatu-data-sync/releases/tag/portfolio-v1.0) is published. The separate v0.1 and v0.2 live-sync release entries remain drafts. The results below record what was tested in the private workbook.

- **v0.1 · Setup and diary sync.** Synthetic snapshot, private owner setup, verified first import and repeat, daily scheduling and duplicate checks.
- **v0.2 · Goals and sync monitoring.** Report thresholds, missing-run checks and failure or recovery notifications. Confirm the scope against the accepted changes before cutting the tag.

- [x] The public demo opens with synthetic data and daily, weekly, monthly, quarterly and yearly reports.
- [x] Synthetic checks cover planned versus eaten values, missing data, a recorded zero, duplicate source identifiers, calendar boundaries and retry after failed writeback.
- [x] In a fresh private workbook, import a populated diary with the owner session and compare the daily reports with the imported entries.
- [x] Repeat the real import by timer and verify the imported dates remain unique and the reports match.
- [x] Install the daily trigger and verify a successful time-driven import in Sync Runs.
- [x] Link implementation issues and PRs to requirements and checks in the [Backlog](Backlog). GitHub Actions passed for the merged [v0.2 candidate](https://github.com/kseniyabaranava/fitatu-data-sync/actions/runs/47189401042) and the [documentation move](https://github.com/kseniyabaranava/fitatu-data-sync/actions/runs/47208707132).
- [x] Review the public repository, Wiki and portfolio release. Check the Git diff, staged and untracked delivery files, reachable history, and both PNG assets and their metadata. The publication scan passed. Public evidence uses synthetic examples and redacted acceptance results.

## Private Google Sheets acceptance

A single disposable workbook passed a clean v0.1 setup and an in-place v0.2 upgrade using synthetic Fitatu responses. The v0.1 timed probe logged success. The upgrade preserved calorie goals and unique diary dates, repaired a historical gap, and installed both recurring triggers. Controlled timed runs delivered one warning and one recovery email. CI covered the 36-hour threshold and missing-ledger safety.

[PR #13](https://github.com/kseniyabaranava/fitatu-data-sync/pull/13) merged after these checks.

### Real-data retest

The private real-data run passed on 4 December 2026. See the [Acceptance Record](Acceptance-Record#results) for the outcome and limits.

## v0.2 upgrade acceptance

- [x] In a private v0.1 copy, set a default calorie goal and dated override, and verify both still apply after upgrading.
- [x] Upgrade in place and verify real dates remain unique. Verify historical gap repair separately with a seeded gap.
- [x] With synthetic test data, confirm that a failed historical read is logged separately and does not prevent the recent import from completing.
- [x] In the synthetic run, run **Enable daily import** twice. Verify one daily trigger and one six-hour health trigger remain.
- [x] In a fresh v0.2 private copy, verify a real import, repeat without duplicate dates, and warning and recovery delivery with time-driven runs.
- [x] In the real-data upgrade copy, verify one warning for two controlled failures and one recovery notice after a successful timed import.

- [x] Run **Send test notification** separately and confirm the test email in the inbox. [Issue #19](https://github.com/kseniyabaranava/fitatu-data-sync/issues/19) · [Acceptance Record](Acceptance-Record#results)

## Final template and cleanup

- [x] Keep one canonical published Google Sheets demo with synthetic reports and bound scripts.
- [x] Verify that a native copy opens on synthetic reports, includes both scripts and shows the Fitatu Sync menu.
- [x] Publish the template link in the portfolio release notes and keep the setup guide and verification record in the Wiki.
- [x] Remove test triggers and credentials and move disposable Drive copies to the Trash. Preserve the canonical demo.
