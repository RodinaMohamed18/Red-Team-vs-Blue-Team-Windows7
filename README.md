Red Team vs. Blue Team

Windows 7 Attack & Defense Simulation

Project Description

This project demonstrates a full Red Team vs. Blue Team cybersecurity simulation performed in a controlled lab environment.
The goal is to simulate a real-world attack on a legacy Windows 7 system, analyze the attack from a defensive perspective, apply mitigation techniques, and validate that the attack path is successfully blocked.

⚠️ Disclaimer:
This project was conducted strictly for educational purposes in an isolated lab environment.

⸻

Lab Environment

Role	Operating System
Attacker (Red Team)	Linux
Target (Blue Team)	Windows 7
Network Type	Internal / Host-only


⸻

Red Team Methodology

Phase 1: Reconnaissance & Vulnerability Assessment

The Red Team performed network and service enumeration to identify exposed services and potential vulnerabilities.

Tools Used:
	•	Nmap

Actions:
	•	OS fingerprinting
	•	Port scanning
	•	SMB service identification
	•	Vulnerability scanning for MS17-010

Result:
	•	SMB service (Port 445) was exposed
	•	Target confirmed vulnerable to MS17-010 (EternalBlue)

⸻

Phase 2: Initial Exploitation

The confirmed vulnerability was exploited using the Metasploit Framework.

Exploit Used:
	•	MS17-010 (EternalBlue)

Result:
	•	Successful exploitation
	•	Meterpreter session established on the target system

⸻

Phase 3: Post-Exploitation & Privilege Verification

After gaining access, the attacker verified system control and privileges.

Activities:
	•	System information enumeration
	•	User and privilege verification
	•	Network configuration inspection

Result:
	•	Administrator / SYSTEM-level access confirmed

⸻

Phase 4: Credential Access

Credential material was extracted from memory to demonstrate the impact of post-exploitation.

Technique:
	•	In-memory credential dumping

⸻

Phase 5: Persistence

A service-based persistence mechanism was deployed to maintain access after reboot.

Persistence Method:
	•	Windows service persistence

Validation:
	•	System reboot performed
	•	Reverse connection successfully re-established

⸻

Phase 6: Re-Attack Attempt

After defensive measures were applied by the Blue Team, the Red Team attempted to reuse the same attack vector.

Result:
	•	Exploitation attempt failed
	•	Attack path successfully blocked

⸻

Blue Team Methodology

Phase 1: Detection

The Blue Team monitored system activity to identify signs of compromise.

Indicators Observed:
	•	Suspicious SMB activity
	•	Unexpected processes
	•	Network connections to the attacker machine

⸻

Phase 2: Incident Investigation

The incident was analyzed to determine:
	•	Initial attack vector
	•	Exploited vulnerability
	•	Tools and payloads used
	•	Attacker source IP

Evidence Sources:
	•	Windows Event Viewer
	•	Network activity logs
	•	System changes

⸻

Phase 3: Blocking & Hardening

Security controls were applied to mitigate the attack.

Defensive Actions:
	•	Blocking SMB attack traffic via firewall rules
	•	Disabling vulnerable services
	•	System hardening

⸻

Phase 4: Validation

The system was re-tested to ensure the same exploit could no longer succeed.

Result:
	•	Exploit attempt unsuccessful
	•	System confirmed hardened against the demonstrated attack path

⸻

Learning Outcomes
	•	Understanding real-world attack lifecycles
	•	Hands-on experience with Red Team tools and techniques
	•	Practical Blue Team detection and incident response
	•	Importance of system hardening and validation

⸻

Demo Video

A short demonstration video of the attack and defense flow is available on LinkedIn.
The full recorded walkthrough is available for academic purposes upon request.

⸻
	•	أو أعملها PDF Report
	•	أو أظبطها حسب Rubric الجامعة

قولي وأنا أجهزها فورًا.
