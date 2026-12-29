# Challenge questions and answers

**1. Why is the sign-in not a benign positive, such as an employee travelling?**
The address had sent five flagged mails to the company, three of them delivered to the same employee. Within four minutes it granted itself admin rights and changed other people's MFA. Travel does not explain that. A signed approval for a security test covering this address would change the verdict.

**2. Did the phishing mail infect the computer?**
Not proven. The file name, user and domain match, so the link is Medium. But the first run of `report.exe` is recorded 42.4 hours before the first mail. An earlier mail, or proof that the endpoint clock was wrong, would raise it to High.

**3. Why not block the hash of `report.exe`?**
Because it is the SHA-256 of an empty file. An unrelated HTML attachment has the same hash. The block would hit harmless files and miss the real one.

**4. Why is deleting a server by `deploy-svc` not part of the attack?**
It came from the internal address that did all the other deployment work, and there is no contact with any suspect address. Confidence is Medium because there is no change record. Without one, the answer could still change.

**5. Was company data stolen?**
Six files were read in the cloud. That is certain. The 183 MB from win11a is certain as a transfer, but its content is encrypted, so theft is an inference with Medium confidence.

**6. Why does the rule match the exact address and not the network?**
The /24 version was tested. It added one match, jane.smith, and that was a false positive.

**7. What was not checked?**
Mail bodies, DNS records, activity after the cloud logs were turned off, and the owners of the deployment accounts. The other scenarios in Microsoft's lab folder were looked at only to confirm that they are unrelated.

**8. Who did it?**
Unknown, and the report names nobody. The log shows the location of an address, and the sign-in went through a proxy.
