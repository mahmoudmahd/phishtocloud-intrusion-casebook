# Stage investigation notes

Each stage has the question, the evidence, what was found, what was ruled out, and the verdict. Screenshots show the result grid in Azure Data Explorer. Public addresses are masked by the queries themselves.

## Stage 1: Phishing

**Question.** Which mails were harmful, who received them, and do they connect to anything later?

**Evidence.** Two mail gateway logs, 46 messages: [Q01](queries/01-phishing-suspicious-mail.kql), [Q02](queries/02-phishing-payload-pivot.kql), [Q03](queries/03-phishing-clean-mail-check.kql).

![14 flagged mails with sender checks](evidence/01-phishing-suspicious-mail.png)

**Found**

- 14 of the 46 messages were flagged. 12 were delivered, 1 was held and 1 was quarantined.
- All 14 fail SPF and DMARC.
- Five came from 198.51.100.42. Three of those reached mirage. Two of the three carried `report.exe`, and all three linked to `update-service-cdn[.]xyz`.

![Mails with report.exe or the same domain](evidence/02-phishing-payload-pivot.png)

**Ruled out.** Missing an SPF or DMARC pass is not proof of phishing. Five clean messages miss an SPF pass and seven miss a DMARC pass, but none of the 32 clean messages fails outright.

![Sender checks on clean and flagged mail](evidence/03-phishing-clean-mail-check.png)

**Benign explanation considered.** A phishing awareness test could look like this. A test would not be followed by a sign-in and admin changes from the same address.

**Verdict.** True positive, High. An alert on the clean messages would be a false positive, Medium: the message bodies are not in the logs.

**Not known.** Whether mirage opened the mail or clicked the link.

## Stage 2: Identity

**Question.** Did anyone sign in from the sender's address, and what happened next?

**Evidence.** Okta log, 36 events: [Q04](queries/04-identity-attacker-session.kql), [Q05](queries/05-identity-baseline.kql).

![Six actions from the phishing address](evidence/04-identity-attacker-session.png)

**Found**

- At 10:43:55 mirage signed in from 198.51.100.42 with a password only, through a proxy.
- In the next four minutes the same address granted the super admin role, created an API token and changed the sign-in factors of three people.
- One session ID appears with macOS and then with Ubuntu within two minutes.

**Ruled out.** Password guessing and repeated MFA prompts. The log has no failed sign-in for any user and no MFA check for mirage.

![Sign-ins and admin actions per user](evidence/05-identity-baseline.png)

**Benign explanation considered.** An administrator working from a proxy. This does not fit: the session had to give itself the admin role at 10:44:55, and the address had sent phishing mail two days earlier.

**Verdict.** True positive, High.

**Not known.** How the password was obtained. The mail with a password reset link arrived at 11:05:14, after the sign-in, so it cannot be the cause.

### Course samples

The two sign-in samples supplied with the course show a different pattern: many accounts, one failure each, one address, then a success ([Q06](queries/06-identity-course-spray-samples.kql)). They share no user, address or date with the intrusion above, so they are kept separate. Verdict: true positive for password spraying, High. Takeover of youssef.t and r.fathy: Medium, because no MFA or later activity is recorded.

![Password spraying in the course samples](evidence/06-identity-course-spray-samples.png)

## Stage 3: Endpoint

**Question.** Did the file from the mail run, what did it start, and how far did it spread?

**Evidence.** CrowdStrike detections (54) and firewall log (149 rows): [Q07](queries/07-endpoint-first-chain.kql) to [Q11](queries/11-endpoint-beacon-interval.kql).

![First chain on win11a](evidence/07-endpoint-first-chain.png)

**Found**

- `explorer.exe` started `report.exe`. `report.exe` started `reg.exe` with this command:
  `reg add HKCU\Software\Microsoft\Windows\CurrentVersion\Run /v UpdateSvc /t REG_SZ /d C:\Users\mirage\AppData\Local\Temp\svchost_update.exe /f`
