
<div align="center">

  <img src="https://img.shields.io/badge/TRYHACKME-BROOKLYN99-red?style=for-the-badge&logo=tryhackme&logoColor=white">
  <img src="https://img.shields.io/badge/IRONHACK-CYBERSECURITY-black?style=for-the-badge">
  <img src="https://img.shields.io/badge/STATUS-COMPLETED-success?style=for-the-badge">
  <img src="https://img.shields.io/badge/PLATFORM-LINUX-orange?style=for-the-badge&logo=linux&logoColor=white">

  <h1>🔐 Brooklyn99 — Penetration Testing Lab</h1>
  <h3>Network Reconnaissance · Enumeration · Initial Access · Privilege Escalation</h3>

  <p>
    <i>Hands-on Linux penetration testing project completed as part of the Ironhack Cybersecurity Bootcamp.</i>
  </p>

</div>

---

# 📌 1. Project Overview

This repository documents the security assessment of the **Brooklyn99** machine on TryHackMe.

The purpose of this exercise was to understand how multiple security weaknesses can be identified, analyzed, and combined during a penetration testing engagement.

The investigation focused on exposed network services, information disclosure, weak authentication, Linux privilege configuration, and steganography.

The assessment followed a structured penetration testing methodology:

1. Reconnaissance and service discovery.
2. Enumeration of exposed services.
3. Identification of potential attack vectors.
4. Initial access assessment.
5. Local enumeration and privilege escalation analysis.
6. Investigation of alternative information-hiding techniques.
7. Security findings and remediation recommendations.

> ⚠️ **Educational Disclaimer**
>
> This project was conducted in the authorized TryHackMe training environment.
>
> This documentation is intended for educational and portfolio purposes. Room flags, passwords, credentials, private keys, and sensitive solution details have deliberately been omitted to respect platform rules and avoid publishing spoilers.

---

# 📑 2. Table of Contents

