Kerberoasting: Attack, Detection and Hardening (T1558.003)

Performed on 29 December 2026 in an isolated home lab.

Setup
Domain controller: Windows Server 2019 (kirtij.com, 192.168.1.10)
Attacker: Kali Linux (192.168.1.128) with Impacket
Target: svc_sql, a deliberately weak service account with an SPN, set to RC4
Logging: Kerberos Service Ticket Operations auditing (Event ID 4769) sent to Splunk
Attack

Using an ordinary domain user:

impacket-GetUserSPNs kirtij.com/testuser -dc-ip 192.168.1.10 -request

The DC returned an RC4 service ticket ($krb5tgs$23$). I did not attempt to crack it.

Attack

Detection
index=endpoint EventCode=4769 Service_Name="svc_sql"
| table _time, Account_Name, Service_Name, Client_Address, Ticket_Encryption_Type

Detection, before and after

Hardening
Restricted svc_sql to AES (msDS-SupportedEncryptionTypes = 24)
Reset it to a long random password
Time	Encryption type	Hash prefix
14:02 (before)	0x17 (RC4)	$krb5tgs$23$
14:32 (after)	0x12 (AES-256)	$krb5tgs$18$

Attack after hardening

Limitations
The account can still be Kerberoasted. A long random password makes cracking impractical.
An RC4-only rule would miss the AES request.
The query above watches one account. Wider detection should look for one user requesting tickets for many service accounts in a short time.
How I would respond to a real alert
Confirm whether the requesting user and source host normally use that service.
If not, isolate the source host and reset the requesting user's password.
Reset the targeted service account's password.
Check for later logons by the service account from unexpected hosts.
Prevention
Use group Managed Service Accounts where possible
Give service accounts long random passwords and least privilege
Disable RC4 after checking that applications support AES
