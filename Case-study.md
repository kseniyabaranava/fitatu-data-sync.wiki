# How I brought my Fitatu diary into Google Sheets

I had been logging my food in Fitatu for more than 200 days. As part of My Life in Data, I wanted to compare my nutrition with sleep and activity without manually bringing records from different apps together.

[Karol Świtała’s post about connecting Fitatu to n8n](https://www.linkedin.com/posts/karolswitala_recently-i-built-an-mcp-server-for-the-fitatu-activity-7440814454025633792-Tt2A) prompted me to try it. I built my own workflow around Google Sheets, where I already kept my personal statistics.

## How the project evolved

| When | What I worked on |
| --- | --- |
| June 2026 | Read the web diary, checked that the selected date matched the records, and built a local import. |
| September 2026 | Added a scheduled Apps Script import and repaired historical gaps. Re-reading completed days let corrections made in Fitatu reach the spreadsheet. |
| October 2026 | Repaired dates where a report lagged behind the underlying diary. This informed the report verification and retry checks. |
| December 2026 | Built a copyable demo with synthetic data, verified the personal import in a separate private copy, and published the portfolio documentation. |

## Decisions I tested

- **Keep dates visible when records are missing.** A day with unavailable data stays blank. A confirmed zero counts toward the average. [Report verification](https://github.com/kseniyabaranava/fitatu-data-sync/issues/4)
- **Update previously imported dates.** In a private test, I imported the same seven completed dates twice and verified that seven unique dates remained. [Import and retry verification](https://github.com/kseniyabaranava/fitatu-data-sync/issues/6)
- **Check the reports after writing data.** A successful write can still leave a stale report. I added readback and retry coverage for that case. [Historical regression](https://github.com/kseniyabaranava/fitatu-data-sync/issues/15)
- **Keep the dashboard compact.** The daily view shows calories eaten, calorie goal, protein, fat, carbohydrates and fibre. The weekly through yearly views show daily averages.

[Open the copyable demo](Getting-Started), [see the workflow](How-it-works), or [read the acceptance record](Acceptance-Record).
