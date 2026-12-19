# Cybersecurity Portfolio
> Cybersecurity and GRC work, written up the way a client deliverable or an incident report would be: what was done, what was found, how a defender detects it, and which controls fix it.

**Mirza Saad Ali Baig** · Governance, Risk & Compliance · Security Risk Assessment · AI Governance & Data Privacy

MS Cybersecurity, Northeastern University (expected May 2027) · ISC2 Certified in Cybersecurity (CC) · IAPP AIGP in progress · Four years of regulatory and legal practice in Pakistan and the UAE · [LinkedIn](https://www.linkedin.com/in/saadmirza-grc) · **[Interactive portfolio ↗](https://mirzaworld.github.io)**

Every repository is organised the same way: one folder per project, a writeup with an executive summary, findings with evidence, detection and mitigation, and a mapping to NIST SP 800-53, MITRE ATT&CK, CIS or ISO controls where it applies. Evidence was sanitised before publication: personal identifiers, credentials and public addresses were removed, and screenshots that could not be cleaned were withheld.

## Start here
| If you are looking for | Read |
|---|---|
| Risk, audit and compliance (Big-4 advisory style) | [GRC & Risk Advisory](https://github.com/mirzaworld/grc-risk-advisory): a NIST SP 800-30 quantitative risk model, an ITGC user-access audit, the Equifax governance root-cause analysis |
| Detection engineering and network defence | [Network Security Labs](https://github.com/mirzaworld/network-security-labs): 13 custom Suricata rules with evasion testing, honeypot pcap triage, ARP-spoofing detection |
| Hands-on hardening | [Linux & Container Security](https://github.com/mirzaworld/linux-container-security-foundations): key-only SSH, ACL least privilege, Docker isolation, TLS in containers |
| Wireless and RF | [Wireless & RF Security](https://github.com/mirzaworld/wireless-rf-security): SDR signal analysis, jamming thresholds, 433 MHz replay, WPA2 assessment |

## Repositories

| Repository | Domain | Projects | Highlights |
|---|---|:-:|---|
| [grc-risk-advisory](https://github.com/mirzaworld/grc-risk-advisory) | Governance, risk & compliance | 9 | Quantitative risk model ($1.996M modelled risk, $356.9K reduced for $18K a year); GitLab enterprise risk programme; Equifax root causes; Capital One cloud-breach board brief; ITGC access-review audit; regulatory control mapping |
| [network-security-labs](https://github.com/mirzaworld/network-security-labs) | Network defence & detection | 15 | Honeypot pcap triage (SMB remote commands, T1021.002); ARP poisoning and Dynamic ARP Inspection (T1557.002); 13 Suricata rules with five evasion gaps found; database-lock DoS study ranked 3rd in a graduate cohort; NetFlow monitoring |
| [wireless-rf-security](https://github.com/mirzaworld/wireless-rf-security) | Wireless & RF security | 5 | DSSS signal measured about 9 dB below the noise floor; jamming thresholds for three jammer types; fixed-code 433 MHz replay and rolling-code fix; WPA2 assessment |
| [linux-container-security-foundations](https://github.com/mirzaworld/linux-container-security-foundations) | Systems hardening | 7 | Encrypted Ubuntu build with ACL least privilege and negative tests; Ed25519 key-only SSH with verified `auth.log` evidence; Docker network isolation; TLS in a container and why the key must not be in the image; nmap discovery mapped to T1046 |
| data-structures-algorithms-c 🔒 | Systems programming | 13 | Linked lists, BSTs, graphs and ring buffers in C with explicit `malloc`/`free` ownership; gdb and Valgrind workflow; a Java text-adventure team project |
| object-oriented-design-java 🔒 | Software design | 13 | Inheritance vs composition, generics, MVC with injected I/O, 120 JUnit tests, defects found by review |
| cs-foundations-python 🔒 | Programming & discrete mathematics | 6 | Turtle-graphics game with a JSON leaderboard; data-driven translator; graph-theory proofs with two gaps found and corrected |
| [kambaz-next-js](https://github.com/mirzaworld/kambaz-next-js) · [kambaz-node-server-app](https://github.com/mirzaworld/kambaz-node-server-app) | Full-stack web development | 2 | A learning-management web app: Next.js front end, Node.js and Express API |

🔒 **Private, available on request.** The computer science foundation repositories (C, Java, Python) are kept private. Access can be granted to recruiters and hiring managers on request through the contact details on my GitHub profile.

## Role fit

| Role family | Evidence in this portfolio |
|---|---|
| GRC, IT risk and IT audit (Big-4 advisory, internal audit) | Quantitative risk assessment and treatment economics; ITGC user-access-review audit with findings and management responses; regulatory control mapping (GLBA, HIPAA, PCI DSS, NIST SP 800-53); board-level breach briefs |
| SOC, detection and incident response | Honeypot pcap triage; custom Suricata rules with evasion testing; ARP-spoofing and scan detection; `auth.log` review; NetFlow monitoring; MITRE ATT&CK mapping |
| Security engineering and infrastructure hardening | Encrypted Linux builds with least-privilege ACLs; key-only SSH; Docker network isolation; TLS in containers and secrets kept out of images |
| Wireless and RF security | SDR capture and analysis, jamming measurement, fixed-code replay and rolling-code fixes, WPA2 assessment |

## Skills by repository

| Skill area | GRC | Network | Wireless | Linux | C | Java | Python | Web |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Risk assessment & treatment (NIST SP 800-30, FAIR-style quantification) | ● | | | | | | | |
| Audit & control testing (ITGC, user access review) | ● | | | | | | | |
| Regulatory & framework mapping (NIST CSF, SP 800-53, ISO 27001, HIPAA, PCI DSS) | ● | ● | ● | ● | | | | |
| Executive & board communication | ● | | ● | | | | | |
| Packet analysis (Wireshark, `tcpdump`) | | ● | | ● | | | | |
| IDS/IPS rule writing & tuning (Suricata) | | ● | | | | | | |
| Threat mapping (MITRE ATT&CK) | | ● | ● | ● | | | | |
| RF & SDR analysis, Wi-Fi security | | | ● | | | | | |
| Linux hardening, SSH, PAM, logging | | | | ● | ● | | | |
| Containers (Docker networking, image security) | | | | ● | | | | |
| Cryptography in practice (TLS, keys, X.509) | | ● | ● | ● | | | | |
| Systems programming & memory safety | | | | | ● | | | |
| Object-oriented design & testing | | | | | | ● | ● | |
| Web application development | | | | | | | | ● |

## Ethics & scope
All offensive techniques were performed in isolated lab environments or on systems the author was authorised to test, within authorised training environments. Real-organisation analysis uses public sources only and is anonymised where the work involved live observation. Captures and screenshots were sanitised or withheld to remove personal data, credentials and public addresses.

## Use
Shared for professional evaluation. All rights reserved; see [LICENSE](LICENSE).
