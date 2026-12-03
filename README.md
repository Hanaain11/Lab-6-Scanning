## STUDENT INFORMATION

**Name:** Nur Ain Hana Binti Jamaludin  
**Class:** L01-B03
**Course:** Vulnerability Analysis IKB21403
**Lab:** Lab 6 – Scanning  

## LAB A: NMAP SCANNING

### A1. Introduction

Nmap (Network Mapper) is a network scanning tool used to discover hosts, open ports, services and operating systems on a network.

In this lab, Nmap was used to scan a local Python HTTP server and the target scanme.nmap.org. Different scanning options were used to identify open ports and gather service information.

### A2. Scanning the Localhost

Step 1: Start the Python HTTP Server

A local HTTP server was created using Python on port 8000.

Command:

python3 -m http.server 8000

Step 2: Basic Port Scan

The following command was used to check whether port 8000 was open.

Command:

nmap -p 8000 localhost

Result:

8000/tcp open http-alt

Explanation:

The scan identified port 8000 as open. This indicates that the Python HTTP server was running and accepting connections on the specified port.

Step 3: Service and Version Detection

The -sV option was used to identify the service and its version.

Command:

nmap -sV -p 8000 localhost

Result:

8000/tcp open http SimpleHTTPServer 0.6 (Python 3.14.7)

Explanation:

Nmap identified the service running on port 8000 as an HTTP service using Python SimpleHTTPServer 0.6.

Step 4: Verbose Scan

The -v option was used to display more information about the scanning process.

Command:

nmap -v -p 8000 localhost

Explanation:

Verbose mode displays additional information and progress during the scan. It helps users understand the scanning process and provides more details about the scan execution.

Step 5: TCP Connect Scan

The -sT option was used to perform a TCP connect scan.

Command:

nmap -sT -p 8000 localhost

Result:

8000/tcp open http-alt

Explanation:

The TCP connect scan successfully identified port 8000 as open. This scan completes a TCP connection with the target instead of using a SYN-only scanning method.

### A3. Comparison of Nmap Scan Options

| Scan Option | Purpose |
|---|---|
| `-sV` | Detects service and version information |
| `-v` | Displays detailed scanning progress |
| `-sT` | Performs a full TCP connection scan |

### A4. Scanning the Target: scanme.nmap.org

The second target used in this lab was:

Target: scanme.nmap.org
IP Address: 45.33.32.156

Step 1: Scan the Top 100 Ports

Command:

nmap --top-ports 100 scanme.nmap.org

Result:

* Port 22/tcp was found open (SSH).
* 68 ports were closed.
* 31 ports were filtered.

Explanation:

The scan checked the 100 most commonly used ports. Port 22 was identified as open, indicating that an SSH service was available.

Step 2: Scan Ports 1–1000

Command:

nmap -p 1-1000 scanme.nmap.org

Result:

* Port 22/tcp was found open (SSH).
* 999 ports were filtered.

Explanation:

This scan checked ports from 1 to 1000. Only port 22 was identified as open, while the remaining ports were filtered.

Step 3: Service Version Detection on Port 22

Command:

nmap -sV -p 22 scanme.nmap.org

Result:

22/tcp open ssh OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.13

Explanation:

Nmap identified the SSH service as OpenSSH 6.6.1p1 running on Ubuntu. Version detection provides useful information for identifying potentially outdated services.

Step 4: Aggressive Scan

Command:

nmap -A -p 22 scanme.nmap.org

Results and Observations:

* SSH host key information was detected.
* DSA 1024-bit, RSA 2048-bit, ECDSA and ED25519 host keys were identified.
* Nmap provided operating system guesses.
* Traceroute information was displayed.

Explanation:

The aggressive scan combines several Nmap features, including service detection, operating system detection, script scanning and traceroute.

The operating system guesses included AT&T BGW210, VirtualBox Slirp and QEMU. These guesses may not be reliable because Nmap could not identify both an open and a closed port for accurate operating system detection. The target’s network environment may also affect the results.

The detected OpenSSH version is relatively old. The DSA 1024-bit host key is also weaker than modern recommended key sizes.

### A5. Conclusion for Lab A

Nmap successfully identified open ports and services on both localhost and scanme.nmap.org. Different scan options provided different levels of information. Service detection helped identify software versions, while aggressive scanning provided additional details about the target. These findings demonstrate how Nmap can be used during the initial stage of vulnerability assessment.

## LAB B: METASPLOIT PORT SCANNING

### B1. Introduction

Metasploit Framework is a penetration testing platform that provides modules for security testing. In this lab, two Metasploit port scanning modules were used to scan the local machine on port 8000:

1. SYN port scanner
2. TCP port scanner

The target configuration was:

RHOSTS: 127.0.0.1
PORTS: 8000
THREADS: 20

### B2. SYN Port Scan

The SYN scanner module was selected:

auxiliary/scanner/portscan/syn

Configuration:

RHOSTS 127.0.0.1
PORTS 8000
THREADS 20

Result:

The scan completed but did not report port 8000 as open.

