# 06 — Lessons Learned

This wraps up the project. A few things I took away from building this, beyond just the technical steps.

## This project only exists because of the last one

Nothing in this project came from guessing or picking random targets. Both vulnerabilities I went after (vsftpd 2.3.4 and UnrealIRCd) came directly out of my earlier [Network Scanning Using Nmap](https://github.com/priincebhagat/Network-Scanning-Using-Nmap) project. That's really the main point of putting these two repos together: scanning tells you where to look, and this project is what happens after that — actually testing whether what you found is real.

## A confirmed vulnerability doesn't always mean an easy exploit

The vsftpd exploit worked exactly as expected and got me full root access. The UnrealIRCd one didn't, even though it kept confirming the target was vulnerable every single time. I tried different payloads, different ports, a full reboot, and even a completely manual approach with netcat, and none of them got me a working shell.

At first this felt like I was doing something wrong, but after ruling out the obvious causes one by one, I think it's genuinely just an unreliable module against this specific environment. This was actually a useful thing to run into — it's easy to assume "vulnerable" and "exploitable right now with this one command" are the same thing, and they're not always.

## A few technical things I understood better by actually doing this

- **Exploit vs. payload** made a lot more sense once I had to actually swap payloads a few times trying to get the UnrealIRCd one working. They really are two separate, swappable pieces.
- **Reverse connections** (where the target connects back to you, rather than you connecting into it) require the attacker's machine and port to be reachable — I had to set `LHOST` correctly every time, and it mattered.
- Some of these old backdoors are genuinely fragile — the vsftpd one needed a clean service restart to trigger a second time, which isn't something I expected going in.

## What I'd do differently next time

If I were doing this again, I'd try to understand exactly why the UnrealIRCd module failed at a deeper level (maybe by reading the actual module's source code, or capturing the traffic with Wireshark the same way I did in the Nmap project) rather than just trying different settings until something worked. That's probably a good next step if I ever come back to this project.

## Final thought

Going from "Nmap says this port is running a backdoored FTP server" to "I have a root shell on this machine" is a genuinely different feeling than just reading about vulnerabilities. Even the exploit that didn't fully work taught me something — that real penetration testing involves a lot of troubleshooting, not just running the right command once and getting a clean result every time.