- A memory dump command and a connection command to the mail's domain followed.
- 50 later detections cover 8 hosts. `report.exe` is seen on 5 of them.

![Detections per host](evidence/08-endpoint-host-scope.png)

- On 10 February win11a scanned the internal network, then connected to three outside addresses. One of them is the address used in Stage 2.

![Connections from win11a](evidence/10-endpoint-network.png)
![Connection interval and large transfer](evidence/11-endpoint-beacon-interval.png)

**Ruled out**

- The SHA-256 of `report.exe` as an indicator ([Q09](queries/09-endpoint-hash-check.kql)). It is the hash of an empty file, and an unrelated HTML attachment has the same one.

![Hash check](evidence/09-endpoint-hash-check.png)

- The simple story "the mail arrived, then the file ran". The recorded times say the opposite.

![Order check](evidence/16-correlation-order-check.png)

**Benign explanation considered.** Software deployment or an administrator's script. A program started from Downloads that writes a Run key to a Temp folder does not fit either.

**Verdict.** True positive on win11a, High. True positive on the other hosts, Medium.

**Disagreement with the console.** Three of the five shadow-copy deletion alerts (dev-ws01, srv-file01, srv-dc01) were closed as false positive. The log gives no reason. `vssadmin.exe delete shadows /all /quiet` is rarely routine, so Tier 2 should reopen them.

**Not known.** What was inside the 183 MB transfer, and how `report.exe` reached the other hosts.

## Stage 4: Cloud

**Question.** What did the account do in the cloud after the sign-in, and who else was active?

**Evidence.** AWS CloudTrail (47 events) and Google Cloud audit log (25 events): [Q12](queries/12-cloud-aws-actions.kql), [Q13](queries/13-cloud-gcp-actions.kql), [Q14](queries/14-cloud-benign-check.kql), [Q17](queries/17-cloud-aws-discovery.kql), [Q18](queries/18-cloud-other-identities.kql).

![AWS actions](evidence/12-cloud-aws-actions.png)
![Google Cloud actions](evidence/13-cloud-gcp-actions.png)

**Found.** The same four steps in both clouds: a hidden admin account, open network rules, large computers, and removal of audit logs. Six files were read, including API keys in each cloud.

![Read-only calls in AWS](evidence/17-cloud-aws-discovery.png)

**Ruled out**

- The deployment accounts. They used one internal address and did only deployment work. The server termination at 11:32:20 fits that pattern.
- jane.smith and bob.jones. They only listed settings and used MFA in AWS.

![Other cloud identities](evidence/18-cloud-other-identities.png)
![Calls per identity](evidence/14-cloud-benign-check.png)

**Verdict.** True positive for mirage and the two backdoor accounts, High. Benign positive for the deployment accounts and the two administrators, Medium: no change record was available. The four `eve.hacker` attempts are a true positive that failed, High.

**Not known.** Whether the changed start-up script ran, and what the GPU computers did.

## How the stages connect

![Addresses shared between logs](evidence/15-correlation-shared-addresses.png)

| Link | Evidence | Confidence | Reason |
|---|---|---|---|
| Phishing to identity | 198.51.100.42 sent the mails and made the sign-in | High | Exact address in both logs |
| Phishing to endpoint | Same user, file name and domain | Medium | The recorded order is reversed and the hash has no value |
| Endpoint to identity | win11a connected to 198.51.100.42 within five minutes of the sign-in | Medium | Shows contact, not how the password was taken |
| Identity to cloud | Same address and user name | High | Exact match in Okta, AWS and Google Cloud |
| Second mail wave to cloud | 185.220.x.x sent four mails and hosts the start-up script | Medium | One shared address |
| `eve.hacker` to the intrusion | 91.219.x.x sent five mails and made the failed attempts | Low | No shared address, user or file with 198.51.100.42 |
