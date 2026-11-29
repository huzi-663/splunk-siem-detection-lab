# SOC Authentication Investigation Report

**Platform:** Splunk Enterprise  |  **Data:** `SplunkLogsData.csv` (synthetic)  |  **Host:** WIN-SRV01  |  **Analyst:** Huzaifa Asim

## 1. Summary

I ingested 16 synthetic authentication events into Splunk and investigated them for brute-force behaviour. Two source IPs each produced four failed logins. One of them, `192.168.1.50`, was followed by a successful login to the same account 30 seconds after its last failure. This is suspicious and needs verification, but the data does not confirm a compromise.

## 2. Data

| Measure | Value |
|---|---:|
| Total events | 16 |
| Failed logins | 9 |
| Successful logins | 7 |
| Admin successes | 3 |

Fields: `event_time`, `username`, `src_ip`, `action`, `host`, `auth_method`. All events use password authentication on `WIN-SRV01`, on 2026-11-29 between 09:00 and 09:31.

![Imported events](../screenshots/02-data-ingestion.png)

## 3. Findings

| Username | Failed | Successful |
|---|---:|---:|
| admin | 4 | 3 |
| administrator | 4 | 0 |
| bob | 1 | 1 |
| alice | 0 | 2 |
| john | 0 | 1 |

![Failed logins](../screenshots/03-failed-logins.png)
![Failed logins by source IP](../screenshots/04-failed-logins-by-ip.png)

**192.168.1.50 → admin.** Four failures between 09:02:00 and 09:03:30 (90 seconds), then a success at 09:04:00, 30 seconds after the last failure. Further successes followed at 09:25 and 09:31.

**10.0.0.15 → administrator.** Three failures between 09:10:00 and 09:11:00, and one more at 09:30:00. There was no successful login.

**Other accounts.** `bob` had one failure then a success from `192.168.1.25`. `alice` and `john` had only successes. None met the threshold.

**No password spraying.** A check for any source IP targeting more than one account returned no results, so each suspicious IP targeted a single account.

![Spraying check, no results](../screenshots/05b-no-password-spraying-check.png)

## 4. Correlation: failure followed by success

Only one pair met "three or more failures and at least one success": `192.168.1.50` against `admin` (4 failures, 3 successes).

![Correlation](../screenshots/05-authentication-correlation.png)

## 5. Timeline

![Authentication over time](../screenshots/06-authentication-timeline.png)

| Time | Event |
|---|---|
| 09:02:00 – 09:03:30 | 4 failed logins, `admin` from `192.168.1.50` |
| 09:04:00 | Successful `admin` login from `192.168.1.50` |
| 09:10:00 – 09:11:00 | 3 failed logins, `administrator` from `10.0.0.15` |
| 09:25:00, 09:31:00 | Further successful `admin` logins from `192.168.1.50` |
| 09:30:00 | 4th failed `administrator` login from `10.0.0.15` |

## 6. Detection

The brute-force query groups failed logins into 5-minute buckets and flags three or more for the same IP and username.

| Bucket start | Source IP | Account | Failures |
|---|---|---|---:|
| 09:00 | 192.168.1.50 | admin | 4 |
| 09:10 | 10.0.0.15 | administrator | 3 |

The final `administrator` failure at 09:30 falls in a bucket on its own, so it does not trigger the rule. A scheduled Splunk alert, *SOC – Repeated Failed Login Detection*, was configured to run hourly and trigger when the number of results is greater than 0.

![Detection query](../screenshots/08a-bruteforce-detection-query.png)
![Alert configuration](../screenshots/08-bruteforce-alert.png)

## 7. Dashboard

The *SOC Authentication Monitoring* dashboard shows total events, successful versus failed logins, failed logins by source IP, targeted user accounts, and authentication activity over time.

![Dashboard](../screenshots/07-soc-dashboard.png)
![Dashboard, lower panels](../screenshots/07b-soc-dashboard-lower.png)

## 8. Assessment

**Suspicious, requires investigation.** The `admin` pattern (repeated failures, then success) is consistent with password guessing that succeeded, but it is equally consistent with an administrator mistyping a password. The `administrator` pattern looks like failed guessing with no success. Both source IPs are private (RFC 1918) addresses, so the activity would come from inside the network. The data cannot tell these cases apart.

## 9. Recommended actions

- Confirm with the `admin` account owner whether the 09:02 – 09:04 sequence was theirs.
- Identify the host behind `192.168.1.50` and `10.0.0.15` and review what each did after 09:04.
- If not confirmed, reset the `admin` password and review activity after 09:04.
- Add account lockout or MFA for `admin` and `administrator`.
- Run the alert more often than hourly, or in real time, to shorten detection delay.
- Extend the rule to treat a success after failures as higher severity.

## 10. Limitations

- Synthetic data with only 16 events; no production environment was monitored.
- Source IP ownership and user identities were not verified.
- The 5-minute threshold is fixed and untuned.
- The alert screenshot shows the configuration dialog, not a fired alert.
