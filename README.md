# Palo Alto Networks Command Injection Exploitation Investigation

## 1. Incident Overview
I received a critical alert for suspected exploitation of CVE-2024-3400. The alert was triggered by a POST request containing command-like strings in the session cookie and request body. My objective was to investigate the event, validate indicators of compromise, and determine whether the activity represented a successful compromise or an attempted exploit.

## 2. Tools & Technologies Used
- [**VirusTotal**](https://www.virustotal.com/gui/home/upload)
- [**Whois Lookup**](https://whois.domaintools.com)
- [**AbuseIPDB**](https://www.abuseipdb.com)

## 3. Reviewing the Alert
- **Alert type:** Palo Alto Networks PAN-OS Command Injection Vulnerability Exploitation (CVE-2024-3400)  
- **Severity:** Critical  
- **Event Time:** Apr 18, 2024, 03:09 AM  
- **Source IP:** 144.172.79.92  
- **Destination Hostname:** PA-Firewall-01  
- **Destination IP:** 172.16.17.139  
- **Device Action:** Allowed  

## 4. The Investigation
I triaged the alert from the SIEM and pulled the associated firewall and proxy logs. I retrieved the full HTTP POST that triggered the alert. I inspected the session cookie and request body. The cookie contained directory traversal sequences and command tokens. The payload contained `whoami` fragments consistent with command injection attempts.

I researched CVE-2024-3400 to confirm exploitation context. I verified that the vulnerability affects GlobalProtect functionality in specific PAN-OS versions and can allow unauthenticated arbitrary code execution when exploited.

I performed threat intelligence lookups on 144.172.79.92. I consulted VirusTotal and AbuseIPDB. Both sources flagged the IP as malicious. WHOIS/OSINT showed a connection to the domain `cloudzy.com` and geolocation listed the United States.

<img width="1337" height="675" alt="virus" src="https://github.com/user-attachments/assets/08f6e0ca-7a3c-42d0-8376-a00f8005aff1" />
<br>
<img width="1384" height="796" alt="abuse" src="https://github.com/user-attachments/assets/84535cff-fefc-46ba-9658-a85cc4b1a382" />
<br>
<img width="795" height="580" alt="whois" src="https://github.com/user-attachments/assets/79489d31-20b7-4632-bce7-70a0eb703e62" />

- **Initial IOCs / observed indicators:**  
  - Session cookie contained command injection patterns such as `../../` and `whoami`  
  - POST request payload included command-like content consistent with known exploitation techniques for CVE-2024-3400  
  - Source IP has malicious reputation from VirusTotal and AbuseIPDB  
  - Domain observed in intelligence: `cloudzy.com`  
  - Endpoint established a network connection to 144.172.79.92 on Apr 18 2024 15:09:42

I queried firewall connection logs for related activity. I located an endpoint connection to 144.172.79.92 on Apr 18 2024 at 15:09:42. I cross-checked endpoint telemetry for processes and persistence artifacts. I found no running processes indicative of post-exploitation activity. I did not locate new files or scheduled tasks tied to the indicator in the initial host checks.

<img width="1192" height="571" alt="processes" src="https://github.com/user-attachments/assets/feb3a3c2-4ec0-4011-9709-f1b3d137cd8d" />

Given the active network connection to a malicious IP and the clear command injection patterns in the request, I placed the affected system into containment to stop further outbound traffic and to preserve forensic evidence. I documented all artifacts and timestamps and captured relevant logs for follow-up analysis.

## 5. Findings Summary
- Source IP 144.172.79.92 attempted a POST request containing command injection patterns targeting the firewall.  
- The POST request included session cookie values with `../../` and `whoami` fragments consistent with command injection.  
- Threat intelligence (VirusTotal, AbuseIPDB) flagged 144.172.79.92 as malicious and associated it with `cloudzy.com`.  
- The firewall allowed the request.  
- An endpoint on the network established a connection to 144.172.79.92 on Apr 18 2024 at 15:09:42.  
- Host-level inspection found no signs of suspicious processes or persistence at the time of the check.  
- The endpoint was placed in containment to prevent further communication and to preserve artifacts.

**Analyst report and final outcome**  
This event represents an attempted exploitation of CVE-2024-3400 against the Palo Alto GlobalProtect feature. The request contained clear command injection indicators and the source IP has confirmed malicious reputation. The firewall permitted the request. An outbound connection between an internal endpoint and the malicious IP was observed later the same day. I found no evidence that the endpoint executed malicious processes or established persistence during initial host checks. Given the presence of exploit indicators and confirmed malicious infrastructure, I classified the activity as a confirmed malicious attempt with potential risk of successful exploitation. I contained the affected host and collected logs and artifacts for deeper forensic analysis. Recommended next steps are listed below.

---
<!-- To insert an image -->
<!-- ![Description](image-path.png) -->

<!-- To create a table -->
<!-- | Column 1 | Column 2 | Column 3 |
|----------|----------|----------|
| Value 1 | Value 2 | Value 3 | -->

<!-- To create a code block -->
<!-- ```bash
command or script here
``` -->

<!-- To create a link -->
<!-- [Link Text](https://example.com) -->
