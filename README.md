# Splunk SIEM Detection

## Project Overview

This project demonstrates practical Security Operations Center (SOC) skills using Splunk Enterprise.

The objective was to ingest synthetic authentication logs, investigate suspicious login patterns, develop threshold-based detection logic, configure an alert, and build an authentication monitoring dashboard.

## Tools and Technologies

- Splunk Enterprise
- Search Processing Language (SPL)
- CSV authentication logs
- GitHub

## Project Objectives

1. Import authentication logs into Splunk.
2. Investigate successful and failed authentication events.
3. Identify repeated failed login attempts.
4. Analyze suspicious source IP addresses and targeted accounts.
5. Correlate failed and successful authentication activity.
6. Develop a brute-force detection query.
7. Configure a Splunk alert.
8. Build an authentication monitoring dashboard.
9. Document findings in a SOC incident report.

## Key Findings

The investigation identified two source IP addresses with repeated failed authentication attempts:

| Source IP    | Account       | Failed Attempts |
| ------------ | ------------- | --------------: |
| 192.168.1.50 | admin         |               4 |
| 10.0.0.15    | administrator |               4 |

The `admin` account also recorded successful authentication events from `192.168.1.50`.

These observations represent suspicious authentication patterns requiring further investigation. They do not independently confirm a successful compromise.

## Detection Logic

The detection identifies three or more failed login attempts against the same username from the same source IP within a five-minute bucket.

## Dashboard

The authentication dashboard presents:

- Successful versus failed authentication events.
- Failed attempts by source IP.
- Targeted user accounts.
- Authentication activity over time.

## Repository Structure

- `data/` — Synthetic authentication datasets.
- `spl-queries/` — SPL investigation and detection queries.
- `screenshots/` — Evidence of Splunk configuration and results.
- `reports/` — SOC investigation documentation.

## Limitations

- All authentication events are synthetic and created for training.
- No real production environment was monitored.
- Source IP ownership and user identities were not independently verified.
- The detection requires tuning before production deployment.

## Skills Demonstrated

- SIEM log ingestion and analysis
- Splunk Search Processing Language (SPL)
- Authentication event investigation
- Threshold-based detection
- Event correlation
- Alert configuration
- Dashboard creation
- SOC incident documentation

## Conclusion

This project demonstrates a practical introductory workflow for authentication monitoring and suspicious login investigation using Splunk Enterprise.