- [🎯 Objectives](#-3-objectives)
- [🧰 Tools and Technologies](#-4-tools-and-technologies)
- [🔍 5. Reconnaissance](#-5-reconnaissance)
- [🌐 6. Web Enumeration](#-6-web-enumeration)
- [📂 7. FTP Enumeration](#-7-ftp-enumeration)
- [🔑 8. Initial Access](#-8-initial-access)
- [⬆️ 9. Privilege Escalation](#️-9-privilege-escalation)
- [🖼️ 10. Steganography Investigation](#️-10-steganography-investigation)
- [📊 11. Attack Path Summary](#-11-attack-path-summary)
- [⚠️ 12. Security Findings](#️-12-security-findings)
- [🛡️ 13. Remediation and Hardening](#️-13-remediation-and-hardening)
- [📸 14. Evidence and Screenshots](#-14-evidence-and-screenshots)
- [🧠 15. Lessons Learned](#-15-lessons-learned)
- [🏁 Conclusion](#-conclusion)

---

# 🎯 3. Objectives

The main objectives of the assessment were:

- Identify the target's exposed ports and running services.
- Understand the security implications of anonymous FTP access.
- Investigate information disclosure through publicly accessible files.
- Analyze the security of SSH authentication.
- Obtain and assess an initial user-level foothold.
- Enumerate Linux users, permissions, and sudo configurations.
- Identify a potential privilege escalation vulnerability.
- Investigate hidden information in publicly accessible image files.
- Evaluate the overall security posture of the target.
- Propose appropriate remediation measures.

---

# 🧰 4. Tools and Technologies

The following tools and technologies were used throughout the investigation.

| Tool | Purpose |
|:---|:---|
| 🐧 Linux | Operating system and command-line environment |
| 🔎 Nmap | Network discovery, port scanning, and service identification |
| 🌐 Gobuster | Web directory and resource enumeration |
| 📂 FTP | Investigation of the exposed file transfer service |
| 🔐 Hydra | Assessment of SSH authentication weaknesses |
| 🖥️ SSH | Remote authentication and system access |
| ⚙️ Sudo | Analysis of privileged command permissions |
| 🖼️ ExifTool | Image metadata inspection |
| 🔏 Steghide | Investigation of hidden data in image files |
| 🔍 Stegseek | Steganographic data analysis |
| 🔍 Stegcracker | Additional steganography investigation |

---

# 🔍 5. Reconnaissance

## 5.1 Network Discovery

The first stage consisted of identifying the target's exposed network services.

Network scanning was performed to determine which ports were accessible and which services were running.

The scan identified three relevant services:

| Port | Service | Detected Version |
|:---:|:---|:---|
| 21 | FTP | vsftpd 3.0.3 |
| 22 | SSH | OpenSSH 7.6p1 |
| 80 | HTTP | Apache 2.4.29 |

## 5.2 Initial Analysis

Each exposed service represented a potential entry point requiring further investigation.

**FTP — Port 21**

The FTP service was accessible and permitted anonymous connections. This configuration required further inspection because it could expose files without normal user authentication.

**SSH — Port 22**

The SSH service provided remote access to the Linux system. Its authentication security became relevant after information was discovered through FTP enumeration.

**HTTP — Port 80**

The Apache web server hosted the target website. The website and its publicly accessible resources were examined for potential information disclosure.

## 5.3 Reconnaissance Findings

The initial scan established the attack surface and identified the services requiring further enumeration.

The presence of FTP, SSH, and HTTP suggested several possible areas of investigation:

- Anonymous file access.
- Publicly exposed web resources.
- Authentication weaknesses.
- Information disclosure.

### 📷 Nmap Scan Results

<p align="center">
  <img src="./01-nmap-scan.png" width="90%" alt="Nmap scan results">
  <br>
  <em>Figure 1 — Network service discovery and version identification.</em>
</p>

---

# 🌐 6. Web Enumeration

## 6.1 Website Inspection

The HTTP service was accessed to inspect the content served by the Apache web server.

The website displayed Brooklyn Nine-Nine-related content and provided an initial indication that additional information might be concealed within publicly accessible resources.

During the inspection of the website's source code, a reference to **steganography** was discovered.

This was an important observation because it suggested that ordinary-looking media files could contain hidden information.

## 6.2 Image Discovery

A publicly accessible image named `brooklyn99.jpg` was identified.

Rather than treating the image as a simple website resource, it was considered a potential source of additional information.

The image was subsequently investigated during the separate steganography analysis.

## 6.3 Directory Enumeration

Web directory enumeration was also performed to identify additional accessible resources.

The initial enumeration did not reveal significant hidden directories.

However, the publicly accessible website resources and the reference to steganography provided useful leads for further investigation.

## 6.4 Web Enumeration Findings

The web investigation identified:

- A publicly accessible website.
- Information within the HTML source.
- A publicly accessible JPEG image.
- An indication that steganographic techniques might be relevant.

These observations demonstrated why inspecting both visible website content and underlying source code is important during web enumeration.

### 📷 Website Enumeration

<p align="center">
  <img src="./02-web-enumeration.png" width="90%" alt="Website enumeration">
  <br>
  <em>Figure 2 — Website inspection and identification of publicly accessible resources.</em>
</p>

---

# 📂 7. FTP Enumeration

## 7.1 Anonymous Access

The FTP service was investigated after its availability was identified during reconnaissance.

The service allowed anonymous access, meaning that files could be accessed without using a standard authenticated user account.

This represented a significant security concern because anonymous access can expose information that administrators may not intend to publish.

## 7.2 Information Disclosure

During the FTP investigation, a text file named `note_to_jake.txt` was discovered.

The file contained an internal message intended for another user.

The message provided information about a user account and indicated that its password security was potentially weak.

This discovery was particularly relevant because it connected the FTP investigation with the SSH service identified during reconnaissance.

## 7.3 Security Impact

The issue was not limited to anonymous file access.

The exposed message demonstrated how seemingly harmless internal information can help an attacker understand the target's user accounts and identify further areas for investigation.

The combination of:

- Anonymous FTP access.
- Internal information disclosure.
- A reference to an existing user account.
- An externally accessible SSH service.

Created a chain of weaknesses that increased the likelihood of unauthorized access.

### 📷 FTP Enumeration

<p align="center">
  <img src="./03-ftp-enumeration.png" width="90%" alt="FTP enumeration">
  <br>
  <em>Figure 3 — Anonymous FTP access and information disclosure investigation.</em>
</p>

---

# 🔑 8. Initial Access

## 8.1 Authentication Assessment

Following the information discovered during FTP enumeration, the SSH service became a relevant target for authentication security testing.

The investigation focused on whether the identified account was protected by sufficiently strong authentication controls.

The assessment identified weak credentials associated with the account.

This demonstrated how information disclosure and weak password security can combine to compromise a remote authentication service.

## 8.2 SSH Access

Successful authentication provided an initial foothold in the target Linux environment.

At this stage, access was limited to a standard user context rather than unrestricted administrative access.

This distinction is important in penetration testing: obtaining an initial shell does not automatically mean that the entire system has been compromised.

Further local enumeration is necessary to identify permissions, accessible resources, and possible privilege escalation paths.

## 8.3 Post-Access Enumeration

After obtaining initial access, the investigation focused on understanding the local environment.

The following areas were examined:

- Existing user accounts.
- Home directories.
- File ownership and permissions.
- Accessible user information.
- Sudo privileges.
- Potentially misconfigured system utilities.

The investigation also identified information belonging to another local user, demonstrating the importance of reviewing file permissions and access boundaries.

## 8.4 Initial Access Findings

The initial access phase demonstrated the combined impact of:

1. Information exposed through an unauthenticated service.
2. Weak account authentication.
3. An externally accessible remote login service.

Together, these weaknesses provided a path from external service enumeration to user-level access.

### 📷 Initial Access

<p align="center">
  <img src="./04-initial-access.png" width="90%" alt="Initial access">
  <br>
  <em>Figure 4 — SSH access and local user enumeration.</em>
</p>

---

# ⬆️ 9. Privilege Escalation

## 9.1 Local Privilege Enumeration

After obtaining standard user access, the next objective was to determine whether the current account had excessive permissions.

The system's sudo configuration was examined to identify commands that could be executed with elevated privileges.

This is an important stage of Linux penetration testing because incorrect sudo permissions can allow a standard user to perform administrative actions.

## 9.2 Sudo Misconfiguration

The investigation identified a particularly important configuration:

The user was allowed to execute the `less` utility through sudo without being prompted for a password.

`less` is normally used to display and navigate text files.

However, it is an interactive utility and can provide functionality beyond simple file viewing.

When an interactive program is executed with elevated privileges, its additional functionality may create an opportunity to escape the intended restrictions.

## 9.3 Security Impact

The unrestricted privileged execution of `less` represented a serious security weakness.

The issue was not that `less` itself was malicious.

The problem was the combination of:

- Elevated privileges.
- Interactive program functionality.
- Insufficient restrictions on permitted sudo commands.

The assessment confirmed that this configuration could be abused to obtain root-level access.

## 9.4 Privilege Escalation Lessons

This finding demonstrates why sudo permissions must be configured carefully.

Administrators should not assume that granting access to a single utility is automatically safe.

Interactive applications, editors, pagers, and other utilities may expose functionality that exceeds the intended permission boundary.

> 🚨 **Critical Security Finding**
>
> Allowing an unprivileged user to execute an unrestricted interactive utility with root privileges can result in complete system compromise.

### 📷 Privilege Escalation Investigation

<p align="center">
  <img src="./05-privilege-escalation.png" width="90%" alt="Privilege escalation investigation">
  <br>
  <em>Figure 5 — Sudo permissions and privilege escalation analysis.</em>
</p>

---

# 🖼️ 10. Steganography Investigation

## 10.1 Discovery

During web enumeration, the website source contained a reference to steganography.

A publicly accessible image named `brooklyn99.jpg` was also identified.

This suggested that the image might contain information that was not immediately visible through normal image viewing.

Steganography is a technique used to conceal information within another file, such as an image, audio file, or video.

Unlike encryption, which makes information unreadable without the correct key, steganography attempts to hide the existence of the information itself.

## 10.2 Image Analysis

The image was investigated using several tools:

| Tool | Investigation Purpose |
|:---|:---|
| ExifTool | Inspect image metadata |
| Steghide | Investigate concealed data |
| Stegseek | Analyze possible hidden content |
| Stegcracker | Perform additional steganography analysis |

The investigation indicated that the image contained concealed information.

Further analysis of the recovered material suggested that sensitive information could be exposed through the image.

## 10.3 Security Implications

This investigation highlighted an important security principle:

Publicly accessible files should not automatically be considered harmless.

Images may contain:

- Hidden files.
- Embedded messages.
- Metadata containing sensitive information.
- Concealed credentials or other data.

If sensitive information is embedded in a publicly accessible image, it may become an additional attack surface.

## 10.4 Relationship to the Primary Attack Path

The steganography investigation is documented as a separate analysis path.

It should not be confused with the primary attack chain, which was based on FTP information disclosure, weak SSH authentication, and a sudo misconfiguration.

The two investigations demonstrate different ways in which information exposure and poor security practices can affect a Linux environment.

### 📷 Steganography Investigation

<p align="center">
  <img src="./06-steganography.png" width="90%" alt="Steganography investigation">
  <br>
  <em>Figure 6 — Image metadata inspection and hidden-data investigation.</em>
</p>

---

# 📊 11. Attack Path Summary

The primary attack path can be summarized as follows:

<p align="center">
  <strong>Reconnaissance</strong>
  <br>⬇️<br>
  <strong>Exposed FTP, SSH and HTTP Services</strong>
  <br>⬇️<br>
  <strong>Anonymous FTP Access</strong>
  <br>⬇️<br>
  <strong>Internal Information Disclosure</strong>
  <br>⬇️<br>
  <strong>Weak SSH Authentication</strong>
  <br>⬇️<br>
  <strong>Initial User Access</strong>
  <br>⬇️<br>
  <strong>Sudo Misconfiguration</strong>
  <br>⬇️<br>
  <strong>Root-Level Access</strong>
</p>

### Primary Attack Chain

The main route demonstrated how several independent security weaknesses could be combined:

- Exposed FTP access provided information about a user.
- Weak authentication enabled initial remote access.
- Local privilege enumeration revealed excessive sudo permissions.
- The sudo misconfiguration enabled privilege escalation.

### Alternative Investigation

The separate steganography investigation focused on the publicly accessible JPEG image and the possibility of concealed information.

It provided an additional example of how publicly exposed resources can contain sensitive data.

---

# ⚠️ 12. Security Findings

The assessment identified the following security weaknesses.

| ID | Finding | Impact | Risk |
|:---:|:---|:---|:---:|
| F-01 | Anonymous FTP access enabled | Unauthorized access to exposed files | 🔴 High |
| F-02 | Internal information exposed through FTP | Disclosure of useful account information | 🟠 Medium |
| F-03 | Weak SSH authentication | Unauthorized account access | 🔴 High |
| F-04 | Insufficient protection against password guessing | Increased authentication compromise risk | 🔴 High |
| F-05 | Excessive sudo permissions for an interactive utility | Potential complete system compromise | 🔴 Critical |
| F-06 | Sensitive information potentially concealed in a public image | Information disclosure | 🟠 Medium |

<sub>Risk levels are indicative assessments for this educational lab and are not formal CVSS scores.</sub>

---

# 🛡️ 13. Remediation and Hardening

The following recommendations would help prevent similar vulnerabilities in a production Linux environment.

## 📂 FTP Security

- Disable anonymous FTP access unless explicitly required.
- Restrict file access to authorized users.
- Avoid storing internal notes or sensitive documents in public directories.
- Apply appropriate file and directory permissions.
- Monitor FTP authentication and access logs.

## 🔐 SSH Security

- Enforce strong and unique passwords.
- Prefer SSH key-based authentication.
- Consider multi-factor authentication.
- Implement rate limiting and tools such as Fail2Ban.
- Disable unnecessary remote accounts.
- Monitor failed authentication attempts.

## ⚙️ Linux Privilege Management

- Follow the principle of least privilege.
- Review sudo permissions regularly.
- Avoid granting unrestricted elevated access to interactive utilities.
- Monitor privileged command execution.
- Restrict access to sensitive system files.
- Separate administrative accounts from standard user accounts.

## 🌐 Web Server Security

- Review publicly accessible resources.
- Remove sensitive information from HTML comments.
- Avoid exposing internal files through the web root.
- Apply appropriate permissions to uploaded media.
- Keep web server software updated.
- Regularly review the website's public attack surface.

## 🖼️ File and Metadata Security

- Inspect files before publishing them.
- Remove unnecessary metadata.
- Avoid embedding credentials or confidential information in media.
- Review public images and documents for hidden content.
- Treat all externally accessible files as potential information disclosure sources.

---

# 📸 14. Evidence and Screenshots

The following screenshots document the main stages of the assessment.

| Screenshot | Description |
|:---|:---|
| `01-nmap-scan.png` | Network reconnaissance and service discovery |
| `02-web-enumeration.png` | Website and source inspection |
| `03-ftp-enumeration.png` | Anonymous FTP investigation |
| `04-initial-access.png` | Initial SSH access and user enumeration |
| `05-privilege-escalation.png` | Sudo permission analysis |
| `06-steganography.png` | Image and hidden-data investigation |

All screenshots are stored in the root directory of this repository and are embedded directly into the relevant sections of this README.

---

# 🧠 15. Lessons Learned

This exercise demonstrated how a successful compromise can result from the combination of several relatively simple security weaknesses.

### Technical Lessons

- Network reconnaissance is essential for identifying the exposed attack surface.
- Service enumeration can reveal misconfigurations that are not immediately obvious.
- Anonymous access should be carefully controlled.
- Information disclosure can provide useful context for further security testing.
- Weak authentication can undermine remote access security.
- Linux sudo permissions must be configured according to the principle of least privilege.
- Interactive utilities can introduce unexpected privilege escalation risks.
- Public media files can contain hidden information.

### Methodological Lessons

The assessment reinforced the importance of following a structured penetration testing methodology.

Rather than focusing on a single vulnerability, each stage of the investigation provided information that helped guide the next stage.

The relationship between reconnaissance, enumeration, initial access, and privilege escalation was particularly important.

### Defensive Lessons

The most effective way to reduce risk is to address the underlying security weaknesses rather than relying on a single protective measure.

Strong authentication, restricted service access, appropriate file permissions, and careful privilege management are essential components of Linux security.

---

# 🏁 Conclusion

The Brooklyn99 lab provided practical experience in Linux penetration testing and vulnerability analysis.

The assessment demonstrated how exposed services, information disclosure, weak authentication, and excessive sudo permissions can combine to compromise a system.

The separate steganography investigation also highlighted the importance of inspecting publicly accessible files for hidden information.

Overall, the exercise strengthened practical skills in:

- Network reconnaissance.
- Service enumeration.
- FTP and SSH security assessment.
- Linux user and permission analysis.
- Privilege escalation investigation.
- Steganography analysis.
- Vulnerability documentation.
- Security remediation.

This project represents a practical application of the penetration testing methodology studied during the Ironhack Cybersecurity Bootcamp.

---

<div align="center">

## 🔐 PROJECT COMPLETED

### Brooklyn99 — TryHackMe

<i>Learn · Enumerate · Analyze · Secure</i>

<br>

<img src="https://img.shields.io/badge/CYBERSECURITY-HANDS--ON-red?style=for-the-badge">
<img src="https://img.shields.io/badge/IRONHACK-PROJECT-black?style=for-the-badge">
<img src="https://img.shields.io/badge/LINUX-PENTESTING-orange?style=for-the-badge">

<br><br>

**Thank you for visiting this repository!**

</div>
