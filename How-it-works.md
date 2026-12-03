# How it works

The workbook starts with synthetic records. In a private copy, the first personal import validates the diary response before switching the reports to personal data. Later imports update the selected dates and refresh the reports.

![UML activity diagram showing the demo and personal import](https://raw.githubusercontent.com/kseniyabaranava/fitatu-data-sync/cd569c023c827f999187e40c1d78d579c2b033ac/assets/fitatu-uml-activity.png)

## Example reports

These previews use the current synthetic values and conditional colours from the [demo workbook](Getting-Started). Monthly and yearly figures are daily averages over the corresponding period. A missing value stays blank, and a recorded zero counts toward the average.

### Calorie tracker

The yearly calendar shows 317 logged days in this synthetic example. August is intentionally empty. Each filled square shows how that day's calories compare with its target. The calendar updates from the same data as Daily when an import adds or changes diary dates. The year defaults to the latest year in the data.

[![Yearly calorie tracker showing 2026 as coloured squares, with August blank](https://raw.githubusercontent.com/wiki/kseniyabaranava/fitatu-data-sync/fitatu-calorie-calendar.png)](https://docs.google.com/spreadsheets/d/1PL0aB1B8ivk-yyKZbeHvaZ6jrLDxuoV30VL4bxlWOsI/edit#gid=8121190)

### Daily

![Daily report with colour-coded nutrition values](https://raw.githubusercontent.com/wiki/kseniyabaranava/fitatu-data-sync/fitatu-daily-report.png?v=20261204)

### Monthly

![Monthly report showing average daily nutrition and a month without entries](https://raw.githubusercontent.com/wiki/kseniyabaranava/fitatu-data-sync/fitatu-monthly-report.png?v=20261204)

### Yearly

![Yearly report showing average daily nutrition for two years](https://raw.githubusercontent.com/wiki/kseniyabaranava/fitatu-data-sync/fitatu-yearly-report.png?v=20261204)

See [notification examples](Setup-and-notifications#example-notification-emails) for the subjects, message bodies and conditions.
