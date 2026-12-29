# MITRE ATT&CK mapping

Technique names and numbers were checked against MITRE's Enterprise ATT&CK data, version 20.2.
**No attribution is made.** The evidence does not identify any actor. Country values in the sign-in log describe an address, not a person.

## Observed

| Technique | Observed behavior | Evidence |
|---|---|---|
| T1566.001 Spearphishing Attachment | `report.exe` attached to fake HR and invoice mails | T06, T09 |
| T1566.002 Spearphishing Link | Links to `update-service-cdn[.]xyz` and look-alike domains | T06, T08, T21 |
| T1204.002 Malicious File | mirage runs `report.exe` from Downloads | T01 |
| T1547.001 Registry Run Keys / Startup Folder | Run key `UpdateSvc` | T02 |
| T1046 Network Service Discovery | 125 denied attempts to 84 hosts on 124 ports | T11 |
| T1078.004 Cloud Accounts | mirage's account used in Okta, AWS and Google Cloud | T12, T18, T28 |
| T1098.003 Additional Cloud Roles | Super admin, AdministratorAccess and owner roles granted | T13, T20, T28 |
| T1098.001 Additional Cloud Credentials | API token, AWS access key and service account key created | T14, T20, T28 |
| T1556.006 Multi-Factor Authentication | Factors removed, reset and enrolled | T15 |
| T1136.003 Cloud Account | `backdoor-svc` and `backdoor-svc-gcp` created | T20, T28 |
| T1087.004 Cloud Account (discovery) | Users, groups, roles and keys listed | T19 |
| T1580 Cloud Infrastructure Discovery | Networks and security groups listed | T19 |
| T1530 Data from Cloud Storage | Six files read in two clouds | T24, T31 |
| T1686.001 Cloud Firewall | AWS security group and Google Cloud firewall opened to all | T23, T29 |
| T1685.002 Disable or Modify Cloud Log | Trail stopped and deleted; log sinks deleted and disabled | T25, T32 |

## Possible but not confirmed

| Technique | Why it is only possible | Evidence |
|---|---|---|
| T1003.001 LSASS Memory | The dump command does not name the target process | T03 |
| T1071.001 Web Protocols | Regular encrypted connections; content not visible | T17 |
| T1041 Exfiltration Over C2 Channel | Large transfer to the same address; content unknown | T22 |
| T1496.001 Compute Hijacking | GPU computers created; nothing shows what they ran | T23, T30 |
| T1490 Inhibit System Recovery | Five shadow-copy deletion commands; result not recorded. The console labels them T1486, but no encryption is shown | Q08 |

## Looked for and not found

| Technique | Result |
|---|---|
| T1621 Multi-Factor Authentication Request Generation | No MFA prompt or failed sign-in is recorded for mirage (Q05) |

## Course samples

| Technique | Observed behavior | Evidence |
|---|---|---|
| T1110.003 Password Spraying | Several accounts, one failure each, one address | S01, S02 |

T1562 (Impair Defenses) was retired by MITRE in 2026. The cloud log and cloud firewall techniques above are its replacements.
