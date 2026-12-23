# From Scan to Shell

A hands-on project documenting how to go from the vulnerabilities found during reconnaissance to actually exploiting them with Metasploit — a direct continuation of my [Network Scanning Using Nmap](https://github.com/priincebhagat/Network-Scanning-Using-Nmap) project.

## Why this project

Scanning tells you *what might be* vulnerable. This project proves it — using the Metasploit Framework to actually trigger two real, well-known backdoors that my earlier Nmap scans identified on the same lab target: the vsftpd 2.3.4 backdoor and the UnrealIRCd trojaned backdoor.

## Lab setup

This project uses the exact same lab environment as the Nmap project — no new setup required.

- **Attacker machine:** Kali Linux — `192.168.170.128` (Metasploit Framework comes pre-installed)
- **Target machine:** Metasploitable 2 — `192.168.170.129`
- **Network:** VMware host-only network, `192.168.170.0/24`

| Machine | Role | IP |
|---|---|---|
| Kali Linux | Attacker | 192.168.170.128 |
| Metasploitable 2 | Target | 192.168.170.129 |

## Contents

1. [Metasploit Basics](./01-metasploit-basics.md)
2. [Reconnaissance Recap](./02-recon-recap.md)
3. [Exploiting vsftpd 2.3.4](./03-exploiting-vsftpd.md)
4. [Exploiting UnrealIRCd](./04-exploiting-unrealircd.md)
5. [Post-Exploitation Basics](./05-post-exploitation.md)
6. [Lessons Learned](./06-lessons-learned.md)

## How each section is documented

Every exploit in this repo follows the same format:

- **Command** — the exact syntax and what each step does
- **Output** — a screenshot or pasted terminal output from the lab
- **Interpretation** — what the result tells you and why it worked
- **Why this one** — context on the vulnerability and its real-world relevance

## Disclaimer

All exploits in this repository were performed against Metasploitable 2, a virtual machine deliberately built to be vulnerable for security training, running in an isolated personal lab with no internet-facing exposure. This project is for educational purposes only. Using these techniques against any system you don't own or have explicit authorization to test is illegal in most jurisdictions.

## Author

Prince Bhagat — B.Sc. IT student, building toward a career in cybersecurity (cloud security / penetration testing focus).
[LinkedIn](https://www.linkedin.com/in/priincebhagat) · [GitHub](https://github.com/priincebhagat)

---

**Next:** [01 — Metasploit Basics](./01-metasploit-basics.md)
