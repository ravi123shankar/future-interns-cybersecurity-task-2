
# Task 2 – Phishing Email Detection & Awareness System

## Overview
This repository contains the work completed for Task 2 of the Future Interns Cyber Security Internship. Two educational phishing email samples were analyzed to identify phishing indicators, classify risk, and prepare awareness guidelines.

## Samples Analyzed

### 1. Fake Fax Notification
- Folder: `new-fax-message/example1`
- Claimed notification: A new fax is available.
- Main warning signs:
  - Unusual sender display name.
  - Unexpected fax notification.
  - Suspicious preview link.
  - Inconsistent branding across the email.
- Classification: **Phishing**

### 2. Fake Voice-Message Notification
- Folder: `voice-message/example1`
- Claimed notification: A new voice message is available.
- Main warning signs:
  - SPF authentication failure.
  - No DKIM signature.
  - DMARC authentication failure.
  - Unusual subject wording.
  - Hidden formatting characters in the message.
  - Unexpected attachment download instruction.
- Classification: **Phishing**

## Tools and Methodology
- Raw `.eml` file inspection.
- Email header analysis.
- HTML source inspection.
- Sender and recipient verification review.
- Inspection of embedded link destinations.
- Review of available SPF, DKIM, and DMARC results.

No embedded links were opened and no attachments were executed.

## Key Findings
Both samples use familiar business notifications to encourage recipients to interact with links or attachments. The second sample contains additional technical warning signs through its reported email authentication failures.

## Prevention Guidelines
- Verify unexpected emails through trusted communication channels.
- Check the complete sender email address.
- Inspect link destinations before interacting with them.
- Avoid opening unexpected attachments.
- Never share passwords or OTPs through email.
- Report suspicious emails to the IT or security team.

## Important Note
The analyzed emails are sanitized educational examples from the public repository below. Names and organizations have been changed for privacy. Placeholder domains and IP addresses are not treated as real-world threat infrastructure.

## References
- Sample source: https://github.com/autinerd/phishing-mail-examples
- Future Interns Task 2: https://futureinterns.com/cyber-security-task-2-2026/

## Report
See `Task_2_Phishing_Detection_Awareness_Report.pdf` for the complete analysis, risk classifications, and awareness guidelines.

