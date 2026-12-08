<div align="center">

<img src="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&weight=600&size=22&duration=2800&pause=900&color=B4232C&center=true&vCenter=true&width=600&lines=Web+%26+API+Penetration+Tester;CPENT+Certified+%C2%B7+EC-Council;1st+place+%C2%B7+SHINGEKI+CTF+2026;51+public+writeups,+dead+ends+included" alt="Web & API Penetration Tester, CPENT certified" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/cyber-farhan-hussain/)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-212C42?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/farhan.hussain)
[![Portfolio](https://img.shields.io/badge/Portfolio-0D1117?style=for-the-badge&logo=githubpages&logoColor=white)](https://thecyberfarhan.github.io)
![Discord](https://img.shields.io/badge/Discord-farhan__31384-5865F2?style=for-the-badge&logo=discord&logoColor=white)
[![Email](https://img.shields.io/badge/Email-B4232C?style=for-the-badge&logo=gmail&logoColor=white)](mailto:farhan736hussain@gmail.com)

</div>

```text
farhan@pentest:~$ whoami
Farhan Hussain. Web & API penetration tester, CPENT certified (EC-Council). Based in Pakistan.

farhan@pentest:~$ cat scope.txt
in scope:      web apps, APIs, Active Directory labs, anything with a signed scope
out of scope:  your production database, at 3 AM, "just to check"

farhan@pentest:~$ sudo make coffee
[sudo] password for farhan:
farhan is not in the sudoers file. This incident will be reported.
```

### About

- I find, exploit and report vulnerabilities in web apps and APIs, then write them up so the people fixing them can act on it.
- CPENT certified (EC-Council, 2026). TryHackMe top 3% globally, 100+ hands-on labs across TryHackMe, Hack The Box and PortSwigger.
- 51 public writeups, each with the recon, the exploit, the dead ends and the fix.
- 1st place at SHINGEKI CTF 2026 with my team.
- I build small Python tools for the repetitive parts of testing, and send fixes upstream when I find bugs in other people's tools.
- I run open LLMs on my own RX 6800 (llama.cpp built from source with ROCm) and test them for tool calling and real security tasks. Notes in the [AI workbench](https://thecyberfarhan.github.io/ai/).

Off the clock I'm still breaking things, just without a client waiting on the report.

### How I test

```text
scope ──▶ recon ──▶ exploit ──▶ escalate ──▶ report ──▶ retest
```

The same six steps on every lab. The report gets as much attention as the exploit, and a finding is only closed once the retest proves the way in is gone.

### Currently

- **Learning:** deeper web and API testing (authentication and access-control flaws), Active Directory labs
- **Building:** tools that turn "I think this is vulnerable" into evidence, like [idorproof](https://github.com/thecyberfarhan/idorproof)
- **Open to:** penetration testing roles, remote or on-site in Pakistan, open to relocation

### Skills

**Web & API**
![Burp Suite](https://img.shields.io/badge/-Burp%20Suite-FF6633?style=flat-square&logoColor=white)
![OWASP ZAP](https://img.shields.io/badge/-OWASP%20ZAP-333333?style=flat-square)
![SQLMap](https://img.shields.io/badge/-SQLMap-2E2E2E?style=flat-square)
![OWASP Top 10](https://img.shields.io/badge/-OWASP%20Top%2010-000000?style=flat-square)

**Recon & Enumeration**
![Nmap](https://img.shields.io/badge/-Nmap-4682B4?style=flat-square)
![Nessus](https://img.shields.io/badge/-Nessus-00BCEB?style=flat-square)
![Wireshark](https://img.shields.io/badge/-Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)
![Shodan](https://img.shields.io/badge/-Shodan-EB1E63?style=flat-square)

**Exploitation & Active Directory**
![Metasploit](https://img.shields.io/badge/-Metasploit-2596CD?style=flat-square&logo=metasploit&logoColor=white)
![BloodHound](https://img.shields.io/badge/-BloodHound-1A1A1A?style=flat-square)
![Hashcat](https://img.shields.io/badge/-Hashcat-000000?style=flat-square)
![Mimikatz](https://img.shields.io/badge/-Mimikatz-707070?style=flat-square)
![Impacket](https://img.shields.io/badge/-Impacket-444444?style=flat-square)

**Languages & Tooling**
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/-Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![PowerShell](https://img.shields.io/badge/-PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kali Linux](https://img.shields.io/badge/-Kali%20Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)

### Built

| Repo | What it does |
|---|---|
| **[idorproof](https://github.com/thecyberfarhan/idorproof)** | Proves broken object-level authorization (BOLA / IDOR) by replaying one user's requests with another user's object ids, and confirms each finding with the exact data that leaked. |
| **[apicheck](https://github.com/thecyberfarhan/apicheck)** | A read-only web and API misconfiguration checker: headers, cookies, CORS, leftover sensitive files, directory listing, verbose errors. |
| **[reconkit](https://github.com/thecyberfarhan/reconkit)** | Threaded port scan, HTTP and security-header probing and optional subdomain brute force in one Markdown or JSON report, with a scope guard. Standard library only. |
| **[lab-reports](https://github.com/thecyberfarhan/lab-reports)** | Pentest-style reports against intentionally vulnerable apps like DVWA: each finding with evidence, a risk rating and the fix, written the way a client report should read. |
| **[CTF-Writeups](https://github.com/thecyberfarhan/CTF-Writeups)** | 51 structured writeups across TryHackMe, Hack The Box and PortSwigger: recon, exploitation, privilege escalation, remediation and the lesson from each one. |

### Forked and fixed

Tools I use, with bugs I hit along the way. Each one reproduced, fixed and tested.

| Fork | The bug I fixed |
|---|---|
| **[sherlock](https://github.com/thecyberfarhan/sherlock)** | `--output` silently lost results when a `{?}` wildcard expanded into several usernames. Sent upstream as [an open PR](https://github.com/sherlock-project/sherlock/pull/3172). |
| **[king-phisher](https://github.com/thecyberfarhan/king-phisher)** | The SMTP server wouldn't even import on Python 3.12+ after asyncore and smtpd were removed. Rebuilt it on asyncio with aiosmtpd, same public API. |
| **[Corsy](https://github.com/thecyberfarhan/Corsy)** | Parallel scans wrote into one shared record, so different endpoints reported each other's CORS headers. |
| **[jwt_tool](https://github.com/thecyberfarhan/jwt_tool)** | Couldn't create its own config file on Python 3.14 (upstream #142), so the very first run crashed. |
| **[Arjun](https://github.com/thecyberfarhan/Arjun)** | `--import` returned nothing at all when a target file started with a blank line. |
| **[ParamSpider](https://github.com/thecyberfarhan/ParamSpider)** | Dropped every parameter with an empty value, which are exactly the ones worth fuzzing. |

### Off the clock

**[mlbb-linux](https://github.com/thecyberfarhan/mlbb-linux)**: Mobile Legends: Bang Bang on Linux with a keyboard and mouse, the way BlueStacks does it on Windows. Because Linux users deserve to lose ranked games too.

### Certifications & results

| What | Where | When |
|---|---|---|
| CPENT, Certified Penetration Testing Professional | EC-Council | 2026 |
| 1st place (team) | SHINGEKI CTF 2026, Faseel Community | Nov 2026 |
| Participant | HackTheWeb CTF 2026, Peshawar Pentesters | Dec 2026 |

Certificates you can download and verify are on [my portfolio](https://thecyberfarhan.github.io/#journey).

### GitHub activity

<div align="center">
<img src="https://github-readme-streak-stats.herokuapp.com/?user=thecyberfarhan&theme=dark&hide_border=true&background=0D1117&ring=B4232C&fire=B4232C&currStreakLabel=B4232C" alt="GitHub streak stats" />
</div>

<div align="center">

![Profile views](https://komarev.com/ghpvc/?username=thecyberfarhan&color=B4232C&style=flat-square&label=profile+views)

</div>
