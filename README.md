<div align="center">

# Hosam Dyab

**Junior Penetration Tester · Computer Science Graduate · Vienna, Austria**

[![Portfolio](https://img.shields.io/badge/Portfolio-hosamdyab.github.io-0a0e27?style=for-the-badge)](https://hosamdyab.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-hosamdyab-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/hosamdyab)
[![Email](https://img.shields.io/badge/Email-dyabhosamm%40gmail.com-b45309?style=for-the-badge)](mailto:dyabhosamm@gmail.com)
[![eJPT](https://img.shields.io/badge/INE-eJPT_certified-15803d?style=for-the-badge)](https://www.linkedin.com/in/hosamdyab/details/certifications/)

</div>

I test web applications and networks for weaknesses, and I build small tools that make the work repeatable. I hold the eJPT from INE and graduated with distinction in Computer Science at MTI, ranked in the top five of my class. Having built software myself, I try to write findings that a developer can act on.

**Open to junior penetration testing, application security and SOC roles in Austria and Germany, or remote.**

## Security tools

| Project | What it does |
|---|---|
| [**websec-audit**](https://github.com/HosamDyab/websec-audit) | Audits TLS, security headers, CSP, cookies and CORS without sending payloads. Reports in text, JSON, Markdown and SARIF. |
| [**jwt-auditor**](https://github.com/HosamDyab/jwt-auditor) | Reviews JSON Web Tokens offline for missing signatures, guessable keys, risky headers and leaked data. |
| [**log-sentinel**](https://github.com/HosamDyab/log-sentinel) | Finds brute force, break-ins and web attacks in SSH and web logs, mapped to MITRE ATT&CK. |
| [**cryptography-algorithms**](https://github.com/HosamDyab/cryptography-algorithms) | Seven ciphers from scratch, and the cryptanalysis that breaks them. |

Each one is written in Python without runtime dependencies and is tested in CI.

```mermaid
flowchart LR
    A[Assess<br/>websec-audit] --> B[Examine auth<br/>jwt-auditor]
    B --> C[Detect<br/>log-sentinel]
    C --> D[Report<br/>evidence, CWE, fix]
```

## Graduation project: ClassTrack

A mobile system for QR-based attendance and student performance monitoring, built by a team at MTI and piloted in a live course section. The interesting part was fraud: QR tokens rotate every 10 seconds, and face verification (94.3% true accept rate in controlled testing) keeps students from checking in for each other.

`Flutter` `Supabase` `Flask` `YOLOv8` `FaceNet` · [Project site](https://hosamdyab.github.io/ClassTrack/) · [Repository](https://github.com/HosamDyab/ClassTrack)

## Experience

| Period | Role |
|---|---|
| Aug to Sep 2025 | Student job, Data Warehouse Platform, **Raiffeisen Bank International**, Vienna |
| May to Jun 2025 | Cyber Security Intern, **Prodigy InfoTech**, remote |
| Apr to Sep 2024 | Cybersecurity workshop, **IEEE Cairo University Student Branch** |
| Jan to Feb 2024 | IT Support Intern, **InterContinental Hotels & Resorts**, Egypt |

## Skills

- **Security:** Kali Linux, Burp Suite, Nmap, Metasploit, Wireshark, OWASP Top 10
- **Code:** Python, Java, C, C++, C#, Dart, SQL
- **Platforms:** Linux, Windows, Docker, Git, GitHub Actions
- **Currently studying:** Active Directory, Windows privilege escalation
- **Languages:** Arabic (native), English (professional), German (A2 certified)
