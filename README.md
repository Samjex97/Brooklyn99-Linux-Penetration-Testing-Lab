<div align="center">

  <img src="https://img.shields.io/badge/TRYHACKME-BROOKLYN99-red?style=for-the-badge&logo=tryhackme&logoColor=white" alt="TryHackMe">
  <img src="https://img.shields.io/badge/IRONHACK-CYBERSECURITY-black?style=for-the-badge" alt="Ironhack">
  <img src="https://img.shields.io/badge/STATUS-COMPLETED-success?style=for-the-badge" alt="Completed">
  <img src="https://img.shields.io/badge/PLATFORM-LINUX-orange?style=for-the-badge&logo=linux&logoColor=white" alt="Linux">

  <h1>🔐 Brooklyn99 — Penetration Testing Lab</h1>

  <h3>Linux Enumeration · Initial Access · Privilege Escalation</h3>

  <p>
    <i>A practical penetration testing exercise completed as part of the Ironhack Cybersecurity Bootcamp.</i>
  </p>

</div>

---

## 📌 Project Overview

This repository documents the penetration testing process performed against the **Brooklyn99** machine on TryHackMe.

The objective was to identify exposed services, enumerate potential attack vectors, obtain an initial foothold, and investigate privilege escalation opportunities.

The assessment followed a structured methodology, moving from reconnaissance and enumeration to exploitation analysis and security recommendations.

> ⚠️ **Educational disclaimer**
>
> This project was conducted exclusively in an authorized TryHackMe lab environment for educational purposes. Sensitive information, credentials, flags, and direct exploitation instructions have intentionally been excluded.

---

## 📑 Table of Contents

