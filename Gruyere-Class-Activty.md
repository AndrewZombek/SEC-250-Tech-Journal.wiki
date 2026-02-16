https://docs.google.com/document/d/18t0d1FmNRyYPM_mEMeQ757fEjOZ17cen8-k9Hs4F8X0/edit?usp=sharing
# Attack 1: Stored XSS
Payload used: <script>alert(1)</script>
Result: Alert box popped up.
OWASP Category: A03:2021 – Injection
Impact: Can run arbitrary JavaScript in a victim’s browser, disrupt use of the site, or perform malicious actions.
Fix: Sanitize and encode user input before storing or displaying it.
# Attack 2: Reflected XSS
Description: Victim is tricked into clicking a malicious link containing injected script.
OWASP Category: A03:2021 – Injection
Impact: Can execute attacker-controlled code in the victim’s browser, potentially leading to session theft or unwanted actions.
Fix: Properly escape reflected output, validate input, and avoid rendering raw user-controlled data.
# Attack 3: Elevated Privileges
Description: Adding is_admin=true in the URL grants admin access.
OWASP Category: A01:2021 – Broken Access Control
Impact: Unauthorized users can gain admin privileges and perform restricted actions.
Fix: Enforce authorization checks on the server for every privileged action.
# Attack 4: Quit the Server
Description: Adding /quitserver to the URL shuts down the server.
OWASP Category: A01:2021 – Broken Access Control
Impact: Attackers can shut down the server, causing loss of availability.
Fix: Restrict administrative endpoints so only authorized users can access them.
# Attack 5: DDoS
Description: Uploading a crafted file via path traversal enables resource exhaustion.
OWASP Category: A05:2021 – Security Misconfiguration or A01:2021 – Broken Access Control (depending on root cause)
Impact: Loss of availability due to server overload.
Fix: Prevent path traversal, validate file uploads, and restrict access to sensitive directories.
# Attack 7: Code Execution
Description: Uploading a file containing executable code results in code running on the server.
OWASP Category: A03:2021 – Injection
Impact: Full code execution, loss of availability, potential system compromise.
Fix: Block dangerous file types, validate uploads, and prevent execution of user-supplied files.


