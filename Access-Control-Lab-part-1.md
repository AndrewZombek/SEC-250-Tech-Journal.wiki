Lab: Access Control – Part 1
Andrew Zombek

Purpose:
The purpose of this lab was to configure and test multiple layers of access control (network, file, and remote access) to understand how each layer contributes to overall system security.

# Task 1 — Install and Configure IIS

Steps:

Enabled Internet Information Services (IIS) via Windows Features.

Verified successful installation by navigating to http://localhost.

Created a simple HTML page (web1.html).

Placed the file in the default web directory:
C:\inetpub\wwwroot

Adjusted folder permissions if needed so the webpage would serve.

Verified local access to the new page:
http://localhost/web1.html

Tested remote access from another machine using the host’s IP address.

Result:
Custom webpage was accessible remotely.

# Task 2 — Configure Firewall Rules

Objective: Restrict HTTP/HTTPS access via Windows Defender Firewall

Steps:

Opened Windows Defender Firewall with Advanced Security.

Disabled the built-in rule for:
World Wide Web Services (HTTP Traffic-IN)

Created a new inbound rule to block:
Port 80 
Port 443 

Tested access to the webpage (it should be blocked).

Removed the custom block rule and re-enabled the built-in rule to restore access.

Result:
Blocking inbound HTTP/HTTPS traffic prevented access to the hosted webpage.

# Task 3 — File-Level NTFS Permissions
Objective: Test how NTFS permissions work across multiple users.
Steps:

Created three users:
Self
Neighbor1
Neighbor2

Created folder:
C:\CyberTest

Created file:
SuperSecretPasswordList.txt

Assigned NTFS permissions:
Neighbor1: Read only
Neighbor2: Read & Write

Enabled Remote Desktop on the VM.
Added users to the Remote Desktop access list.
Logged in remotely as each neighbor to test permissions.

Result:
Neighbor1 could only view the file.
Neighbor2 was able to edit the file.

# Key Concepts Demonstrated
- Defense in Depth
- Network Access Control (Firewall)
- NTFS Permissions
- Remote Desktop Access
- Role-based Access Control