### Hey, I'm Farhan 👋

Web & API penetration tester, CPENT certified. I break web apps and APIs on purpose, write up exactly how, and build a tool whenever the existing ones fall short.

**[Portfolio](https://thecyberfarhan.github.io)** · **[LinkedIn](https://www.linkedin.com/in/cyber-farhan-hussain/)** · **[TryHackMe](https://tryhackme.com/p/farhan.hussain)** · **[Email](mailto:farhan736hussain@gmail.com)**

```text
farhan@arch:~$ cat now.txt
cybersecurity intern @ Falcon Nova Solutions
52 CTF writeups and counting
learning: deeper API auth and access-control testing

farhan@arch:~$ sudo make coffee
farhan is not in the sudoers file. This incident will be reported.
```

#### 🛠 Built

- **[isitatrap](https://thecyberfarhan.github.io/isitatrap/)**: paste a job offer, get a verdict. Flags pay-to-join scams, days-old company domains, and "coding test" repos that run malware when you open them.
- **[authzcheck](https://github.com/thecyberfarhan/authzcheck)**: replays one user's requests as another user or role, and only reports what it can prove leaked.
- **[surfaceproof](https://github.com/thecyberfarhan/surfaceproof)**: fires real intents at an Android app to prove which exposed parts can be exploited.
- **[scry](https://github.com/thecyberfarhan/scry)**: phishing awareness lab. Shows what one "Allow" click or login gives away. Localhost and LAN only.
- **[airkit](https://github.com/thecyberfarhan/airkit)**: checks the Wi-Fi around you for weak security, and shows every aircrack-ng command before it runs.
- **[idorproof](https://github.com/thecyberfarhan/idorproof)**: proves BOLA/IDOR with the exact field that leaked, instead of a "maybe vulnerable".
- **[apicheck](https://github.com/thecyberfarhan/apicheck)**: read-only web and API misconfig checker. Headers, cookies, CORS, exposed files.
- **[reconkit](https://github.com/thecyberfarhan/reconkit)**: port scan, header probe and subdomain brute force in one report, with a scope guard.
- **[lab-reports](https://github.com/thecyberfarhan/lab-reports)**: client-style pentest reports against intentionally vulnerable apps.
- **[CTF-Writeups](https://github.com/thecyberfarhan/CTF-Writeups)**: 52 writeups from recon to root, dead ends and fixes included.

#### 🐛 Fixed in other people's tools

| Tool | What was broken |
|---|---|
| [sherlock](https://github.com/thecyberfarhan/sherlock) | `--output` silently dropped results from `{?}` usernames. The fix is now [in Sherlock itself](https://github.com/sherlock-project/sherlock/pull/3331), a 124k-star repo. |
| [king-phisher](https://github.com/thecyberfarhan/king-phisher) | Wouldn't even import on Python 3.12+. Rebuilt its SMTP server on asyncio. |
| [Corsy](https://github.com/thecyberfarhan/Corsy) | Parallel scans shared one record, so endpoints reported each other's CORS headers. |
| [jwt_tool](https://github.com/thecyberfarhan/jwt_tool) | Crashed on first run under Python 3.14 (upstream #142). |
| [Arjun](https://github.com/thecyberfarhan/Arjun) | `--import` returned nothing if the file started with a blank line. |
| [ParamSpider](https://github.com/thecyberfarhan/ParamSpider) | Dropped empty-value parameters, the exact ones worth fuzzing. |

#### 🏁 Proof

**CPENT** (EC-Council, 2026) · **1st place, SHINGEKI CTF 2026** (team) · **TryHackMe** top 2%

<sub>Off the clock: [mlbb-linux](https://github.com/thecyberfarhan/mlbb-linux), Mobile Legends on Linux with keyboard and mouse. Linux users deserve to lose ranked games too.</sub>
