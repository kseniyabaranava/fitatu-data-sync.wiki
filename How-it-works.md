# How it works

The workbook starts with synthetic records. In a private copy, the first personal import validates the diary response before switching the reports to personal data. Later imports update the selected dates and refresh the reports.

![UML activity diagram showing the demo and personal import](https://raw.githubusercontent.com/kseniyabaranava/fitatu-data-sync/cd569c023c827f999187e40c1d78d579c2b033ac/assets/fitatu-uml-activity.png)

## Example reports

These previews use the current synthetic values and conditional colours from the [demo workbook](Getting-Started). Monthly and yearly figures are daily averages over the corresponding period. A missing value stays blank, and a recorded zero counts toward the average.

### Daily

![Daily report with an example missing day and colour-coded nutrition values](https://raw.githubusercontent.com/wiki/kseniyabaranava/fitatu-data-sync/fitatu-daily-report.png)

### Monthly

![Monthly report showing average daily nutrition for seven months](https://raw.githubusercontent.com/wiki/kseniyabaranava/fitatu-data-sync/fitatu-monthly-report.png)

### Yearly

![Yearly report showing average daily nutrition for two years](https://raw.githubusercontent.com/wiki/kseniyabaranava/fitatu-data-sync/fitatu-yearly-report.png)

See [notification examples](Setup-and-notifications#example-notification-emails) for the subjects, message bodies and conditions.
