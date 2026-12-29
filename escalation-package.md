# Escalation package for Tier 2

Case P2C-LAB-001. Lab data, synthetic. All times are UTC. Prepared at Tier 1: everything below is a recommendation, and none of it has been carried out.

## Summary

The account of mirage was used from 198.51.100.42 at 10:43:55 on 2026-02-10 with a password only. That address had sent mirage phishing mail since 2026-02-08. The intruder gained admin rights in Okta, created admin accounts in AWS and Google Cloud, read six files and removed audit logs in both clouds. win11a ran `report.exe` and sent 183 MB to 192.0.2.100.

Verdict: true positive, High. Severity: Critical.

## Short timeline

The full version is in [timeline.md](timeline.md).

| Time (UTC) | Event |
|---|---|
| 02-06 14:46:27 | `report.exe` runs on win11a (recorded date is before the first mail) |
| 02-08 09:12:34 | First mail with `report.exe` reaches mirage |
| 02-10 10:43:55 | Password-only Okta sign-in from the sender's address |
| 02-10 10:44:55 to 10:47:55 | Super admin role, API token, three MFA changes |
| 02-10 11:00:12 | AWS console sign-in without MFA |
| 02-10 11:04:30 | `backdoor-svc` created in AWS |
| 02-10 11:06:55 | 183 MB sent from win11a to 192.0.2.100 |
| 02-10 11:16:20 | AWS audit trail stopped |
| 02-10 12:00:05 | `backdoor-svc-gcp` created in Google Cloud |
| 02-10 12:07:50 | Google Cloud log export deleted |
| 02-10 12:12:00 | Last recorded action |

## Indicators

| Indicator | Type | Source | Confidence | Note |
|---|---|---|---|---|
| 198.51.100.42 | Address | Mail, Okta, firewall, AWS, Google Cloud | High | Block the exact address. jane.smith works from the same /24 |
| 203.0.113.77 | Address | AWS, firewall | High | Second sign-in of `backdoor-svc`. bob.jones works from the same /24 |
| 192.0.2.100 | Address | Firewall | Medium | Regular connections and the large transfer |
| `update-service-cdn[.]xyz` | Domain | Mail, endpoint | High | In three mails and one command line |
| 185.220.x.x | Address | Mail, AWS start-up script | Medium | Real public range, masked here. Full value: Q01 without `mask()` |
| 91.219.x.x | Address | Mail, AWS, Google Cloud | Medium | Masked in the same way. All its cloud attempts failed |
| `report.exe` in Downloads | File name | Mail, endpoint | Medium | Seen on 5 hosts. A name is easy to change |
| Run key `UpdateSvc`, `svchost_update.exe` | Registry, file | Endpoint | High | win11a |
| `backdoor-svc`, `backdoor-svc-gcp` | Accounts | AWS, Google Cloud | High | Created by the intruder |
| SHA-256 `e3b0c442...b855` | Hash | Mail, endpoint | **Do not use** | Hash of an empty file. Blocking it would match harmless files |

## Recommended containment

| Priority | Recommendation | Reason |
|---|---|---|
| 1 | Consider ending all sessions of mirage and suspending the account, then removing the super admin role, the API token and the new code app | T12 to T15 |
| 1 | Consider disabling `backdoor-svc` and mirage's access key in AWS, and `backdoor-svc-gcp` with its key in Google Cloud | T20, T27, T28 |
| 1 | Consider isolating win11a from the network and keeping it powered on for evidence | T01 to T04, T17, T22 |
| 2 | Consider restoring the AWS trail and both Google Cloud log sinks | T25, T32 |
| 2 | Consider resetting MFA for ceo and psharma after checking their identity by phone | T15 |
| 2 | Consider replacing every key in the two `api-keys-production.json` files | T24, T31 |
| 2 | Consider closing the AWS security group and the `allow-all-ingress` rule, and stopping the eight new computers | T23, T29, T30 |
| 3 | Consider removing the token creator right on `deploy-pipeline` and checking the server whose start-up script changed | T26, T34 |
| 3 | Consider reopening the three shadow-copy alerts closed as false positive, starting with srv-dc01 | Q08 |
| 3 | Consider removing the 12 delivered mails and contacting the six recipients | T06, T08, T09, T21 |

## Open questions

- How was the password obtained?
- Why is the endpoint log dated 42.4 hours before the first mail?
- Did psharma make the two password-only sign-ins at 11:01:22 and 11:09:22?
- Is there a change record for the server termination by `deploy-svc` at 11:32:20?
- What was in the 183 MB transfer?

## Where the evidence is

Queries: [queries/](queries/). Screenshots and notes per stage: [stage-notes.md](stage-notes.md).
