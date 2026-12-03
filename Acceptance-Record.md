# Acceptance Record

Portfolio demo [portfolio-v1.0](https://github.com/kseniyabaranava/fitatu-data-sync/releases/tag/portfolio-v1.0) is published. The tested upgrade was v0.1 from the portfolio baseline to the v0.2 candidate merged in [PR #13](https://github.com/kseniyabaranava/fitatu-data-sync/pull/13). Private sheets, diary values, and credentials were omitted from the public evidence.

## Results

| Date | Client and data | Expected and observed behavior | Status and evidence |
| --- | --- | --- | --- |
| 3 December 2026 | Google Sheets in Chrome, synthetic workbook | The demo opened with reports and no Fitatu account. A native copy retained formulas, goals, scripts and formatting. | Passed · [#5](https://github.com/kseniyabaranava/fitatu-data-sync/issues/5) |
| 3 December 2026 | Google Sheets and Apps Script, synthetic responses | In-place v0.2 upgrade preserved goals and history, restored a seeded gap, and installed both recurring triggers. | Passed · [#11](https://github.com/kseniyabaranava/fitatu-data-sync/issues/11), [#12](https://github.com/kseniyabaranava/fitatu-data-sync/issues/12) |
| 4 December 2026 | New private copy in Chrome, synthetic workbook | The public demo was reachable and the copy opened on its Daily report. Editing Targets changed the displayed goal. The temporary copy was moved to the Trash. | Passed · [Getting Started](Getting-Started) |
| 4 December 2026 | Google Sheets and Apps Script, real diary | First attempt with the old session returned a reconnect error. After refreshing the authorized session, a clean v0.1 setup imported seven unique dates. A timed repeat succeeded and the daily nutrition values matched the import. | First attempt blocked · Retest passed · [#6](https://github.com/kseniyabaranava/fitatu-data-sync/issues/6), [#7](https://github.com/kseniyabaranava/fitatu-data-sync/issues/7) |
| 4 December 2026 | Same private workbook, real diary and controlled failures | v0.2 retained seven unique dates and both goal settings. Two induced failures produced one warning. A timed real import then produced one recovery email. Both arrived in the inbox. | Passed · [#10](https://github.com/kseniyabaranava/fitatu-data-sync/issues/10), [#12](https://github.com/kseniyabaranava/fitatu-data-sync/issues/12) |
| v0.2 candidate | GitHub Actions, synthetic fixtures | Regression tests covered missing source sheets, safe retry, delayed runs and notification limits. The publication scan passed. | Passed · [CI](https://github.com/kseniyabaranava/fitatu-data-sync/actions/runs/47189401042), [#16](https://github.com/kseniyabaranava/fitatu-data-sync/issues/16) |
| 4 December 2026, 02:15 Minsk time | Private Google Sheets workbook and authorized Gmail inbox | Ran **Send test notification** once. One email arrived with subject **Fitatu Data Sync: test notification**. The plain-text body described the email-channel test and contained no diary data, credentials, or attachments. | Passed · [#19](https://github.com/kseniyabaranava/fitatu-data-sync/issues/19) |

## Repeat the checks

Use Chrome and Google Sheets for the [demo and copy workflow](Getting-Started). Follow [Setup and notifications](Setup-and-notifications) for a private Apps Script run. Check Sync Runs, repeat the same date range and verify the reports and inbox where applicable.

The [release checklist](Release-checklist) records the verification and cleanup steps. Verify source and permission changes before releasing a live integration.
