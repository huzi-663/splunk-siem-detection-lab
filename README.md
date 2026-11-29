# Splunk SIEM Detection Lab

## Project Overview

A hands-on Security Operations Center (SOC) project using Splunk Enterprise. I ingested synthetic authentication logs, investigated suspicious login patterns, built threshold-based detection logic, configured a scheduled alert, and built an authentication monitoring dashboard.

## Tools and Technologies

- Splunk Enterprise
- Search Processing Language (SPL)
- CSV authentication logs
- GitHub

## Dataset

`data/SplunkLogsData.csv`: 16 synthetic events from host `WIN-SRV01` on 2026-11-29.

| Measure | Value |
|---|---:|
| Total events | 16 |
| Failed logins | 9 |
| Successful logins | 7 |
| Admin successes | 3 |

## Project Objectives

1. Import authentication logs into Splunk.
2. Investigate successful and failed authentication events.
3. Identify repeated failed login attempts.
4. Analyze suspicious source IP addresses and targeted accounts.
5. Correlate failed and successful authentication activity.
6. Develop a brute-force detection query.
7. Configure a Splunk alert.
8. Build an authentication monitoring dashboard.
9. Document findings in a SOC investigation report.

## Key Findings

| Source IP | Account | Failed | Successful | Pattern |
|---|---|---:|---:|---|
| 192.168.1.50 | admin | 4 | 3 | 4 failures in 90 seconds, then a success 30 seconds later |
| 10.0.0.15 | administrator | 4 | 0 | 3 failures in 1 minute, 1 more later, no success |

| Username | Failed | Successful |
|---|---:|---:|
| admin | 4 | 3 |
| administrator | 4 | 0 |
| bob | 1 | 1 |
| alice | 0 | 2 |
| john | 0 | 1 |

These are suspicious authentication patterns requiring further investigation. They do not independently confirm a compromise. No source IP targeted more than one account, so there was no password-spraying pattern.

![Failed logins by source IP](screenshots/04-failed-logins-by-ip.png)

## Detection Logic

The detection flags three or more failed logins against the same username from the same source IP within a five-minute bucket. In this dataset it flags `admin` from `192.168.1.50` (4 failures) and `administrator` from `10.0.0.15` (3 failures). A separate correlation query finds failures followed by a success and returns only `192.168.1.50` / `admin`.

A scheduled alert, *SOC – Repeated Failed Login Detection*, triggers when the number of results is greater than 0.

## Dashboard

The *SOC Authentication Monitoring* dashboard shows:

- Total events.
- Successful versus failed authentication events.
- Failed attempts by source IP.
- Targeted user accounts.
- Authentication activity over time.

![SOC dashboard](screenshots/07-soc-dashboard.png)

## Repository Structure

- `data/`: synthetic authentication dataset.
- `spl-queries/`: SPL investigation and detection queries.
- `screenshots/`: evidence of ingestion, searches, dashboard and alert.
- `reports/`: [SOC investigation report](reports/SOC_Authentication_Investigation_Report.md).

## Limitations

- All events are synthetic and created for training; no production environment was monitored.
- Only 16 events, so the results show the method, not real-world rates.
- Source IP ownership and user identities were not verified.
- The detection threshold is untuned and the alert runs on an hourly schedule.

## Skills Demonstrated

- SIEM log ingestion and analysis
- Splunk Search Processing Language (SPL)
- Authentication event investigation
- Threshold-based detection
- Event correlation
- Alert configuration
- Dashboard creation
- SOC investigation documentation

## Conclusion

This project shows a practical introductory workflow for authentication monitoring and suspicious login investigation in Splunk Enterprise.
