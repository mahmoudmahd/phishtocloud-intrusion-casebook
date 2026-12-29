# Detection: sign-in from an address that sent flagged mail

**Rule file:** [signin-from-phishing-sender.kql](signin-from-phishing-sender.kql). Written in KQL as a Microsoft Sentinel analytics rule and tested in Azure Data Explorer on the lab data. It has not been deployed to a Sentinel workspace.

## What it catches

A successful Okta or AWS console sign-in from an address that sent flagged mail to the company in the previous seven days. In this case the first match is at 10:43:55:

| Before this event | Time gained |
|---|---|
| First admin change in Okta, 10:44:55 | 1 minute |
| First AWS sign-in, 11:00:12 | 16 min 17 s |
| 183 MB transfer, 11:06:55 | 23 min |

With a five-minute schedule the alert would probably arrive after the Okta changes but before the AWS sign-in.

## Suggested rule settings

| Setting | Value |
|---|---|
| Runs every | 5 minutes |
| Sign-ins checked | Last 10 minutes |
| Mail history | 7 days (the first flagged mail came two days before the sign-in) |
| Severity | High |
| Entities | Account: `User`. IP: `SrcIP` |
| ATT&CK | T1078.004 Cloud Accounts, T1566 Phishing |
| Response | Create an incident. No automatic blocking |

In Sentinel, replace the `externaldata` tables with the workspace tables and `RuleTime` with `now()`.

## Test results

All four versions were run on the same data: 10 successful sign-ins and 46 mails.

| Version | File | Matches | True positive | Not true positive | Missed |
|---|---|---|---|---|---|
| A. Any sign-in without a second factor | [test-a](test-a-password-only.kql) | 6 | 4 | 2 (psharma) | 0 |
| B. Same /24 network as a flagged sender | [test-b](test-b-same-subnet.kql) | 4 | 3 | 1 (jane.smith) | 1 |
| **Final. Exact address of a flagged sender** | [rule](signin-from-phishing-sender.kql) | **3** | **3** | **0** | **1** |
| C. Control: exact address of a clean sender | [test-c](test-c-clean-senders.kql) | 0 | | 0 | |

![Final rule](../evidence/detection-signin-from-phishing-sender.png)
![Version A](../evidence/detection-test-a-password-only.png)
![Version B](../evidence/detection-test-b-same-subnet.png)
![Control test](../evidence/detection-test-c-clean-senders.png)

### Each final match checked against the raw rows

| Match | Raw evidence | Result |
|---|---|---|
| 10:43:55 Okta, mirage | Q04 row 1: password only, proxy. Q01: same address sent five flagged mails | True positive |
| 11:00:12 AWS, mirage | Q12 row 1: console sign-in, no MFA, same address | True positive |
| 11:30:15 AWS, backdoor-svc | Q12: the account was created at 11:04:30 by the same address | True positive |

## False positives and tuning

1. **Version A was too wide.** It also matched psharma at 11:01:22 and 11:09:22. Nothing ties those two sign-ins to the intruder. Tuning: require a flagged mail from the same address.
2. **Version B was too wide.** Matching the whole /24 caught jane.smith, who used MFA from 198.51.100.22. Tuning: match the exact address.
3. **The final rule found no false positive here.** The control test also found none among 32 clean senders. Ten sign-ins are too few to estimate a real rate.

## Limits

- It misses `backdoor-svc` at 11:35:00, because 203.0.113.77 never sent mail. Version A catches that one, so it is worth keeping as a low-severity hunting query.
- It needs the mail gateway to flag the message. It does not matter whether the message was delivered.
- Shared mail services and company VPN addresses could cause false positives. Keep a list of known addresses to exclude.
