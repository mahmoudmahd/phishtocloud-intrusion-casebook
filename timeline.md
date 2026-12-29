# Investigation timeline

All times are UTC. This is lab data (synthetic). `Q` and `D` numbers refer to the files in [queries/](queries/) and [detection/](detection/).
The Event column holds facts read from the logs. Anything inferred is in the last column.

## Main intrusion

| # | Time (UTC) | Source | Event | Evidence | Confidence | Reason or inference |
|---|---|---|---|---|---|---|
| T01 | 2026-02-06 14:46:27 | Endpoint (CrowdStrike) | On win11a, user mirage runs `report.exe` from Downloads. Parent: `explorer.exe` | [Q07](queries/07-endpoint-first-chain.kql) | High | Process, parent and path are recorded |
| T02 | 2026-02-06 14:50:15 | Endpoint | `report.exe` starts `reg.exe`, which adds the Run key `UpdateSvc` for `svchost_update.exe` in the Temp folder | [Q07](queries/07-endpoint-first-chain.kql) | High | Parent process ties it to T01 |
| T03 | 2026-02-06 14:51:42 | Endpoint | `rundll32.exe comsvcs.dll MiniDump` runs. Parent: `cmd.exe` | [Q07](queries/07-endpoint-first-chain.kql) | Medium | The command line has no target process, so "LSASS dump" rests on the product's label |
| T04 | 2026-02-06 15:18:42 | Endpoint | `report.exe --connect update-service-cdn[.]xyz` runs | [Q07](queries/07-endpoint-first-chain.kql) | Medium | The command is recorded. No firewall log from 6 February shows whether it connected |
| T05 | 2026-02-06 17:43:12 to 18:42:00 | Endpoint | 50 more detections on 8 hosts | [Q08](queries/08-endpoint-host-scope.kql) | Medium | Repeated short command lines with little detail, and some alerts were already closed as false positive in the console |
| T06 | 2026-02-08 09:12:34 | Mail gateway (SEG) | Fake HR mail from 198.51.100.42 is delivered to mirage with `report.exe` and a link to `update-service-cdn[.]xyz` | [Q01](queries/01-phishing-suspicious-mail.kql), [Q02](queries/02-phishing-payload-pivot.kql) | High | SPF, DKIM and DMARC all fail |
| T07 | 2026-02-08 09:15:12 | Mail gateway (SEG) | A second mail with `report.exe` is held before it reaches psharma | [Q02](queries/02-phishing-payload-pivot.kql) | High | Action is "Hold" |
| T08 | 2026-02-08 09:30:55 | Mail gateway (SEG) | Fake sign-in warning from 198.51.100.42 is delivered to mirage with a link to the same domain | [Q02](queries/02-phishing-payload-pivot.kql) | High | Same sender address and domain as T06 |
| T09 | 2026-02-10 09:58:22 | Mail gateway (MailGuard365) | Fake invoice mail from 198.51.100.42 is delivered to mirage with `report.exe` and a link to the same domain | [Q01](queries/01-phishing-suspicious-mail.kql), [Q02](queries/02-phishing-payload-pivot.kql) | Medium | The mail is certain. The date depends on how the export's date format is read (see [data-sources.md](data-sources.md)) |
| T10 | 2026-02-10 10:02:11 | Mail gateway (MailGuard365) | Mail with `meeting-notes.docm` to admin is quarantined | [Q01](queries/01-phishing-suspicious-mail.kql) | Medium | Same date note as T09 |
| T11 | 2026-02-10 10:39:55 to 10:42:36 | Firewall | win11a makes 125 denied attempts to 84 internal hosts on 124 ports | [Q10](queries/10-endpoint-network.kql) | High | Pattern of a port scan |
| T12 | 2026-02-10 10:43:55 | Okta | mirage signs in from 198.51.100.42 through a proxy with a password only | [Q04](queries/04-identity-attacker-session.kql) | High | Same address that sent T06 to T10 |
| T13 | 2026-02-10 10:44:55 | Okta | The session gives mirage the super admin role | [Q04](queries/04-identity-attacker-session.kql) | High | |
| T14 | 2026-02-10 10:45:55 | Okta | An API token is created | [Q04](queries/04-identity-attacker-session.kql) | High | |
| T15 | 2026-02-10 10:46:55 to 10:47:55 | Okta | psharma's SMS factor is removed, all of the CEO's factors are reset, a new code app is enrolled for mirage | [Q04](queries/04-identity-attacker-session.kql) | High | |
| T16 | 2026-02-10 10:48:30 to 10:49:15 | Firewall | win11a opens two connections to 198.51.100.42 on port 443 | [Q10](queries/10-endpoint-network.kql) | High | Links the workstation to the address used in T12. Purpose unknown |
| T17 | 2026-02-10 10:51:59 to 11:13:55 | Firewall | win11a opens 12 small connections to 192.0.2.100, about 120 s apart. One spyware alert at 10:52:12 | [Q10](queries/10-endpoint-network.kql), [Q11](queries/11-endpoint-beacon-interval.kql) | Medium | Regular timing suggests automated control traffic. The content is encrypted |
| T18 | 2026-02-10 11:00:12 | AWS CloudTrail | mirage signs in to the AWS console from 198.51.100.42 without MFA | [Q12](queries/12-cloud-aws-actions.kql) | High | Same address and user name as T12 |
| T19 | 2026-02-10 11:01:02 to 11:01:38 | AWS CloudTrail | mirage makes 10 listing calls on users, roles, networks and keys | [Q17](queries/17-cloud-aws-discovery.kql) | High | |
| T20 | 2026-02-10 11:04:30 to 11:06:15 | AWS CloudTrail | mirage creates user `backdoor-svc`, gives it an access key and the AdministratorAccess policy | [Q12](queries/12-cloud-aws-actions.kql) | High | |
| T21 | 2026-02-10 11:05:14 to 11:15:30 | Mail gateway (MailGuard365) | Nine more phishing mails are delivered to six mailboxes from two other addresses | [Q01](queries/01-phishing-suspicious-mail.kql) | Medium | Same date note as T09. The link to this intrusion is partial (see T26 and T33) |
| T22 | 2026-02-10 11:06:55 | Firewall | win11a sends 182,986,352 bytes to 192.0.2.100 in one connection | [Q11](queries/11-endpoint-beacon-interval.kql) | Medium | The size is certain. That it was stolen data is inferred |
| T23 | 2026-02-10 11:09:45 to 11:11:30 | AWS CloudTrail | mirage opens a security group to 0.0.0.0/0 and requests five p3.16xlarge computers | [Q12](queries/12-cloud-aws-actions.kql) | High | The purpose of the computers is not shown |
| T24 | 2026-02-10 11:14:10 to 11:15:02 | AWS CloudTrail | mirage reads three files: finance budget, employee records, production API keys | [Q12](queries/12-cloud-aws-actions.kql) | High | |
| T25 | 2026-02-10 11:16:20 to 11:21:30 | AWS CloudTrail | mirage stops and then deletes the audit trail `management-events-trail` | [Q12](queries/12-cloud-aws-actions.kql) | High | Later AWS activity may be missing |
| T26 | 2026-02-10 11:26:30 | AWS CloudTrail | mirage changes a server's start-up script so that it downloads and runs a file from 185.220.x.x | [Q12](queries/12-cloud-aws-actions.kql), [Q15](queries/15-correlation-shared-addresses.kql) | High | 185.220.x.x also sent four of the mails in T21. Nothing shows that the script ran |
| T27 | 2026-02-10 11:27:45 to 11:35:00 | AWS CloudTrail | `backdoor-svc` gets a console password, then signs in from 198.51.100.42 (11:30:15) and 203.0.113.77 (11:35:00) | [Q12](queries/12-cloud-aws-actions.kql) | High | win11a also connected to 203.0.113.77 at 11:15:30 (Q10) |
| T28 | 2026-02-10 12:00:05 to 12:02:45 | Google Cloud audit | mirage creates service account `backdoor-svc-gcp`, a key for it, and gives it the owner role | [Q13](queries/13-cloud-gcp-actions.kql) | High | Same address as T12 and T18 |
| T29 | 2026-02-10 12:03:30 | Google Cloud audit | mirage adds a firewall rule that allows all inbound traffic | [Q13](queries/13-cloud-gcp-actions.kql) | High | |
| T30 | 2026-02-10 12:04:15 to 12:10:00 | Google Cloud audit | Three large GPU computers named `crypto-miner-01` to `-03` are created | [Q13](queries/13-cloud-gcp-actions.kql) | Medium | Creation is certain. Mining is inferred from the names |
| T31 | 2026-02-10 12:06:10 to 12:11:45 | Google Cloud audit | mirage reads a financial report, an employee data export and production API keys | [Q13](queries/13-cloud-gcp-actions.kql) | High | |
| T32 | 2026-02-10 12:07:50 to 12:08:30 | Google Cloud audit | One log export is deleted and the default one is disabled | [Q13](queries/13-cloud-gcp-actions.kql) | High | Later activity may be missing |
| T33 | 2026-02-10 11:34:10 to 12:09:15 | AWS and Google Cloud | Four attempts by `eve.hacker` from 91.219.x.x all fail | [Q18](queries/18-cloud-other-identities.kql) | High | The address also sent five of the mails in T21. No link to 198.51.100.42 was found |
| T34 | 2026-02-10 12:12:00 | Google Cloud audit | mirage gets the right to create tokens for the `deploy-pipeline` account | [Q13](queries/13-cloud-gcp-actions.kql) | High | Last recorded action |

## Order problem

The endpoint export is dated 6 February and the first recorded mail is dated 8 February. The first recorded run of `report.exe` is therefore **42.4 hours before** the first recorded mail that carries it ([Q16](queries/16-correlation-order-check.kql)).
The logs do not show which explanation is right:

- the file first arrived some other way, or in a mail that is not in the export;
- the endpoint export was recorded on a different day from the others.

The timeline keeps the recorded times. It does not claim that the mail caused the execution.

## Course samples (separate, not part of the intrusion)

| # | Time (UTC) | Source | Event | Evidence | Confidence | Reason or inference |
|---|---|---|---|---|---|---|
| S01 | 2026-03-02 03:10:01 to 03:11:40 | auth-events-sample | Four accounts fail from 203.0.113.45, then youssef.t succeeds 93 s after the last failure | [Q06](queries/06-identity-course-spray-samples.kql) | High for the spray, Medium for the takeover | No MFA or later activity is recorded |
| S02 | 2026-03-14 08:01:12 to 08:01:24 | sample_signins | Three accounts fail from 203.0.113.45, then r.fathy succeeds 5 s after the last failure | [Q06](queries/06-identity-course-spray-samples.kql) | High for the spray, Medium for the takeover | r.fathy had no earlier failure |
