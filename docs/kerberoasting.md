# 🔥 Kerberoasting Lab: Attack → Detect → Defend

![MITRE](https://img.shields.io/badge/MITRE-T1558.003-red) ![SIEM](https://img.shields.io/badge/SIEM-Splunk-orange) ![Lab](https://img.shields.io/badge/Lab-Isolated-blue)

> **In one line:** I stole a service ticket like an attacker, caught it in Splunk, then made it far harder to crack.

## 🤔 What is Kerberoasting?
Any domain user can ask for a "ticket" to use a service. Part of that ticket is locked with the service account's password. An attacker can take it away and try to guess the password offline.

## 🗺️ The story

```mermaid
flowchart LR
    A["🐉 Kali<br/>testuser"] -->|1. Asks for ticket| B["🏰 Domain Controller"]
    B -->|2. Returns ticket| A
    B -->|3. Logs Event 4769| C["🔍 Splunk"]
```

| 🖥️ Machine | Role |
|---|---|
| Kali (192.168.1.128) | Attacker |
| Windows Server 2019 (192.168.1.10) | Domain controller, kirtij.com |
| Splunk | Log monitoring |

**Target:** `svc_sql`, a service account I made weak on purpose.

## ⚔️ 1. Attack

```bash
impacket-GetUserSPNs kirtij.com/testuser -dc-ip 192.168.1.10 -request
```

I got an RC4 ticket (`$krb5tgs$23$`). I did not try to crack it.

![Attack](../screenshots/kerberoast-attack.png)

## 🔍 2. Detect

```
index=endpoint EventCode=4769 Service_Name="svc_sql"
| table _time, Account_Name, Service_Name, Client_Address, Ticket_Encryption_Type
```

![Detection](../screenshots/kerberoast-detection.png)

## 🛡️ 3. Defend
I switched `svc_sql` to AES encryption and gave it a long random password.

| | ❌ Before (14:02) | ✅ After (14:32) |
|---|---|---|
| Encryption | RC4 (`0x17`) | AES-256 (`0x12`) |
| Password | Weak | Long and random |
| Cracking | Much easier | Impractical |

![After hardening](../screenshots/kerberoast-after-hardening.png)

## 💡 What I learned
- The attack **still works** after hardening. The ticket is just far harder to crack.
- A rule that only looks for RC4 **would miss** the second attempt.
- Better detection: watch for one user requesting tickets for many service accounts quickly.

## 🚨 If this were a real alert
1. **Check:** does this user and computer normally use that service?
2. **Contain:** if not, isolate the computer and reset the user's password.
3. **Reset:** change the service account's password.
4. **Hunt:** look for unusual logons by the service account.

## 🔒 Prevention
- Use group Managed Service Accounts where possible
- Give service accounts long random passwords and only the access they need
- Disable RC4 after checking applications support AES

*Performed on 29 December 2026 in my own isolated lab.*
