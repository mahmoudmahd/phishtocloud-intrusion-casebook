# AI verification log

**How AI was used.** Claude (Anthropic) did the work in this casebook at the repository owner's request on 2026-12-29. It chose the public dataset, wrote and ran the queries in the owner's Azure Data Explorer session, and drafted every document. The owner's own check of the results is not recorded yet.

The walkthrough video was also made by AI: Claude wrote the script and an open speech model (Kokoro) reads it.

**Data shared.** Only synthetic data: the course pack and Microsoft's public training files. No real user, company or customer data was used, so there was nothing to redact. Public addresses were masked before publishing.

**Decisions.** The AI took no response action. Containment steps are recommendations for Tier 2.

| # | Task | Data shared | AI claim tested | Raw evidence checked | Result |
|---|---|---|---|---|---|
| 1 | Find a dataset with all four stages | Public sample database | The `SecurityLogs` sample in Azure Data Explorer has mail, sign-in and endpoint logs | Its `Email` table has 3,869 rows and none contains an "@". It holds a copy of the sign-in table | **Unsupported, rejected.** Another dataset was used |
| 2 | First reading of the case | Lab files | The mail arrived, the file ran, then the account was taken over | Q16: the file ran 42.4 hours before the first mail | **Unsupported, corrected.** The mail to endpoint link was lowered to Medium |
| 3 | List indicators | Endpoint and mail rows | The SHA-256 of `report.exe` identifies the malware. Microsoft's lab rules list it too | Q09: it equals the hash of an empty file, and another attachment has it | **Unsupported, rejected.** Marked "do not use" |
| 4 | Map to ATT&CK | Behavior only | T1562.007 and T1562.008 for the cloud firewall and log changes | MITRE data version 20.2: both are revoked | **Unsupported, corrected** to T1686.001 and T1685.002 |
| 5 | Write Q13 | Google Cloud log | The first version shows the target of every action | Its output had empty cells for three rows. `has` does not match part of a word | **Unsupported, corrected** with `contains` and run again |
| 6 | Write the detection | Mail and sign-in rows | Matching the /24 network would catch more of the intrusion than one address | D3: it adds only jane.smith, who used MFA, and still misses the sign-in from 203.0.113.77 | **Unsupported, rejected** |
| 7 | Link the stages | All logs | 198.51.100.42 connects mail, sign-in, computer and both clouds | Q15 and the raw rows: 53 rows in five kinds of log | **Supported** |
| 8 | Count events | All logs | The counts in the documents | Recounted in Python from the same files, without KQL | **Supported** |
| 9 | Draft the documents | Query results | Every statement can be traced to a saved query | Compared with the query results | **Corrected.** Two statements were removed because no saved query shows them |
