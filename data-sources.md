# Data sources and assumptions

Everything here is synthetic training data. No raw log file is stored in this repository.

## Why two sources

The course pack for this topic contains two small sign-in samples and no mail, endpoint or cloud logs. The project brief says that public training data may be used, with its source documented, when the lab does not supply a full scenario.

| Source | Used for | Access |
|---|---|---|
| Microsoft Sentinel Training Lab, in the public repository `Azure/Azure-Sentinel`, folder `Tools/Microsoft-Sentinel-Training-Lab/Artifacts/Telemetry` | Main intrusion | Read by each query at commit `21a2eb28c11d980c93560ffe847a2516fcc75332`. MIT License, Copyright (c) Microsoft Corporation |
| Course pack c5-t1: `auth-events-sample.csv` and `sample_signins.txt` | Password spraying samples | Nine synthetic rows written into Q06 |

Microsoft describes the lab data as pre-recorded: https://techcommunity.microsoft.com/blog/microsoftsentinelblog/introducing-the-microsoft-sentinel-training-lab-hands-on/4513274

## Files used

Counted by [Q00](queries/00-data-inventory.kql).

| Lab file | Rows | Content |
|---|---|---|
| `Custom/SEG_MailGuard_CL.csv` | 5 | Mail gateway |
| `Custom/MailGuard365_Threats_CL.csv` | 41 | Mail gateway |
| `Custom/OktaV2_CL.csv` | 36 | Sign-ins and identity changes |
| `BuildIn/CrowdStrikeDetections.csv` | 54 | Endpoint detections |
| `BuildIn/CommonSecurityLog.csv` | 149 | Palo Alto firewall |
| `BuildIn/AWSCloudTrail.csv` | 47 | AWS audit log |
| `BuildIn/GCPAuditLogs.csv` | 25 | Google Cloud audit log |

![Rows and time range per source](evidence/00-data-inventory.png)

The lab folder also holds other scenarios (for example Windows events from other computers). They share no user, host or address with this case and were not used.

## Assumptions

1. **Date format.** Most files write dates as day/month/year. The CrowdStrike rows confirm it: 06/02/2026 is also stored inside the row as 2026-02-06.
   `MailGuard365_Threats_CL.csv` shows 02/10/2026. Read as month/day/year, it falls on 10 February, the same morning as the sign-in, firewall and AWS logs. Read the other way it would be 2 October 2026, months after Microsoft announced this lab in April 2026. One subject line does mention an October pay stub, so the rows that depend on this reading are marked Medium.
   The main link does not depend on it: the three SEG mails use an unambiguous format (2026-02-08) and come from the same address.
2. **Time zone.** Times without a zone are read as UTC.
3. **Recorded time.** The lab's loading script replaces the event time with the loading time. This case uses the times written in the files.

## What the data does not have

- No record of a mail being opened or a link being clicked.
- No successful or failed MFA prompt for mirage.
- No firewall log for 6 February and no DNS log linking `update-service-cdn[.]xyz` to 192.0.2.100.
- No change records or asset owners for the deployment accounts.

## Masking

- Public addresses outside the documentation ranges are cut to two parts (`185.220.x.x`) by the `mask()` function inside the queries.
- Mail domains of users are removed, and harmful links are written as `hxxps://` with `[.]`.
- Access keys, account numbers and session values are left out.