- [🎯 Objectives](#-objectives)
- [🧰 Tools and Technologies](#-tools-and-technologies)
- [🔍 1. Reconnaissance](#-1-reconnaissance)
- [🌐 2. Web Enumeration](#-2-web-enumeration)
- [📂 3. FTP Enumeration](#-3-ftp-enumeration)
- [🔑 4. Initial Access](#-4-initial-access)
- [⬆️ 5. Privilege Escalation](#️-5-privilege-escalation)
- [🖼️ 6. Alternative Steganography Investigation](#️-6-alternative-steganography-investigation)
- [⚠️ 7. Security Findings](#️-7-security-findings)
- [🛡️ 8. Remediation and Hardening](#️-8-remediation-and-hardening)
- [📸 Screenshots](#-screenshots)
- [🧠 Key Takeaways](#-key-takeaways)
- [👥 Team Contributions](#-team-contributions)

---

## 🎯 Objectives

The main objectives of this assessment were:

- Identify open ports and exposed services.
- Enumerate FTP and HTTP services.
- Investigate information disclosure vulnerabilities.
- Identify weaknesses in SSH authentication.
- Obtain an initial foothold in the target environment.
- Analyze sudo permissions and privilege escalation risks.
- Investigate potential hidden information within image files.
- Document vulnerabilities and recommend security improvements.

---

## 🧰 Tools and Technologies

| Tool | Purpose |
|:---|:---|
| <img src="https://cdn.simpleicons.org/linux/FCC624" width="18"> Linux | Operating system and command-line environment |
| Nmap | Network discovery and port scanning |
| Gobuster | Web directory enumeration |
| FTP | File transfer service enumeration |
| Hydra | Authentication security assessment |
| SSH | Remote access analysis |
| LinPEAS / manual enumeration | Privilege escalation investigation |
| ExifTool | Image metadata inspection |
| Steghide | Steganography investigation |
| Stegseek / Stegcracker | Steganographic data analysis |

---

## 🔍 1. Reconnaissance

The first stage consisted of identifying the target's exposed network services.

A network scan revealed three relevant services:

| Port | Service | Version |
|:---:|:---|:---|
| 21 | FTP | vsftpd 3.0.3 |
| 22 | SSH | OpenSSH 7.6p1 |
| 80 | HTTP | Apache 2.4.29 |

### Initial observations

- FTP was accessible and allowed anonymous connections.
- SSH was exposed for remote authentication.
- An Apache web server was hosting the target website.

These services provided the starting point for further enumeration.

<p align="center">
  <img src="images/01-nmap-scan.png" width="85%" alt="Nmap scan results">
  <br>
  <em>Figure 1 — Network service discovery.</em>
</p>

---

## 🌐 2. Web Enumeration

The HTTP service was inspected to identify potentially exposed information.

The website displayed Brooklyn Nine-Nine-related content and contained a reference to steganography within its HTML source.

A public image file, `brooklyn99.jpg`, was also identified.

Directory enumeration was performed to investigate additional web resources. No significant hidden directories were identified during the initial enumeration.

### Findings

- Publicly accessible image resource.
- Potential information disclosure through HTML comments.
- A reference suggesting possible steganographic content.

<p align="center">
  <img src="images/02-web-enumeration.png" width="85%" alt="Website enumeration">
  <br>
  <em>Figure 2 — Web application inspection.</em>
</p>

---

## 📂 3. FTP Enumeration

The FTP service was investigated after identifying that anonymous access was permitted.

An accessible text file was discovered containing an internal message intended for another user.

The message revealed a username and suggested that the associated password might be weak.

### Security implications

Anonymous FTP access exposed internal information that should not have been publicly accessible.

This information disclosure provided a useful lead for the subsequent authentication assessment.

<p align="center">
  <img src="images/03-ftp-enumeration.png" width="85%" alt="FTP enumeration">
  <br>
  <em>Figure 3 — FTP service investigation.</em>
</p>

---

## 🔑 4. Initial Access

Following the information discovered through FTP enumeration, SSH authentication security was assessed.

The investigation identified weak credentials associated with the discovered user account.

Successful authentication provided an initial foothold in the target Linux environment.

### Post-access enumeration

After obtaining access, the following areas were investigated:

- Available user accounts.
- Home directories and file permissions.
- Accessible user information.
- Sudo privileges.
- Potential privilege escalation vectors.

The initial foothold demonstrated how weak authentication combined with exposed information can compromise a remote account.

<p align="center">
  <img src="images/04-initial-access.png" width="85%" alt="Initial access">
  <br>
  <em>Figure 4 — Initial access and user enumeration.</em>
</p>

---

## ⬆️ 5. Privilege Escalation

After obtaining access as a standard user, local privilege enumeration was performed.

A significant security misconfiguration was identified in the sudo configuration.

The user was permitted to execute the `less` utility with elevated privileges without requiring a password.

### Why is this dangerous?

Although `less` is normally a legitimate file-viewing utility, interactive programs can sometimes provide access to functionality beyond their intended purpose.

When such programs are granted unrestricted elevated privileges, they may introduce a privilege escalation path.

The investigation confirmed that this configuration could be abused to obtain root-level access.

<blockquote>
  <strong>Key finding:</strong> Granting unrestricted sudo privileges to interactive utilities can undermine the Linux privilege separation model.
</blockquote>

<p align="center">
  <img src="images/05-privilege-escalation.png" width="85%" alt="Privilege escalation investigation">
  <br>
  <em>Figure 5 — Sudo permission analysis.</em>
</p>

---

## 🖼️ 6. Alternative Steganography Investigation

In addition to the primary attack path, a separate investigation was conducted on the publicly accessible image discovered during web enumeration.

The image was examined using metadata inspection and steganography analysis techniques.

Tools such as ExifTool, Steghide, Stegseek, and Stegcracker were used to investigate the possibility of hidden information embedded within the image.

The investigation indicated that the image contained concealed data that could expose additional sensitive information.

### Why does this matter?

Steganography can be used to conceal information inside ordinary-looking files.

When publicly accessible media files contain sensitive information, they can become an additional attack surface.

> ℹ️ This was an alternative investigation path, documented separately from the primary FTP-to-SSH-to-root attack chain.

<p align="center">
  <img src="images/06-steganography.png" width="85%" alt="Steganography investigation">
  <br>
  <em>Figure 6 — Image metadata and steganography analysis.</em>
</p>

---

## ⚠️ 7. Security Findings

The assessment identified several weaknesses that could contribute to system compromise.

| ID | Finding | Risk |
|:---:|:---|:---:|
| F-01 | Anonymous FTP access enabled | High |
| F-02 | Internal information exposed through FTP | Medium |
| F-03 | Weak SSH authentication | High |
| F-04 | Insufficient protection against password guessing | High |
| F-05 | Excessive sudo permissions for an interactive utility | Critical |
| F-06 | Potential sensitive information concealed in a public image | Medium |

<sub>Risk levels are indicative assessments for this educational lab and are not formal CVSS scores.</sub>

---

## 🛡️ 8. Remediation and Hardening

The following measures would help reduce the attack surface and prevent similar issues.

### FTP Security

- Disable anonymous FTP access unless explicitly required.
- Restrict access to authorized users.
- Avoid storing internal notes or sensitive files in public directories.
- Monitor FTP authentication and access logs.

### SSH Security

- Enforce strong, unique passwords.
- Prefer SSH key-based authentication.
- Consider multi-factor authentication.
- Implement rate limiting and tools such as Fail2Ban.
- Disable unnecessary remote accounts.

### Linux Privilege Management

- Follow the principle of least privilege.
- Review sudo permissions regularly.
- Avoid granting unrestricted elevated access to interactive utilities.
- Monitor privileged command execution.
- Restrict access to sensitive system files.

### Web Server and File Security

- Review publicly accessible files.
- Remove sensitive information from HTML comments and metadata.
- Inspect uploaded media for unintended data exposure.
- Apply appropriate file permissions.
- Keep web server software updated.

---

## 📸 Screenshots

The following directory structure can be used to organize the evidence collected during the assessment.

```text
Brooklyn99/
│
├── README.md
│
└── images/
    ├── 01-nmap-scan.png
    ├── 02-web-enumeration.png
    ├── 03-ftp-enumeration.png
    ├── 04-initial-access.png
    ├── 05-privilege-escalation.png
    └── 06-steganography.png
