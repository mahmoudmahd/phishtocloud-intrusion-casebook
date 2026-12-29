# Walkthrough video

**This video is AI-narrated.** The voice is synthetic. It is not a recording of the repository owner.

Length: 5 min 24 s. Watch it at https://mahmoudmahd.github.io/phishtocloud-intrusion-casebook/defense/ or download [walkthrough.mp4](walkthrough.mp4).

It covers the order of the investigation, the verdicts, the remaining uncertainty, how the AI output was checked, and three challenge questions.

## Transcript

This is an AI narrated walkthrough of the PhishToCloud casebook. The voice is synthetic. The investigation was done with Claude, an AI assistant, on synthetic lab data. It covers four stages, the verdicts, what is still uncertain, and how the AI output was checked.

First, the scope. This is an authorized, isolated lab. The course pack only had two small sign-in samples. So the main case uses Microsoft's public Sentinel Training Lab files, which include mail, sign-in, endpoint, firewall and cloud logs. Nineteen saved queries read those files at a fixed version, so anyone can run them again.

The investigation followed the evidence from the inbox to the cloud. Phishing first, then identity, then the endpoint, then the cloud. At each step the question was the same. Which user, computer or address appears again, and does the log prove it?

Stage one, phishing. Fourteen of forty six messages were flagged, and twelve were still delivered. All fourteen fail the sender checks. Five came from one address, ending in forty two. Three of those reached the user called mirage. The verdict is true positive, with high confidence.

Stage two, identity. On the tenth of February, at ten forty three, mirage signed in from that same address, through a proxy, with only a password. Within four minutes the session gave itself the super admin role, created an API token, and changed the sign-in factors of three people. True positive, high confidence. There were no failed sign-ins before it, so how the password was taken is unknown.

Stage three, the endpoint. On the computer win11a, Explorer started report.exe. That program added itself to start-up, and later named the same domain as the phishing mail. This is a true positive with high confidence on this computer, and medium confidence on seven others, because their records are short.

Here is the most important doubt. The first run of the file is recorded forty two hours before the first mail that carries it. So the mail is not proven to be the cause. The file hash does not help either. It is the hash of an empty file, so it should not be used as an indicator.

Stage four, the cloud. From the same address, the account signed in to AWS without a second factor. It created a hidden admin user, opened the network, read three sensitive files, and deleted the audit trail. An hour later the same steps were repeated in Google Cloud. True positive, high confidence.

What connects the stages is one address that appears in five kinds of log. The links from mail to identity, and from identity to cloud, are strong. The link from mail to the computer is only medium, because of the time problem.

Not everything was malicious. A deployment account terminated a server that morning. It always used one internal address and did only deployment work, so it is judged benign, with medium confidence, because there was no change record to confirm it.

The detection improvement is a rule that alerts when someone signs in from an address that sent flagged mail in the last seven days. On the lab data it gives three matches, and all three are true positives. The first comes one minute before the first admin change. A wider version, using the whole network range, also matched jane.smith, who was a false positive. The rule still misses one sign-in from a second address.

How was the AI checked? Every claim was compared with the raw rows, and seven were rejected or corrected. The first version of the story said the mail came before the infection. The logs did not support that. Two technique numbers were also out of date, and were replaced after checking MITRE's own data.

Three challenge questions. One. Could the sign-in be an employee travelling? No. The address had already sent phishing mail to that employee, and it took admin rights within a minute. A signed approval for a security test would change this verdict.

Two. Was company data stolen? Six files were opened, and that is certain. The computer also sent one hundred and eighty three megabytes to an outside server. But the content is encrypted, so theft is an inference with medium confidence. Three. What was not checked? Mail contents, DNS records, and anything that happened after the cloud logs were turned off.

Every containment step in the report is a recommendation for Tier 2. Nothing was carried out, and no attacker is named, because the evidence does not identify one. All files, queries and screenshots are in the repository. Thank you for watching.
