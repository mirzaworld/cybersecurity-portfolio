# Cybersecurity Portfolio
> Cybersecurity and GRC work, written up the way a client deliverable or an incident report would be: what was done, what was found, how a defender detects it, and which controls fix it.

**Mirza Saad Ali Baig** · Governance, Risk & Compliance · Security Risk Assessment · AI Governance & Data Privacy

MS Cybersecurity, Northeastern University (expected May 2027) · ISC2 Certified in Cybersecurity (CC) · IAPP AIGP in progress · Four years of regulatory and legal practice in Pakistan and the UAE · [LinkedIn](https://www.linkedin.com/in/saadmirza-grc) · **[Interactive portfolio ↗](https://mirzaworld.github.io)**

Every repository is organised the same way: one folder per project, a writeup with an executive summary, findings with evidence, detection and mitigation, and a mapping to NIST SP 800-53, MITRE ATT&CK, CIS or ISO controls where it applies. Evidence was sanitised before publication: personal identifiers, credentials and public addresses were removed, and screenshots that could not be cleaned were withheld.

## Recognition
- **Champion, Cortex XSIAM capture-the-flag workshop** (April 2026): 1st of 18 participants, 27 of 28 challenges solved.
- **15 of 16 challenges** in a timed 85-minute RF and Wi-Fi capture-the-flag final ([write-up](https://github.com/mirzaworld/wireless-rf-security/tree/main/06-final-rf-wifi-ctf)).
- **3rd in a graduate cohort** for a denial-of-service study of SQLite write-lock contention in a self-hosted Git service ([write-up](https://github.com/mirzaworld/network-security-labs/tree/main/10-dos-gitea-sqlite-contention)).

## Start here
| If you are looking for | Read |
|---|---|
| Risk, audit and compliance | [GRC & Risk Advisory](https://github.com/mirzaworld/grc-risk-advisory): a NIST SP 800-30 quantitative risk model, an ITGC user-access audit, the Equifax governance root-cause analysis |
| Detection engineering and network defence | [Network Security Labs](https://github.com/mirzaworld/network-security-labs): 13 custom Suricata rules with evasion testing, honeypot pcap triage, ARP-spoofing detection |
| Hands-on hardening | [Linux & Container Security](https://github.com/mirzaworld/linux-container-security-foundations): key-only SSH, ACL least privilege, Docker isolation, TLS in containers |
| Evidence handling and software security | [Applied Security Labs](https://github.com/mirzaworld/applied-security-labs): signed chain-of-custody tool, a TOCTOU privilege-escalation race, reflected and stored XSS |
| Wireless and RF | [Wireless & RF Security](https://github.com/mirzaworld/wireless-rf-security): SDR signal analysis, jamming thresholds, 433 MHz replay, WPA2 assessment |

## Repositories

| Repository | Domain | Projects | Highlights |
|---|---|:-:|---|
| [grc-risk-advisory](https://github.com/mirzaworld/grc-risk-advisory) | Governance, risk & compliance | 9 | Quantitative risk model ($1.996M modelled risk, $356.9K reduced for $18K a year); GitLab enterprise risk programme; Equifax root causes; Capital One cloud-breach board brief; ITGC access-review audit; regulatory control mapping |
| [network-security-labs](https://github.com/mirzaworld/network-security-labs) | Network defence & detection | 15 | Honeypot pcap triage (SMB remote commands, T1021.002); ARP poisoning and Dynamic ARP Inspection (T1557.002); 13 Suricata rules with five evasion gaps found; database-lock DoS study ranked 3rd in a graduate cohort; NetFlow monitoring |
| [wireless-rf-security](https://github.com/mirzaworld/wireless-rf-security) | Wireless & RF security | 6 | 15 of 16 solved in a timed RF and Wi-Fi CTF final; DSSS signal measured about 9 dB below the noise floor; jamming thresholds for three jammer types; fixed-code 433 MHz replay and rolling-code fix; WPA2 assessment |
| [linux-container-security-foundations](https://github.com/mirzaworld/linux-container-security-foundations) | Systems hardening | 7 | Encrypted Ubuntu build with ACL least privilege and negative tests; Ed25519 key-only SSH with verified `auth.log` evidence; Docker network isolation; TLS in a container and why the key must not be in the image; nmap discovery mapped to T1046 |
| [applied-security-labs](https://github.com/mirzaworld/applied-security-labs) | Evidence integrity & software security | 3 | Bash chain-of-custody tool (SHA3-256, RSA signatures, verify-before-sign, tamper test recorded); setuid TOCTOU race won inside a ~600 µs window; reflected and stored XSS plus an exposed Werkzeug debugger |
| data-structures-algorithms-c 🔒 | Systems programming | 13 | Linked lists, BSTs, graphs and ring buffers in C with explicit `malloc`/`free` ownership; gdb and Valgrind workflow; a Java text-adventure team project |
| object-oriented-design-java 🔒 | Software design | 13 | Inheritance vs composition, generics, MVC with injected I/O, 120 JUnit tests, defects found by review |
| cs-foundations-python 🔒 | Programming & discrete mathematics | 6 | Turtle-graphics game with a JSON leaderboard; data-driven translator; graph-theory proofs with two gaps found and corrected |
| [kambaz-next-js](https://github.com/mirzaworld/kambaz-next-js) · [kambaz-node-server-app](https://github.com/mirzaworld/kambaz-node-server-app) | Full-stack web development | 2 | A learning-management web app: Next.js front end, Node.js and Express API |

🔒 **Private, available on request.** The computer science foundation repositories (C, Java, Python) are kept private. Access can be granted to recruiters and hiring managers on request through the contact details on my GitHub profile.

## Skills by repository

| Skill area | GRC | Network | Wireless | Linux | Applied | C | Java | Python | Web |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Risk assessment & treatment (NIST SP 800-30, FAIR-style quantification) | ● | | | | | | | | |
| Audit & control testing (ITGC, user access review) | ● | | | | | | | | |
| Regulatory & framework mapping (NIST CSF, SP 800-53, ISO 27001, HIPAA, PCI DSS) | ● | ● | ● | ● | | | | | |
| Executive & board communication | ● | | ● | | | | | | |
| Packet analysis (Wireshark, `tcpdump`) | | ● | | ● | | | | | |
| IDS/IPS rule writing & tuning (Suricata) | | ● | | | | | | | |
| Threat mapping (MITRE ATT&CK) | | ● | ● | ● | ● | | | | |
| RF & SDR analysis, Wi-Fi security | | | ● | | | | | | |
| Linux hardening, SSH, PAM, logging | | | | ● | | ● | | | |
| Containers (Docker networking, image security) | | | | ● | | | | | |
| Cryptography in practice (TLS, keys, X.509) | | ● | ● | ● | ● | | | | |
| Digital forensics & evidence integrity (hashing, signatures, chain of custody) | | | | | ● | | | | |
| Application security (XSS, race conditions, least privilege) | | | | | ● | | | | |
| Systems programming & memory safety | | | | | | ● | | | |
| Object-oriented design & testing | | | | | | | ● | ● | |
| Web application development | | | | | ● | | | | ● |

## Ethics & scope
All offensive techniques were performed in isolated lab environments or on systems the author was authorised to test, within authorised training environments. Real-organisation analysis uses public sources only and is anonymised where the work involved live observation. Captures and screenshots were sanitised or withheld to remove personal data, credentials and public addresses.

## Use
Shared for professional evaluation. All rights reserved; see [LICENSE](LICENSE).
