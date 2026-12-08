Task 2 – Phishing Email Detection & Awareness System
Overview
This repository contains the report and analysis for Task 2 of the Future Interns Cyber Security Internship. Two sanitized educational email samples were reviewed to identify phishing indicators, classify risk, and develop user-awareness guidance.
Files
- Task_2_Phishing_Detection_Awareness_Report.pdf – complete report containing sample analysis, indicators, classifications, prevention guidance, and employee Do’s and Don’ts.
- README.md – project overview and analysis methodology.
Samples Analyzed
1. Fake fax notification (new-fax-message/example1) – suspicious fax/document notification containing a preview link, unusual sender display name, and inconsistent branding.
2. Fake voice-message notification (voice-message/example1) – unexpected voicemail notification asking the recipient to download an attachment; supplied headers report SPF failure, no DKIM signature, and DMARC failure.
Both samples were classified as Phishing for this educational assessment.
Tools and Methodology
- Inspected the supplied raw .eml headers and message bodies as text.
- Reviewed sender/recipient fields, subject lines, wording, link destinations, attachment-related instructions, branding, and available email-authentication results.
- Inspected the HTML source to identify the embedded link destination.
- Did not open any embedded links or execute attachments.
Important Limitations
The source repository states that names of people and organizations are changed for privacy. The examples use placeholder domains such as target.example.com and attacker.example.com, and the second sample includes the documentation IP 192.0.2.1. These values are not treated as real-world infrastructure. The samples are educational examples, not live threat intelligence. The report does not claim to have independently collected these emails.
Key Awareness Lessons
- Verify unexpected messages through a known, trusted channel.
- Inspect sender addresses and link destinations without clicking.
- Do not open unexpected attachments.
- Never provide passwords, OTPs, or confidential information in response to unsolicited email.
- Report suspicious emails to the organization's IT/security team.
References
- Sample source: https://github.com/autinerd/phishing-mail-examples
- Task instructions: https://futureinterns.com/cyber-security-task-2-2026/