The scan was also attempted using the loopback interface (lo), but the result remained unchanged.

Explanation:

The SYN scanner uses TCP SYN packets to check whether ports are open. However, the scan did not successfully report the open port in this environment. One possible reason is how raw packets are handled on the loopback interface.

### B3. TCP Port Scan

The TCP scanner module was selected:

auxiliary/scanner/portscan/tcp

Configuration:

RHOSTS 127.0.0.1
PORTS 8000
THREADS 20

Result:

127.0.0.1:8000 - TCP OPEN

Explanation:

The TCP scanner successfully identified port 8000 as open. This confirmed that the Python HTTP server was listening on the specified port.

### B4. Comparison Between SYN and TCP Scanning

| Feature | SYN Scanner | TCP Scanner |
|---|---|---|
| Module | `auxiliary/scanner/portscan/syn` | `auxiliary/scanner/portscan/tcp` |
| Scanning method | Sends TCP SYN packets | Completes a full TCP connection |
| Result in this lab | Did not report the open port | `127.0.0.1:8000 - TCP OPEN` |
| Observation | Raw packet capture is unreliable on loopback | Works through the normal network stack |

### B5. Conclusion for Lab B

The Metasploit TCP scanner successfully detected port 8000 as open, while the SYN scanner did not report the open port. Different scanning techniques may produce different results depending on the network environment and packet handling. Using more than one scanning method can help verify findings.

## LAB C: NETWORK SCANNING ANALYSIS

### C1. Question 1 – Analysis of packet1.pcap

The file packet1.pcap was analysed using packet analysis tools.

Observations:

* A total of 41 ICMP frames were identified.
* Frame 37 contained 70 bytes, while the compared ICMP packet contained 98 bytes.
* Frame 37 had ICMP ID 0x0001, while the other packet had ICMP ID 0x7a93.
* No matching ICMP request was identified for frame 37.

The following command was used to extract and decode the data from frame 37:

tshark -r packet1.pcap -Y "frame.number==37" -T fields -e data.data | xxd -r -p | base64 -d

Decoded Flag:

SUCTF2023{ai_is_cool}

Explanation:

The packet data was extracted from frame 37 and decoded from hexadecimal and Base64 format to reveal the flag.

### C2. Question 2 – Analysis of packet2.pcap

The file packet2.pcap was analysed to identify relevant network traffic and hidden information.

Observations:

* A total of 794 frames were identified.
* The capture contained ICMP, TCP and FTP traffic.
* TCP port 4444 contained plaintext data, but no flag was found directly in that traffic.
* An anonymous FTP login was identified.
* A file named global_thermonuclear_war.gamerules.txt was downloaded. The file contained 29 bytes.
* TCP Stream 2 contained the URL:

https://tinyurl.com/yr5zprz4

The URL redirected to a Google Docs document containing a Pigpen cipher.

Explanation:

The packet capture was examined to identify communication patterns, FTP activity and potentially hidden information. Following the URL led to a document containing an encoded message using the Pigpen cipher. After decoding the cipher, the flag was obtained.

Decoded Flag:

EXMACHINAAVA

The decoded flag reads as “EX MACHINA AVA”, referring to Ava, the AI character from the film Ex Machina.

### C3. Question 3 – Nmap Scan Interpretation

The Nmap scan results were analysed to identify services, possible vulnerabilities and security risks.

Identified Open Ports and Potential Risks

| Port | Service | Possible Attacker Actions |
|---|---|---|
| 21 | FTP | Anonymous login attempts, credential attacks, service exploits |
| 22 | SSH | Brute-force attacks, username enumeration |
| 80 | HTTP | Web application attacks, exploits for outdated server |
| 139/445 | SMB | Share enumeration, null sessions, remote code execution |

Potential Vulnerabilities

1. FTP – vsftpd 2.3.4

The vsftpd 2.3.4 version is associated with a known backdoor vulnerability, CVE-2011-2523. If the vulnerable version is present and exploitable, an attacker may gain unauthorised access.

2. SSH – OpenSSH 5.3p1

An outdated SSH version may contain known security weaknesses. Attackers may attempt brute-force attacks or exploit vulnerabilities affecting the installed version.

3. HTTP – Apache 2.2.8

Apache 2.2.8 is an outdated version. Older web server software may contain vulnerabilities that could be exploited by attackers.

4. SMB – Windows 7

SMB services on ports 139 and 445 may expose the system to file-sharing attacks and remote exploitation. Windows 7 systems may be at risk from vulnerabilities such as EternalBlue (MS17-010 / CVE-2017-0144), depending on the installed patches and configuration.

Highest Risk

Port 445 (SMB) was considered a high-risk service because of the potential impact of SMB vulnerabilities, including EternalBlue, if the target is vulnerable.

The vsftpd backdoor vulnerability is also serious if the affected version is present.

Possible Attack Path

1. Scan the target to identify open ports.
2. Identify the services and their versions.
3. Research known vulnerabilities affecting those services.
4. Attempt exploitation if the target is confirmed vulnerable.
5. Attempt privilege escalation where applicable.
6. Assess possible credential exposure and lateral movement.

