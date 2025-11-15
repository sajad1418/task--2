Phishing Email Analysis Report

This repository contains the analysis of a suspected phishing email sample. The goal is to identify malicious indicators within email headers, content, and attachments to understand how phishing attacks are structured and how to detect them effectively.

📌 Email Analysis Summary

1. Sender Mismatch
"Acme Bank" <service@acme.bank.verify-accounts.com>

Display name appears legitimate, but the domain is suspicious and unrelated to Acme Bank.

2. Authentication Failures
spf=fail; dkim=none; dmarc=fail

All authentication checks failed, indicating spoofing or unauthorized sending servers.

3. Received Header Issues
Originating IP: 185.xxx.xxx.xxx (DigitalOcean VPS)

Not associated with Acme Bank’s legitimate infrastructure.

4. Suspicious Links Found

http://verify-acme.bank-login.xyz/confirm

http://bit.ly/2xyz → redirects to a fake login page

Both point to untrusted, spoofed domains.

5. Malicious Attachment
invoice.zip → contains invoice.exe

High-risk executable disguised as financial documentation.

6. Coercive Language
“URGENT: Verify within 24 hours else account will be CLOSED.”

Classic urgency tactic used in phishing.

7. Typographical Errors
recieve, authenitcation

Common in phishing emails and reduce legitimacy.

📌 Conclusion

High-confidence phishing attempt.
The email was quarantined and reported to Acme Bank’s security team and internal IT, then securely deleted.

📁 Contents
Header	Value
Analysis	Sender mismatch, auth failures, malicious URLs, harmful attachment, urgency tactics, spelling errors
Conclusion	High confidence phishing. Email quarantined, reported, and deleted
🔒 Purpose of This Repository

This repository is intended for educational and cybersecurity awareness.
It demonstrates how to:

Inspect email headers

Identify phishing indicators

Recognize authentication failures

Detect malicious URLs and attachments

Document and report phishing attempts

⚠️ Disclaimer

This sample is for training and research only.
Do not use this content for malicious purposes.
All domains and samples are fictional and non-functional.
