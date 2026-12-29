# Incident report: account takeover with cloud persistence

Case P2C-LAB-001. Authorized, isolated lab with synthetic data. All times are UTC. T numbers refer to [timeline.md](timeline.md).

## Executive summary

**What happened.** On 10 February 2026 someone took over the work account of an employee, "mirage". The person signed in from the same internet address that had sent fake HR and invoice mails to that employee. Only a password was needed.

Within four minutes the intruder gave the account administrator rights and weakened the sign-in protection of two colleagues, one of them the CEO. The intruder then used the account in both of the company's cloud services. There they created two hidden administrator accounts, opened six files, started large computers and turned off activity records.

A harmful program also ran on the employee's computer.

**Known impact**

- Six sensitive files were opened: finance, staff records, and passwords that systems use to talk to each other.
- Two hidden administrator accounts exist.
- The employee's computer sent about 183 MB to an unknown outside server.
- Security alerts appeared on eight computers.

**What is uncertain**

- How the password was stolen.
- Whether the mail infected the computer. The computer's log is dated two days before the first mail.
- What the 183 MB contained.
- What happened in the cloud after the records were turned off.

**What is recommended.** Tier 2 should close the hidden accounts and the employee's sessions first, then restore the cloud records, isolate the affected computers and replace every exposed password and key.

## 1. Detection and analysis

### Sequence of events

1. **Mail.** Three mails from 198.51.100.42 reached mirage on 8 and 10 February. All linked to `update-service-cdn[.]xyz`, and two carried `report.exe` (T06, T08, T09).
2. **Computer.** win11a recorded `report.exe` running, adding itself to start-up and naming the same domain (T01 to T04). These records are dated 6 February. Fifty more alerts followed on eight computers (T05).
3. **Network.** On 10 February win11a tried 125 internal connections, all denied (T11). From 10:51:59 it contacted 192.0.2.100 about every two minutes (T17). One connection sent 182,986,352 bytes (T22).
4. **Sign-in.** At 10:43:55 mirage's account was used from 198.51.100.42 with a password only (T12). Admin rights, an API token and three changes to sign-in factors followed by 10:47:55 (T13 to T15).
5. **AWS.** From 11:00:12 the account listed users and networks (T18, T19) and created `backdoor-svc` with full rights (T20). It opened a security group and requested five large computers (T23), read three files (T24), removed the audit trail (T25) and changed a start-up script (T26). `backdoor-svc` signed in twice (T27).
6. **Google Cloud.** From 12:00:05 the same steps were repeated: `backdoor-svc-gcp` with the owner role (T28), an open firewall rule (T29), three GPU computers (T30), three files (T31) and disabled logging (T32).

### Verdicts

| Stage | Verdict | Confidence |
|---|---|---|
| Phishing | True positive | High |
| Identity | True positive | High |
| Endpoint | True positive | High on win11a, Medium on seven other hosts |
| Cloud | True positive | High |

Four findings were judged not to be true positives. They are listed with reasons in [case-ticket.md](case-ticket.md).

### Facts and inferences

| Fact in the logs | Inference | Confidence |
|---|---|---|
| Mail and sign-in share 198.51.100.42 | The same party sent the mail and used the account | High |
| `report.exe` and the domain appear in the mail and on win11a | The mail campaign delivered the program | Medium, because the order is reversed |
| 12 connections, 115 to 123 s apart | An automated program was reporting to a control server | Medium |
| One transfer of 182,986,352 bytes | Company data was stolen | Medium |
| GPU computers named `crypto-miner` | The aim was mining | Medium |

## 2. Containment, eradication and recovery

These are recommendations for Tier 2. None was carried out. The full list with priorities is in [escalation-package.md](escalation-package.md).

- **Contain:** end mirage's sessions, disable the two backdoor accounts, isolate win11a.
- **Eradicate:** remove the granted roles, tokens, keys, factors, firewall rules, computers and Run key.
- **Recover:** restore cloud logging and MFA for ceo and psharma, replace the exposed keys, rebuild win11a.

## 3. After the incident

- Require MFA for every Okta and AWS sign-in. The takeover needed only a password.
- Block mail that fails DMARC. All 14 flagged mails failed it and 12 were still delivered.
- Alert when a sign-in comes from an address that sent flagged mail. See [detection/](detection/README.md).
- Alert when a cloud audit trail or log sink is changed.

## 4. Open questions

1. How was the password obtained?
2. Which clock or export date explains the 42.4 hours?
3. What did the 183 MB contain?
4. Did the changed start-up script run?
5. What happened in AWS after 11:21:30 and in Google Cloud after 12:08:30 that was not logged?

The structure follows the incident handling phases in NIST SP 800-61 Rev. 2, the version named in the project brief.
