# Case ticket P2C-LAB-001

Authorized, isolated lab. Synthetic training data only. All times are UTC.

| Field | Entry |
|---|---|
| Title | Account takeover with cloud persistence and data access |
| Trigger | Phishing mail to user mirage rated "Phishing" but delivered, 2026-02-08 09:12:34 (T06) |
| Prepared | 2026-12-29, by Claude (AI assistant) for the repository owner |
| Status | Escalated to Tier 2 |
| Severity | Critical: admin rights gained, audit logs removed, sensitive files read |

## Entities

| Type | Value |
|---|---|
| Main user | mirage |
| Users whose sign-in protection was changed | psharma, ceo |
| Accounts created by the intruder | `backdoor-svc` (AWS), `backdoor-svc-gcp` (Google Cloud) |
| Main host | win11a (10.0.1.50) |
| Other hosts with detections | it-ws01, dev-ws01, srv-file01, win11b, win11d, win11c, srv-dc01 |
| Addresses | 198.51.100.42, 203.0.113.77, 192.0.2.100, 185.220.x.x, 91.219.x.x |
| Domain | `update-service-cdn[.]xyz` |
| File | `report.exe` |

## Verdict per stage

| Stage | Verdict | Confidence | Why |
|---|---|---|---|
| 1. Phishing | True positive | High | 14 flagged mails, all failing SPF and DMARC; 12 were delivered |
| 2. Identity | True positive | High | The sign-in came from the address that sent the phishing mail, and admin and MFA changes followed within four minutes |
| 3. Endpoint | True positive on win11a | High | `report.exe` started a persistence command and named the domain from the mail |
| 3. Endpoint | True positive on the other seven hosts | Medium | Same file or commands, but the records are short and some alerts were already closed as false positive |
| 4. Cloud | True positive | High | Same address and user name; new admin accounts, files read, audit logs removed |

## Findings that are not true positives

| Finding | Verdict | Confidence | Why |
|---|---|---|---|
| Server termination and uploads by `deploy-svc` and `deploy-pipeline` | Benign positive | Medium | Always 10.0.5.100, always deployment work. No change record was available |
| Listing calls by jane.smith and bob.jones | Benign positive | Medium | Read-only, with MFA in AWS. jane.smith's address is only in the same /24 as the intruder's |
| Clean mail that misses an SPF or DMARC pass (5 and 7 of 32) | False positive if alerted | Medium | No outright failure, and the gateway rated them clean |
| Two password-only sign-ins by psharma (11:01:22 and 11:09:22) | Benign positive, to be confirmed | Low | Same country as her other events, but her SMS factor had been removed at 10:46:55 |

## Uncertainty

- How the password of mirage was obtained is not recorded.
- The endpoint log is dated before the first mail (42.4 hours), so the mail is not proven to be the source of the infection.
- The content of the 183 MB transfer is unknown.
- After the audit logs were removed, cloud activity may be missing.

## Actions within Tier 1 authority

Read the logs, ran and saved the queries, recorded the verdicts, prepared the escalation package. No account, session, host or firewall was changed.

## Next action

Tier 2 reviews [escalation-package.md](escalation-package.md) and decides on containment.
