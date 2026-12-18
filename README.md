# Security Lab Writeups

A personal portfolio of penetration testing and cybersecurity lab writeups documenting methodology, enumeration, exploitation, and privilege escalation techniques.

## Portfolio Index

### CCMT Internship Labs (OSCP / VulnHub Style)

Practical penetration testing labs completed during an internship with the Royal Thai Army (CCMT).

| # | Machine | Key Techniques & Vulnerabilities | Writeup |
| :--- | :--- | :--- | :--- |
| 1 | Kioptrix: Level 1 (#1) | Nmap, SMB Enumeration, Samba `trans2open` | [writeup.md](./ccmt/kioptrix-1/writeup.md) |
| 2 | Kioptrix: Level 1.1 (#2) | SQL Injection, Command Injection, Reverse Shell, Linux Kernel Exploit | [writeup.md](./ccmt/kioptrix-2/writeup.md) |
| 3 | Kioptrix: Level 1.2 (#3) | Nikto, LotusCMS RCE, Sudo Policy, MySQL Privilege Escalation | [writeup.md](./ccmt/kioptrix-3/writeup.md) |
| 4 | Kioptrix: Level 1.3 (#4) | Gobuster, SQL Injection, Restricted Shell Bypass, MySQL UDF Privilege Escalation | [writeup.md](./ccmt/kioptrix-4/writeup.md) |
| 5 | Kioptrix: 2014 | Nikto, Directory Traversal (LFI), Metasploit, FreeBSD Kernel Exploit | [writeup.md](./ccmt/kioptrix-2014/writeup.md) |
| 6 | Stapler 1 | Anonymous FTP, SMB/Web Enumeration, SSH Brute-Force, Linux Kernel Exploit | [writeup.md](./ccmt/stapler-1/writeup.md) |
| 7 | VulnOS 2 | Web Enumeration, Drupalgeddon2 (`CVE-2018-7600`), Linux Kernel Exploit | [writeup.md](./ccmt/vulnos-2/writeup.md) |
| 8 | Tr0ll 1 | Anonymous FTP, Wireshark PCAP Analysis, Brute-Force, OverlayFS Privilege Escalation | [writeup.md](./ccmt/tr0ll-1/writeup.md) |
| 9 | Zico 2 | Burp Suite, LFI, phpLiteAdmin RCE, Password Reuse, Sudo `tar` (GTFOBins) | [writeup.md](./ccmt/zico-2/writeup.md) |

### TryHackMe Labs (OWASP / Application Security)

Web and API security challenges completed as self-study practice.

| # | Topic | Key Techniques & Vulnerabilities | Writeup |
| :--- | :--- | :--- | :--- |
| 1 | Security Misconfigurations | Unauthenticated API Endpoint, Verbose Error & Debug Info Leak | [security-misconfigurations.md](./thm/security-misconfigurations.md) |
| 2 | Software Supply Chain Failures | Vulnerable Third-Party Dependency, Exposed Debug Mode | [software-supply-chain-failures.md](./thm/software-supply-chain-failures.md) |
| 3 | Cryptographic Failures | Hardcoded Client-Side Secret Key, Weak AES-ECB Decryption | [cryptographic-failures.md](./thm/cryptographic-failures.md) |
| 4 | Insecure Design (Mobile-Only Assumption) | Mobile-Only Assumption, User-Agent Spoofing, Unauthenticated API Enumeration | [insecure-design-mobile-only-assumption.md](./thm/insecure-design-mobile-only-assumption.md) |

---

## Repository Structure

- `ccmt/` - Completed internship penetration testing lab writeups with supporting screenshots (`images/`).
- `thm/` - Completed TryHackMe application security writeups.

## License

This repository is for personal study, portfolio showcase, and educational documentation.
