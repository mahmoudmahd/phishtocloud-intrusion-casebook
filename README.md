# PhishToCloud Intrusion Casebook

A Tier 1 investigation of one intrusion across mail, identity, endpoint and cloud logs.

**Scope.** Authorized, isolated lab. Synthetic, public training data only: the Microsoft Sentinel Training Lab files and two small samples from the course ([data-sources.md](data-sources.md)). This is lab work, not client or employment work. All times are UTC.

## The case in short

Someone used a phishing address to sign in as the user "mirage", gained admin rights in four minutes, created hidden admin accounts in AWS and Google Cloud, read six files and turned off audit logs. The user's computer ran `report.exe` and sent 183 MB to an outside server.

| Stage | Verdict | Confidence | Main evidence |
|---|---|---|---|
| 1. Phishing | True positive | High | 14 flagged mails, 12 delivered, all failing SPF and DMARC |
| 2. Identity | True positive | High | Password-only sign-in from the sender's address, then admin and MFA changes |
| 3. Endpoint | True positive | High on win11a, Medium on seven other hosts | `report.exe`, Run key, connection to the mail's domain |
| 4. Cloud | True positive | High | Backdoor accounts, files read, logs removed in two clouds |

Four findings were judged benign or false positive. They are in the [case ticket](case-ticket.md).

**Main uncertainties**

- The first run of `report.exe` is recorded 42.4 hours before the first mail, so the mail is not proven to be the cause.
- How the password was obtained is not in the logs.
- The content of the 183 MB transfer is unknown.

## Deliverables

| File | What it is |
|---|---|
| [case-ticket.md](case-ticket.md) | Trigger, entities, verdicts, uncertainty, next action |
| [timeline.md](timeline.md) | UTC timeline with source, event, evidence and confidence |
| [incident-report.md](incident-report.md) | Executive summary and full report |
| [escalation-package.md](escalation-package.md) | Hand-off to Tier 2: indicators, recommended containment, open questions |
| [stage-notes.md](stage-notes.md) | Question, findings, what was ruled out and verdict for each stage |
| [attack-mapping.md](attack-mapping.md) | MITRE ATT&CK mapping |
| [detection/](detection/README.md) | Detection rule, tests, false positives and tuning |
| [queries/](queries/) | 19 saved queries |
| [evidence/](evidence/README.md) | Cropped screenshots of the results |
| [ai-verification-log.md](ai-verification-log.md) | What AI did, what it got wrong and how that was checked |
| [challenge-questions.md](challenge-questions.md) | Eight challenge questions with answers |
| [defense/](defense/README.md) | AI-narrated walkthrough video (5 min 24 s) with transcript. Synthetic voice, not a recording of the repository owner |
| [data-sources.md](data-sources.md) | Data origin, license, assumptions and gaps |

## MITRE ATT&CK

Observed: T1566.001, T1566.002, T1204.002, T1547.001, T1046, T1078.004, T1098.001, T1098.003, T1556.006, T1136.003, T1087.004, T1580, T1530, T1686.001, T1685.002.
Behavior and evidence for each one are in [attack-mapping.md](attack-mapping.md). No attribution to any actor is made.

## Detection

The rule alerts on a sign-in from an address that sent flagged mail in the last seven days. On the lab data it gives 3 matches, all true positives, and the first comes one minute before the first admin change. Two wider versions were tested and rejected because they matched unrelated users. See [detection/README.md](detection/README.md).

## How AI was used

Claude (Anthropic) ran the queries and wrote the drafts at the repository owner's request. Nine uses are logged. Seven were rejected or corrected after checking the raw logs, including the first version of the story. Details: [ai-verification-log.md](ai-verification-log.md).

## Run the queries again

1. Open https://dataexplorer.azure.com and sign in with any Microsoft account. The public `help` cluster is free.
2. Paste a whole file from [queries/](queries/) or [detection/](detection/) and press Run.
3. Compare the output with the "Result" line at the top of the file.

Each query reads its data from Microsoft's public repository at a fixed commit, so the result should not change.
