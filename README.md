<div align="center">

<img src="assets/hosam-dyab.jpg" width="190" alt="Hosam Dyab">

# Hosam Dyab

**Cybersecurity and AI · Junior Penetration Tester · Vienna, Austria**

[![Portfolio](https://img.shields.io/badge/Portfolio-hosamdyab.github.io-0a0e27?style=for-the-badge)](https://hosamdyab.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-hosamdyab-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/hosamdyab)
[![YouTube](https://img.shields.io/badge/YouTube-Cybersecurity-CC0000?style=for-the-badge)](https://www.youtube.com/@hosam-dyab.cybersecurity)
[![Email](https://img.shields.io/badge/Email-dyabhosamm%40gmail.com-b45309?style=for-the-badge)](mailto:dyabhosamm@gmail.com)
[![CV](https://img.shields.io/badge/CV-English-15803d?style=for-the-badge)](https://hosamdyab.github.io/assets/files/hosam-dyab-cv.pdf)
[![Lebenslauf](https://img.shields.io/badge/Lebenslauf-Deutsch-b91c1c?style=for-the-badge)](https://hosamdyab.github.io/assets/files/hosam-dyab-lebenslauf.pdf)

🇬🇧 English · 🇦🇹 German · 🇪🇬 Arabic

</div>

I live in Vienna and work on the line between security and artificial intelligence. I hold the eJPT from INE, graduated with distinction in Computer Science, and have worked as a freelance penetration tester and bug bounty hunter since 2024. When a task repeats itself, I write a tool for it, and those tools are below.

**Open to work in Vienna or remote: penetration testing, application security, SOC, and IT.**

> 🇦🇹 Ich wohne in Wien und suche eine Stelle in der IT-Sicherheit oder IT. Meinen Lebenslauf finden Sie [hier](https://hosamdyab.github.io/assets/files/hosam-dyab-lebenslauf.pdf).

## AI and security

| Project | What it does | Measured result |
|---|---|---|
| [**phishing-url-detector**](https://github.com/HosamDyab/phishing-url-detector) | Scores URLs without visiting them and explains the verdict | ROC AUC 0.905 |
| [**network-intrusion-ml**](https://github.com/HosamDyab/network-intrusion-ml) | Classifier for known attacks, anomaly detection for new ones | Catches 67% of attacks of types it never saw |
| [**prompt-injection-guard**](https://github.com/HosamDyab/prompt-injection-guard) | Protects LLM applications from injection and data leaks | Handles 5 kinds of obfuscation |
| [**sms-spam-from-scratch**](https://github.com/HosamDyab/sms-spam-from-scratch) | Spam and smishing filter without ML libraries | F1 95.4% |

## Security tools

| Area | Project | What it does |
|---|---|---|
| Web | [**websec-audit**](https://github.com/HosamDyab/websec-audit) | Audits TLS, headers, CSP, cookies and CORS |
| Authentication | [**jwt-auditor**](https://github.com/HosamDyab/jwt-auditor) | Reviews JSON Web Tokens offline |
| Code | [**secret-scanner**](https://github.com/HosamDyab/secret-scanner) | Finds leaked credentials, also in the git history |
| Containers | [**dockerfile-auditor**](https://github.com/HosamDyab/dockerfile-auditor) | Checks Dockerfiles against 12 security rules |
| SOC | [**log-sentinel**](https://github.com/HosamDyab/log-sentinel) | Detects attacks in logs, mapped to MITRE ATT&CK |
| Threat intelligence | [**ioc-extractor**](https://github.com/HosamDyab/ioc-extractor) | Extracts indicators from reports, exports STIX 2.1 |
| Cryptography | [**cryptography-algorithms**](https://github.com/HosamDyab/cryptography-algorithms) | Seven ciphers, and the attacks that break them |

```mermaid
flowchart LR
    subgraph Build
        A[secret-scanner] --> B[dockerfile-auditor]
    end
    subgraph Test
        C[websec-audit] --> D[jwt-auditor]
    end
    subgraph Detect
        E[log-sentinel] --> F[network-intrusion-ml]
        G[phishing-url-detector]
    end
    subgraph Respond
        H[ioc-extractor]
    end
    Build --> Test --> Detect --> Respond
```

Every tool has automated tests that run in CI, and its README states the limits.

## Graduation project: ClassTrack

A mobile system for QR-based attendance and student performance, built by a team at MTI and piloted in a live course section. QR tokens rotate every 10 seconds, and face verification (94.3% true accept rate in controlled testing) keeps students from checking in for each other.

`Flutter` `Supabase` `Flask` `YOLOv8` `FaceNet` · [Project site](https://hosamdyab.github.io/ClassTrack/) · [Repository](https://github.com/HosamDyab/ClassTrack)

## Experience

| Period | Role |
|---|---|
| Since Sep 2024 | Freelance penetration tester and bug bounty hunter, remote |
| Aug to Sep 2025 | Student job, Data Warehouse Platform, **Raiffeisen Bank International**, Vienna |
| May to Jun 2025 | Cyber Security Intern, **Prodigy InfoTech**, remote |
| Apr to Sep 2024 | Cybersecurity workshop, **IEEE Cairo University Student Branch** |
| Jan to Feb 2024 | IT Support Intern, **InterContinental Hotels & Resorts**, Cairo |

## Skills

- **Security:** Kali Linux, Burp Suite, Nmap, Metasploit, Wireshark, OWASP Top 10, MITRE ATT&CK
- **AI:** scikit-learn, NumPy, YOLOv8, FaceNet, LLM security
- **Code:** Python, SQL, Java, C, C++, C#, Dart
- **Platforms:** Linux, Windows, Docker, Git, GitHub Actions
- **Languages:** Arabic (native), English (fluent), German (good)
