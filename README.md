# SBT-DF203 Lab 4: SMTP Email Traffic Forensics

![Kali Linux](https://img.shields.io/badge/Platform-Kali%20Linux-557C94)
![Tool](https://img.shields.io/badge/Tools-Wireshark%20%7C%20tshark-1679A7)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

> Digital forensic analysis of an authenticated SMTP email transaction recovered from a network packet capture.

| Case detail | Information |
|---|---|
| Case identifier | SBT-DF203-Lab4-AdekunleOgunyemi |
| Examiner | Adekunle Ogunyemi |
| Course | SBT-DF203: Basic Networking Skills for Digital Forensics |
| Evidence type | Network packet capture (`smtp.pcap`) |
| Report date | September 15, 2026 |

---

## Table of Contents

1. [Overview](#overview)
2. [Scope and Authority](#scope-and-authority)
3. [Tools Used](#tools-used)
4. [Repository Structure](#repository-structure)
5. [Evidence Handling](#evidence-handling)
6. [SMTP Traffic Inventory](#smtp-traffic-inventory)
7. [Command and Response Analysis](#command-and-response-analysis)
8. [Authentication Analysis](#authentication-analysis)
9. [Email Reconstruction](#email-reconstruction)
10. [Encryption Assessment](#encryption-assessment)
11. [Limitations](#limitations)
12. [Conclusion and Recommendations](#conclusion-and-recommendations)
13. [Core Competencies](#core-competencies)
14. [Academic Integrity](#academic-integrity)

---

## Overview

I examined a supplied training capture to reconstruct an SMTP email transaction, assess its authentication exchange and identify the participating systems.

**Key findings**

- The client at `10.10.1.4` authenticated to an Exim 4.69 server using `AUTH LOGIN`.
- Authentication succeeded (`235`), and the server accepted the envelope sender and recipient.
- The server offered `STARTTLS`, but the client did not use it.
- Credentials and message headers were recoverable from the unencrypted session.

## Scope and Authority

**Objectives**

1. Identify SMTP traffic and analyse commands and responses.
2. Examine authentication and decode Base64 values.
3. Reconstruct the email transaction.
4. Extract network metadata and identify the client, server and mail service.

**Authority:** Analysis was conducted for coursework in an authorised Kali Linux virtual machine, using only the supplied capture.

## Tools Used

- Kali Linux
- Wireshark
- tshark
- Python 3
- sha256sum

## Repository Structure

```text
SBT-DF203-Lab4/
├── README.md
├── evidence/
├── working/
├── exported/
├── reports/
├── screenshots/
└── scripts/
```

![Case folder structure](screenshots/01_folder_structure.png)
*Screenshot 1: Case folder structure*

## Evidence Handling

The original `smtp.pcap` was preserved and all analysis was performed on a working copy.

```bash
cp --preserve=timestamps evidence/smtp.pcap working/smtp_working.pcap
```

![Working copy creation](screenshots/02_working_copy.png)
*Screenshot 2: Creating the working copy*

## SMTP Traffic Inventory

| Item | Value |
|---|---|
| Client | `10.10.1.4:1470` |
| Server | `74.53.140.153:25` |
| Client address reported by server | `122.162.143.157` |
| Server hostname | `xc90.websitewelcome.com` |
| Server software | Exim 4.69 |
| TCP stream | 0 |
| Packet count | 60 |

The difference between `10.10.1.4` (private) and `122.162.143.157` (public) is consistent with the client being behind NAT.

## Command and Response Analysis

| Command | Purpose |
|---|---|
| `EHLO GP` | Client identification |
| `AUTH LOGIN` | Authentication request |
| `MAIL FROM` | Envelope sender |
| `RCPT TO` | Envelope recipient |
| `DATA` | Start of message content |
| `QUIT` | Session termination |

| Code | Meaning |
|---|---|
| 220 | Service ready |
| 250 | Request accepted |
| 334 | Authentication prompt |
| 235 | Authentication succeeded |
| 354 | Start message input |

![SMTP conversation](screenshots/03_tcp_stream.png)
*Screenshot 3: Follow TCP Stream view of the SMTP session (credentials redacted)*

## Authentication Analysis

The username and password were sent as Base64 values with `AUTH LOGIN`. The values were decoded offline using Python. The server responded `235 Authentication succeeded`.

| Item | Redacted value |
|---|---|
| Username | `g********@patriots.in` |
| Password | `p********3` |

Base64 is an encoding, not encryption. Anyone able to capture this traffic could recover the credentials.

## Email Reconstruction

| Field | Value |
|---|---|
| Envelope sender | `g********@patriots.in` |
| Envelope recipient | `r********@yahoo.co.in` |
| Subject | SMTP |
| Date | Mon, 5 Oct 2009 11:36:07 +0530 |
| MIME type | `multipart/mixed` |
| Mail client (X-Mailer) | Microsoft Office Outlook 12.0 |

The server accepted both addresses and prompted for the message with response `354`.

## Encryption Assessment

The server advertised `STARTTLS`, but the client did not use it. It proceeded directly to `AUTH LOGIN`, leaving the credentials and message headers readable in the capture.

## Limitations

- Findings are limited to the contents of the packet capture.
- This write-up covers message headers only, not the body or any attachments.
- Missing packets could affect full message reconstruction.
- Header values such as sender and date are supplied by the client and do not by themselves prove who sent the message.

## Conclusion and Recommendations

The capture shows an authenticated SMTP submission to an Exim 4.69 server without transport encryption.

- Require TLS before allowing authentication.
- Change any credentials exposed in cleartext.
- Preserve original captures and analyse working copies.
- Treat recovered credentials as confidential evidence.

## Core Competencies

I applied the following skills in this investigation:

- SMTP protocol analysis with Wireshark and tshark
- TCP stream reconstruction
- Base64 decoding
- Email header examination
- Evidence handling and redaction of sensitive data

## Academic Integrity

This lab was completed in an authorised environment. The supplied evidence was preserved and no third-party system was targeted.

**Disclaimer:** Published for educational purposes only. Credentials and personal identifiers have been redacted.
