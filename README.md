# Task-15-

1) Vulnerability Assessment Workflow (End-to-End)
✅ Step 1: Define Scope

Before scanning, decide:

What IPs/subnets are in scope

What systems (Windows, Linux, Network devices)

What is out of scope (production DB, payment systems etc.)

Internal scan or external scan

📌 Output: Scope document

✅ Step 2: Asset Discovery

Find live hosts:

nmap -sn 192.168.1.0/24


Identify open ports/services:

nmap -sS -sV -O 192.168.1.10


📌 Output: Asset list + exposed services

✅ Step 3: Vulnerability Scanning

Tools:

Nessus

OpenVAS / Greenbone

Nmap NSE scripts

Nikto (web)

Example (Nmap vuln scripts):

nmap --script vuln 192.168.1.10


📌 Output: Vulnerability findings

✅ Step 4: Manual Verification (Important)

Scanners give false positives.

Manual validation includes:

Checking service versions

Confirming weak configs

Testing auth bypass

Checking default creds

Web tests (SQLi, XSS, SSRF)

📌 Output: Verified vulnerabilities

✅ Step 5: Risk Prioritization

Now comes the most important part:
Which vulnerabilities should be fixed first?

You do this using:

CVSS score

Exploitability

Asset importance

Business impact

Exposure (internet-facing or internal)

📌 Output: Risk matrix + priority list

✅ Step 6: Remediation Recommendations

For each finding:

Patch

Config hardening

Firewall rule

Disable service

Apply least privilege

Upgrade TLS

Add monitoring

📌 Output: Remediation plan

✅ Step 7: Re-test & Closure

After fixes:

Rescan

Verify vulnerability is gone

Mark status: Fixed / Mitigated / Accepted risk

📌 Output: Final report

2) Risk Prioritization (Real Industry Method)
🔥 Risk = Likelihood × Impact
Likelihood depends on:

Public exploit exists?

Attack complexity low?

Authentication required?

Internet-facing?

Easy to scan?

Impact depends on:

Confidentiality loss (data leak)

Integrity loss (data modification)

Availability loss (DoS)

Privilege escalation

Compliance risk

3) Priority Levels (Simple and Effective)
🚨 P1 – Critical (Fix Immediately)

Examples:

Remote Code Execution (RCE)

Unauthenticated SQL injection

Default admin credentials

Publicly exposed database (MongoDB, MySQL)

SMB vulnerabilities like EternalBlue

Critical CVSS 9.0+

⏱ Fix within: 24–72 hours

🔥 P2 – High (Fix Fast)

Examples:

Authenticated RCE

Privilege escalation

Weak SSH config

Outdated Apache/Nginx with known exploit

Weak TLS / SSL vulnerabilities

⏱ Fix within: 7 days

⚠️ P3 – Medium (Fix Scheduled)

Examples:

Missing security headers

Information disclosure

Weak password policy

Old software with no public exploit

⏱ Fix within: 30 days

ℹ️ P4 – Low (Monitor)

Examples:

Banner disclosure

Minor misconfigurations

Clickjacking without sensitive pages

⏱ Fix within: 60–90 days

4) CVSS Score Table (Quick)
CVSS Score	Severity
0.0–3.9	Low
4.0–6.9	Medium
7.0–8.9	High
9.0–10.0	Critical

⚠️ BUT: CVSS alone is not enough.

Example:

CVSS 7.5 on an internet-facing server = High

CVSS 9.0 inside a locked internal lab = maybe not urgent

5) Best Risk Prioritization Formula (Practical)

Use this scoring (very common in SOC / VA teams):

⭐ Risk Score = CVSS + Exposure + Asset Value + Exploitability

Where:

CVSS = 0–10

Exposure = 0–3

Asset value = 0–3

Exploitability = 0–3

Max = 19

6) Example Risk Prioritization (Real)
Example vulnerabilities:
Finding	CVSS	Exposure	Asset Value	Exploit	Final Priority
SSH password login enabled	7.4	3	3	3	P1
Apache outdated version	8.1	2	2	2	P2
Directory listing enabled	5.3	2	2	1	P3
Server leaks banner	3.7	2	1	0	P4
