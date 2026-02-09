Lab: Access Control – Part 2
Andrew Zombek

# Purpose:
This lab focused on advanced firewall configuration and security log analysis. The goal was to simulate suspicious activity and correlate IIS and Windows Security logs to understand how attacks are detected and investigated.

# Firewall Configuration

Reviewed Windows Defender Firewall default settings and confirmed that all profiles (Domain, Private, Public) use a default deny inbound policy — traffic is blocked unless explicitly allowed. This follows a strong security posture.

Created custom inbound rules to:

Block Remote Desktop (TCP 3389)

Block a specific neighbor’s IP address entirely

Testing confirmed:

RDP connections were denied

Ping requests from the blocked IP failed

This demonstrated port-based and IP-based network access control.

# Log Correlation & Attack Simulation

Simulated user behavior including:

Successful web page access

Multiple failed RDP login attempts

Successful RDP login

Additional web access during session

Blocked web and RDP attempts after firewall rules were re-enabled

# Log Analysis

IIS Logs (C:\inetpub\logs\LogFiles\W3SVC1\)
Show HTTP activity including:

Client IP addresses

Requested resources

HTTP status codes (200, etc.)

Event Viewer – Security Logs
Filtered Event IDs:

4624 → Successful login

4625 → Failed login attempt

Event Viewer showed authentication activity (RDP logins), while IIS logs showed web access. Correlating both created a timeline of events similar to what a security analyst would build during an investigation.

# Key Takeaways

 - Firewalls use a default deny model for inbound traffic.
 - Port blocking and IP blocking are effective network-level controls.
 - IIS logs track web activity only.
 - Security Event logs track authentication attempts.
 - Multiple failed login attempts in a short period can indicate brute-force attacks.
 - Log correlation is critical for detecting and investigating suspicious behavior.