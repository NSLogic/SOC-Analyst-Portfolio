#Phishing Email Analysis - TryHackMe
**Date:** November 27, 2026
## Investigation Summary and Key Takeaways
- Inspected raw .eml files in plain text to analyse email headers, sender domain, and trace originating IP addresses via 'Recieved:' headers
- Using CyberChef extracted Base64-encoded MIME payloads from suspicious email attachments 
- Defanged live IP address ('x[.]x[.]x[.]x') to document Indicators Of Compromise (IOC) safely with accidental execution.
