# 02 — Reconnaissance Recap

Before I jump into actually exploiting anything, I want to quickly recap where these targets came from. All of this was already found in my earlier [Network Scanning Using Nmap](https://github.com/priincebhagat/Network-Scanning-Using-Nmap) project — this project doesn't start from scratch, it picks up right where that one left off.

## What the Nmap scans already found

Running `nmap -sV` against Metasploitable 2 (`192.168.170.129`) showed two services that stood out as clearly dangerous:

| Port | Service | Version |
|---|---|---|
| 21/tcp | ftp | **vsftpd 2.3.4** |
| 6667/tcp | irc | **UnrealIRCd** |

Both of these came up again when I ran Nmap's vulnerability scripts (`--script vuln`), which actually confirmed and even exploited the vsftpd one directly:

```
21/tcp open ftp
| ftp-vsftpd-backdoor:
|   VULNERABLE:
|   vsFTPd version 2.3.4 backdoor
|     State: VULNERABLE (Exploitable)
|     IDs:  BID:48539  CVE:CVE-2011-2523
|     Exploit results:
|       Shell command: id
|       Results: uid=0(root) gid=0(root)

6667/tcp open  irc
|_irc-unrealircd-backdoor: Looks like trojaned version of unrealircd.
```

## Why I'm redoing this with Metasploit instead

Nmap's NSE scripts already proved both of these are exploitable — the vsftpd script even got root on its own. So why use Metasploit at all?

The difference is that Nmap's scripts are built to check and confirm a vulnerability, almost like a one-shot test. Metasploit is built for actually working with the access you get afterward — it gives you a proper interactive session, lets you background it, 
switch payloads, and do more once you're in, instead of just confirming the bug exists. This project is about learning that second half: going from "this is vulnerable" to "here's a shell I can actually use."

**Why this one:** This step is really just making sure I (and anyone reading this) remembers that the targets weren't randomly picked — they came directly out of real reconnaissance work from the previous project.

---

**Next:** [03 — Exploiting vsftpd 2.3.4](./03-exploiting-vsftpd.md)
