SEC 250 — Firewall Lab
Author: Andrew Zombek  ·  Course: SEC 250  ·  Completed
Contents
1. Overview
2. Tools used
3. Part 1 — Preparation
4. Part 2 — Nmap & firewall rules
5. Part 3 — Firewall logging
6. Part 4 — Blocking HTTP (Blocky)
6.1 Creating the rule
6.2 Switching IIS to port 8888
6.3 Troubleshooting
7. Key concepts
8. Deliverables summary
1. Overview
This lab covers configuring and testing Windows Defender Firewall using both the GUI and PowerShell. Tasks include running services, scanning for open ports with nmap, creating and analyzing firewall rules, enabling firewall logging to capture allowed and blocked traffic, and testing connectivity from a Kali Linux VM.

Environment: Windows VM (IIS web server) + Kali Linux VM on the same virtual network.

2. Tools used
nmap / ncat
Port scanning & listening
Windows Defender Firewall
Rule creation & logging
Microsoft IIS
Web server on Windows
curl
HTTP connectivity testing from Kali
PowerShell
Firewall config & log reading
traceroute / nc
Network path verification
3. Part 1 — Preparation
Renamed the Windows VM hostname to Win01-Andrew via System > Rename this PC, then rebooted. Verified the new hostname by running whoami in PowerShell.

Deliverable 1: Screenshot of whoami output showing the renamed hostname.
4. Part 2 — Nmap & firewall rules
Installed nmap (with ncat) on the Windows VM, placing it in the Downloads folder. Started ncat on port 8082:

ncat -l 8082 -k -v
When prompted, allowed both private and public access — this caused Windows Defender to automatically create two inbound Allow rules for ncat.

Deliverable 2: Screenshots of both newly created ncat inbound rules in Windows Defender Firewall Advanced Security.
Pinged the Windows VM from Kali. Required enabling the ICMPv4 Echo Request inbound rule in Windows Defender Firewall, since ICMP is blocked by default.

Deliverable 3: Screenshot of successful ping from Kali to Windows, with explanation of the ICMPv4 rule change.
5. Part 3 — Firewall logging
Enabled logging for dropped packets and successful connections across all three profiles (Domain, Private, Public) using PowerShell:

Set-NetFirewallProfile -Profile Domain,Private,Public \
  -LogBlocked True -LogAllowed True \
  -LogFileName "C:\Windows\System32\LogFiles\Firewall\pfirewall.log"
Verified with:

Get-NetFirewallProfile | Select-Object Name, LogBlocked, LogAllowed, LogFileName
Deliverable 4: Screenshot confirming logging is enabled across all three profiles.
Generated traffic from Kali (3 pings + nmap scan on ports 80/443), then read the last 40 lines of the firewall log:

Get-Content C:\Windows\System32\LogFiles\Firewall\pfirewall.log | Select-Object -Last 40
Deliverable 5: Annotated screenshot of log — pings highlighted in one color, nmap entries in another.
Deliverable 6 — Dropped connections analysis
The log showed DROP entries from the Kali IP on ports probed by nmap that had no matching Allow rule. Windows Firewall uses a default-deny model — any inbound connection without an explicit Allow rule is silently dropped. The ncat rules only covered specific ports; all other ports probed by nmap were dropped. ICMP was also dropped until the ICMPv4 Echo Request rule was added in Part 2.

6. Part 4 — Blocking HTTP (Blocky)
6.1 Creating the rule
Created a new inbound rule in Windows Defender Firewall with Advanced Security:

Name: Blocky
Description: Andrew Zombek
Protocol: TCP, Local port: 80
Action: Block the connection
Profiles: Domain, Private, Public
Deliverable 8: Screenshot of the Blocky rule properties.
Tested from Kali — the connection was blocked as expected:

curl http://<WindowsIP>
Deliverable 9: Log entry showing the DROP for the blocked HTTP connection.
6.2 Switching IIS to port 8888
Changed the IIS Default Web Site binding from port 80 to port 8888 via IIS Manager > Sites > Default Web Site > Edit Bindings. Verified IIS was listening:

netstat -ano | findstr :8888
6.3 Troubleshooting
Port 8888 was not reachable from Kali initially because Windows Firewall had no inbound Allow rule for it. The default-deny policy blocked the traffic even though IIS was listening.
Fix: Created a new inbound Allow rule for TCP port 8888 (all three profiles). After adding the rule, curl http://<WindowsIP>:8888 connected successfully.

Deliverable 10: Explanation of why port 8888 was blocked and the rule change that fixed it.
Deliverable 11: Firewall log entry showing the successful ALLOW connection on port 8888.
7. Key concepts
Default-deny: Windows Firewall blocks all inbound traffic that doesn't match an explicit Allow rule.
DROP vs REJECT: A dropped packet is sile
