# 01 — Metasploit Basics

Before I started running exploits, I wanted to understand how Metasploit actually works, so the commands make sense instead of just being steps I copy.

## What Metasploit is

Metasploit is a tool used for penetration testing. It already has a huge collection of exploits built in for known vulnerabilities, so instead of writing an exploit from scratch, you can just search for the one you need and use it. Both of the vulnerabilities I'm targeting in this project (vsftpd and UnrealIRCd) already have ready-made exploits inside Metasploit.

## A few terms I had to understand first

**Module** — this is just what Metasploit calls each individual piece it has, like one exploit or one payload. There's a module for almost every well-known vulnerability.

**Exploit** — the actual code that takes advantage of a vulnerability. For example, the vsftpd exploit sends a specific malicious string during login that triggers the backdoor.

**Payload** — what you get once the exploit works. Usually this means a shell, so you can run commands on the target machine.

Metasploit keeps exploits and payloads as two separate things on purpose. That means the same exploit can sometimes be used with different payloads depending on what you want once you get in.

**msfconsole** — this is the main screen/interface you use to run everything in Metasploit. Pretty much this whole project happens inside this one console.

## The basic steps I'll be using for every exploit

1. `search <name>` — look up the module for the vulnerability
2. `use <module path>` — load it
3. `show options` — see what it needs set (usually at least the target's IP)
4. `set RHOSTS <target IP>` — set the target
5. `run` or `exploit` — actually launch it

**Session** — once an exploit works and gives me a shell, Metasploit keeps that connection open and calls it a session, so I can come back to it later if needed.

## Starting Metasploit

```bash
sudo msfconsole
```

Takes a minute to load the first time.

Once I understood this basic flow, the rest of the project is really just repeating these same 5 steps with a different module each time.

---

**Next:** [02 — Reconnaissance Recap](./02-recon-recap.md)