Recommended Mitigation

* Update vulnerable and outdated software.
* Replace unsupported operating systems such as Windows 7.
* Disable SMBv1 where it is not required.
* Restrict access to ports 139 and 445 using firewall rules.
* Use SSH key-based authentication.
* Disable unnecessary services and close unused ports.
* Apply network segmentation to limit unauthorised access.

Conclusion:

The Nmap results showed that exposed services can introduce different security risks. Identifying open ports and service versions is an important first step in vulnerability assessment. Systems should be patched and unnecessary services should be disabled to reduce the attack surface.

### C4. Question 4 – TTL Analysis

The Time To Live (TTL) value was examined to identify possible operating system types.

Image 1

Observed TTL: 64

Possible Operating System: Linux/Unix

Explanation:

A TTL value of 64 is commonly associated with Linux and Unix-based operating systems.

Image 2

Observed TTL: 255

Possible Device: Network device, such as Cisco equipment

Explanation:

A TTL value of 255 is commonly associated with certain network devices, including Cisco devices.

Image 3

Observed TTL: 128

Possible Operating System: Windows

Explanation:

A TTL value of 128 is commonly associated with Windows operating systems.

TTL Summary

| Image | TTL Value | Possible System |
|---|---|---|
| Image 1 | 64 | Linux/Unix |
| Image 2 | 255 | Network device (Cisco) |
| Image 3 | 128 | Windows |

Conclusion:

TTL values can provide clues about the operating system or device type. However, TTL identification is not always accurate because network devices, routing and system configurations can change the observed TTL value.

### C5. Question 5 – Nessus Vulnerability Analysis: Ghostcat

The Nessus scan report Network_Scan.nessus was analysed to identify vulnerabilities affecting the target system.

Vulnerability Details

| Item | Details |
|---|---|
| Vulnerability | Apache Tomcat AJP Connector Request Injection (Ghostcat) |
| Plugin ID | 134862 |
| Host | 192.168.232.139 |
| Port | 8009 |
| Protocol | TCP, AJP (ajp13) |
| CVE | CVE-2020-1938 (also listed: CVE-2020-1745) |
| CVSS v3 base score | 9.8 (Critical) |
| CVSS v2 base score | 7.5 (High) |
| Exploit available | Yes (PoC maturity, exploited by Nessus) |
| Public exploit | Exploit-DB 48143 |
| Metasploit module | `auxiliary/admin/http/tomcat_ghostcat` |
| Fix | Upgrade Tomcat to 7.0.100, 8.5.51, 9.0.31 or later; require AJP authorization |

Vulnerability Description

Ghostcat is a vulnerability affecting the Apache Tomcat AJP Connector.

The vulnerability allows a remote unauthenticated attacker to access files within a web application through the AJP connector. If the web application allows file uploads, an attacker may potentially upload malicious JSP code and achieve remote code execution.

The affected service was identified on TCP port 8009.

CVSS v3 Vector

AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H

The CVSS v3 score of 9.8 indicates a critical vulnerability because it can be exploited remotely without authentication and may affect confidentiality, integrity and availability.

Exploit Availability

The Nessus report indicated:

* Exploit available: True
* Exploit code maturity: Proof of Concept (PoC)
* Exploited by Nessus: True

Related public references included:

* Exploit-DB: 48143
* Metasploit module: auxiliary/admin/http/tomcat_ghostcat

Recommended Remediation

1. Upgrade Apache Tomcat to a fixed version:
    * Tomcat 7.0.100 or later
    * Tomcat 8.5.51 or later
    * Tomcat 9.0.31 or later
2. Disable the AJP connector if it is not required.
3. If AJP is required, configure the connector to require appropriate authorisation and restrict access.
4. Restrict access to TCP port 8009 using firewall rules.
5. Perform another vulnerability scan after applying the remediation.

## Conclusion:

The Nessus report identified the Ghostcat vulnerability on port 8009 with a CVSS v3 score of 9.8 (Critical). The vulnerability could allow unauthenticated remote attackers to read sensitive files and potentially achieve remote code execution under certain conditions. Upgrading Apache Tomcat and securing or disabling the AJP connector are recommended to reduce the risk.

## OVERALL CONCLUSION

This lab provided practical experience in network scanning and vulnerability analysis using Nmap, Metasploit, packet capture analysis and Nessus.

In Lab A, Nmap was used to identify open ports, services and version information on localhost and scanme.nmap.org.

In Lab B, Metasploit SYN and TCP scanners were used to compare different port scanning techniques. The TCP scanner successfully detected port 8000 as open.

In Lab C, packet capture files were analysed to identify hidden information, network traffic and possible security issues. Nmap results were interpreted to identify exposed services and potential vulnerabilities. TTL values were also used to estimate possible operating system types. Finally, Nessus identified the critical Ghostcat vulnerability affecting the Apache Tomcat AJP Connector.

Overall, the lab demonstrated the importance of identifying exposed services, analysing network traffic, detecting vulnerabilities and applying appropriate security measures to improve system security.
