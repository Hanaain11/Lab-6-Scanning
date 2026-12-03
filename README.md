LAB A: NMAP

A1. Target 1 – Localhost

HTTP Server Setup

A Python HTTP server was created on port 8000 using the following command:

python3 -m http.server 8000

Nmap Scanning Activities

The following Nmap commands were executed against localhost.

No.	Command	Result
1	nmap -p 8000 localhost	Port 8000/tcp open (http-alt)
2	nmap -sV -p 8000 localhost	HTTP SimpleHTTPServer 0.6 (Python 3.14.7)
3	nmap -v -p 8000 localhost	Same result with additional scanning progress
4	nmap -sT -p 8000 localhost	Same result using TCP connect scan

Differences Between Scanning Techniques

All scans successfully identified port 8000 as open.

* Basic scan: Identified the open port and service.
* Service detection (-sV): Provided service and version information.
* Verbose mode (-v): Displayed additional scanning progress.
* TCP connect scan (-sT): Performed a full TCP connection to identify open ports.

A1 Findings and Evidence

Screenshots A1–A4 show the Nmap scanning activities performed against localhost.

⸻

A2. Target 2 – scanme.nmap.org

Target IP Address: 45.33.32.156

Port Scanning Results

No.	Scan	Result
1	--top-ports 100	Port 22/tcp (SSH) open; 68 closed and 31 filtered
2	-p 1-1000	Port 22/tcp open; 999 filtered
3	-sV -p 22	OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.13
4	-A -p 22	SSH host keys, OS guesses and traceroute information

Interpretation and Analysis

The scan results identified OpenSSH 6.6.1, an older software version originally released in 2014.

The 1024-bit DSA key is considered weak by modern cryptographic standards.

The operating system guesses included AT&T BGW210, VirtualBox Slirp and QEMU. These results may be unreliable because Nmap could not identify both an open and a closed port.

The virtual machine was also operating behind NAT, which may affect operating system detection.

A2 Findings and Evidence

Screenshots A5–A8 show the port scanning, service detection and aggressive scanning results.

⸻

LAB B: METASPLOIT

B1. SYN Port Scanning

Scanning Module

auxiliary/scanner/portscan/syn

Configuration

Parameter	Value
RHOSTS	127.0.0.1
PORTS	8000
THREADS	20

Scanning Results

The SYN scan completed but did not report any open ports.

The scan was also attempted using the loopback interface (lo), but the result remained unchanged.

B1 Findings and Evidence

Screenshots B1–B2 show the SYN scanning module configuration and its results.

⸻

B2. TCP Port Scanning

Scanning Module

auxiliary/scanner/portscan/tcp

Configuration

Parameter	Value
RHOSTS	127.0.0.1
PORTS	8000
THREADS	20

Scanning Results

The TCP scanning module successfully identified port 8000 as open.

Result:

127.0.0.1:8000 - TCP OPEN

Comparison Between Nmap and Metasploit

The Metasploit TCP scanner produced the same result as Nmap by identifying port 8000 as open.

However, the Metasploit SYN scanner did not detect the open port. This difference may be related to raw packet handling on the loopback interface.

Therefore, scanning results should be verified using more than one tool.

B2 Findings and Evidence

Screenshots B3–B4 show the TCP scanning module configuration and its results.

⸻

LAB C: NETWORK SCANNING

C1. Q1 – Analysis of packet1.pcap

The packet capture contained 41 ICMP frames.

Frame 37 was different from the other packets due to the following characteristics:

* Packet size: 70 bytes instead of 98 bytes.
* ICMP ID: 0x0001 instead of 0x7a93.
* No matching ICMP request was identified.

Payload Extraction

The payload was extracted using hexadecimal conversion and Base64 decoding.

Command:

tshark -r packet1.pcap -Y "frame.number==37" -T fields -e data.data | xxd -r -p | base64 -d

Extracted Flag:

SUCTF2023{ai_is_cool}

⸻

C2. Q2 – Analysis of packet2.pcap

The packet capture contained 794 frames involving ICMP, TCP and FTP traffic.

TCP Traffic Analysis

The TCP communication on port 4444 was plaintext but did not contain the flag.

FTP Traffic Analysis

During the FTP session:

* The user logged in as anonymous.
* A file named global_thermonuclear_war.gamerules.txt was downloaded.
* The downloaded file was 29 bytes.

Following TCP Stream

Following TCP Stream 2 revealed the following URL:

https://tinyurl.com/yr5zprz4

The URL redirected to a Google Docs document containing a Pigpen-style cipher.

Extracted Flag: [PENDING DECODE]

⸻

C3. Q3 – Nmap Output Interpretation

1. Attacker Actions

Port	Service	Possible Attacker Actions
21	FTP	Anonymous login attempts, credential attacks and potential FTP exploits
22	SSH	Brute-force attacks and username enumeration
80	HTTP	Web application attacks
139/445	SMB	Share enumeration, null sessions and potential remote code execution

2. Likely Vulnerabilities

Service	Potential Vulnerability
vsftpd 2.3.4	Potential backdoor vulnerability (CVE-2011-2523)
OpenSSH 5.3p1	Outdated SSH version
Apache 2.2.8	End-of-life web server version
Windows 7 SMB	Potential EternalBlue vulnerability (MS17-010, CVE-2017-0144)

3. Highest Risk

Port 445 presents a significant security risk because EternalBlue can allow unauthenticated remote code execution and may spread between vulnerable systems.

The vsftpd backdoor vulnerability is another serious security concern.

4. Possible Attack Path

1. Perform network scanning.
2. Identify open ports and service versions.
3. Identify potential vulnerabilities.
4. Exploit a vulnerable service to obtain access.
5. Attempt privilege escalation.
6. Access credentials and potentially move laterally.

5. Recommended Remediation

* Update and patch vulnerable software.
* Replace unsupported Windows 7 systems.
* Disable SMBv1.
* Restrict ports 139 and 445 using firewall rules.
* Use SSH key authentication.
* Close unnecessary open ports.
* Implement network segmentation.

⸻

C4. Q4 – OS Fingerprinting Using TTL

The Time To Live (TTL) values were used to identify possible operating systems.

TTL Analysis

Image	TTL Value	Possible Operating System
Image 1	64	Linux/Unix
Image 2	255	Network device (Cisco)
Image 3	128	Windows

Interpretation

TTL values provide an indication of the possible operating system. However, they are not definitive because network devices and configurations can modify TTL values.

⸻

C5. Q5 – Nessus: Ghostcat Vulnerability

The Nessus report identified a potential Ghostcat vulnerability.

Vulnerability Details

Item	Finding
Port	8009 (To verify)
Protocol	AJP over TCP (To verify)
CVSS	9.8 Critical (To verify)
CVE	CVE-2020-1938
Public Exploit	Exploit-DB 48143
Metasploit Module	auxiliary/admin/http/tomcat_ghostcat

Vulnerability Explanation

Ghostcat is a vulnerability affecting Apache Tomcat’s AJP connector.

Under certain configurations, this vulnerability may allow an attacker to access sensitive files on the affected server.

Note: Final vulnerability details must be verified against the actual Nessus report.

⸻

CONCLUSION

This lab provided practical experience in network scanning, port scanning and network traffic analysis using Nmap, Metasploit, Wireshark and Nessus.

Different scanning techniques and tools can provide different levels of information and may sometimes produce different results. Therefore, findings should be verified using multiple tools.

The activities also demonstrated the security risks associated with outdated services, exposed ports and unencrypted communication protocols such as FTP and plaintext TCP.

Overall, the lab improved understanding of vulnerability identification, network reconnaissance and basic security analysis.
