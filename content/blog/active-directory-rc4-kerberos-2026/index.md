+++
date = '2026-11-30'
draft = false
title = 'Active Directory after the July 2026 RC4 update'
summary = 'The July 2026 update made the new Kerberos default permanent. This guide shows how to find and remove RC4 use.'
categories = ['Active Directory', 'Security']
tags = ['kerberos', 'rc4', 'aes', 'service-accounts', 'splunk']
+++

The July 2026 Windows update made the new Kerberos default permanent. When a service account has no encryption setting, the Key Distribution Center (KDC) uses its default. The Windows default now permits only Advanced Encryption Standard (AES) for those service tickets. [Microsoft Support KB5073381](https://support.microsoft.com/en-us/topic/how-to-manage-kerberos-kdc-usage-of-rc4-for-service-account-ticket-issuance-changes-related-to-cve-2026-20833-1ebcda33-720a-4da8-93c1-b0496e1910dc)

A KDC that permits RC4 can still issue RC4 tickets in two cases. The service account can explicitly permit RC4. Or the account can use a KDC default that an administrator set to permit RC4.

## What changed in January, April, and July

| 2026 update | Change on a Windows domain controller (DC) |
| --- | --- |
| January 13 | Microsoft added KDC audit events and the temporary `RC4DefaultDisablementPhase` setting. Administrators could use the setting to start enforcement early. |
| April 14 | Microsoft made enforcement the default. The built-in value of `DefaultDomainSupportedEncTypes` changed to `0x18`. This value permits AES128 and AES256 with SHA-1. Administrators could still return to audit mode temporarily. |
| July 14 | The KDC stopped using `RC4DefaultDisablementPhase`. The KDC still uses explicit account and registry values within the limits of its Kerberos policy. |

In November 2022, Microsoft made AES the default for **session keys** when an account had no encryption setting. The 2026 update changes the default for **service tickets**. A service ticket can use RC4 at the same time that its session key uses AES. [Microsoft Support KB5021131](https://support.microsoft.com/en-us/topic/kb5021131-how-to-manage-the-kerberos-protocol-changes-related-to-cve-2022-37966-fd837ac3-cdec-4e76-a6ec-86e67501407d) · [July Windows release health announcement](https://learn.microsoft.com/en-us/windows/release-health/windows-message-center)

### Kerberos settings to check

1. Read `msDS-SupportedEncryptionTypes` on the target Active Directory (AD) object. If the value is empty or zero, check the KDC default. The account bitmask `0x18` (decimal 24) permits AES128 and AES256. The service also needs AES keys and software that can use them.
2. Read `DefaultDomainSupportedEncTypes` in `HKLM\SYSTEM\CurrentControlSet\Services\Kdc` on each DC. Compare the values. If a DC has an explicit setting that permits RC4, check for `Kdcsvc` event 205 in its System log.
3. Check **Network security: Configure encryption types allowed for Kerberos** on each DC. This policy controls which types the KDC can use. An exception on a service account requires a KDC that permits RC4. It also requires compatible settings and keys on the client and service. [Microsoft rollout guide](https://techcommunity.microsoft.com/blog/CoreInfrastructureandSecurityBlog/how-to-manage-rc4-hardening-%E2%80%93-definitive-guide/4515923) · [Windows Server Blog](https://www.microsoft.com/en-us/windows-server/blog/2025/12/03/beyond-rc4-for-windows-authentication/)

The value `0x18` has different meanings in AD and in event logs.

| Field | Value | Meaning |
| --- | --- | --- |
| AD account bitmask | `0x18` | AES128 and AES256 |
| Ticket encryption type | `0x18` | RC4-HMAC-EXP, the export version of RC4 |
| Ticket encryption type | `0x17` | RC4-HMAC |
| Ticket encryption type | `0x11` | AES128 with SHA-1 |
| Ticket encryption type | `0x12` | AES256 with SHA-1 |

[Microsoft Learn encryption tables](https://learn.microsoft.com/en-us/windows-server/security/kerberos/detect-remediate-rc4-kerberos)

### Ticket-granting tickets on Windows Server 2025

Windows Server 2025 DCs issue ticket-granting tickets (TGTs) with encryption types other than RC4. A client that can get a TGT with AES can still request an RC4 service ticket if policy permits it.

A device that needs RC4 for its own TGT has a different problem. Microsoft gives Windows Server 2003 and Windows XP as examples where an account exception can be insufficient. A device that needs a DC default with RC4 is a candidate for isolation or replacement. [Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/security/kerberos/detect-remediate-rc4-kerberos#limit-or-disable-rc4-usage) · [Microsoft rollout guide](https://techcommunity.microsoft.com/blog/CoreInfrastructureandSecurityBlog/how-to-manage-rc4-hardening-%E2%80%93-definitive-guide/4515923)

## Legacy devices and accounts with old passwords

An old account can support a current application. It can have an old password or an empty encryption setting. A new account can support a service that has an RC4-only keytab. The account creation date, password age, and service principal name (SPN) help identify accounts to test.

A client, service, appliance, or integration has a legacy dependency if it still requires RC4 after you check its software, settings, and keys. A fresh Kerberos exchange shows what the application can use.

### Checks for each symptom

| Symptom | Checks |
| --- | --- |
| The DC event shows that the service has no AES keys. | Check `pwdLastSet`. Change the password on a writable DC that supports AES. Wait for replication. Get a fresh ticket. |
| The service has AES keys, but event 4769 shows an RC4 ticket. | Check the AD account attribute. Check the KDC default on the DC that issued the ticket. Check the encryption types that the client advertised. |
| Event 4769 shows an AES ticket, but the application rejects it. | Check the keytab or key store on each service node. Check the key version number (KVNO). Check the principal name and SPN. Read the application logs. |
| The client advertises only RC4. | Check the client policy. Check the Kerberos library, configuration, and runtime. Check which encryption types the vendor supports. |

The KDC can have AES keys and issue an AES ticket to a service with an RC4-only keytab. The DC can record success when it issues the ticket. The service can then reject the ticket. A test transaction through the service and its aliases can show this problem. [Microsoft Support KB5073381](https://support.microsoft.com/en-us/topic/how-to-manage-kerberos-kdc-usage-of-rc4-for-service-account-ticket-issuance-changes-related-to-cve-2026-20833-1ebcda33-720a-4da8-93c1-b0496e1910dc) · [Microsoft Learn on Linux accounts and AES tickets](https://learn.microsoft.com/en-us/troubleshoot/windows-server/identity/linux-accounts-cannot-get-aes-tickets)

### When two password changes matter

Some accounts still have passwords from before their domain could generate AES keys. One password change on a DC that supports AES generates AES keys for the new password. The AES settings in Active Directory Users and Computers set the permitted types. A password change supplies the keys. [Microsoft Learn on accounts missing AES keys](https://learn.microsoft.com/en-us/windows-server/security/kerberos/detect-remediate-rc4-kerberos#a-user-account-is-using-rc4-because-it-doesnt-have-aes-sha1-keys)

1. Change the account password.
2. Wait for replication.
3. Make sure that the DC has the current AES keys.
4. Test the application with a fresh AES ticket.

Two password changes can replace both the current password and the immediately previous password. After the first change, the previous password is still the old one. After the second change, the first new password is the previous one. AD can also store older key records. Two rotations alone cannot prove that AD has removed all older key material or that Kerberos has stopped using RC4. [Microsoft Open Specifications on Kerberos stored credentials](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-samr/08cb3ca7-954b-45e3-902e-77512fe3ba8e)

If you need two password changes, use a different new secret for each change. Make sure that AD replication completes between changes. Update each service that uses the credential. If a service uses a keytab, install the correct keytab on each active and standby node at each cutover. Make sure that each service process loads the new keytab.

The `krbtgt` account has a separate two-reset procedure. Microsoft gives a wait time of 10 hours for the default maximum ticket lifetimes. If the lifetimes differ from the defaults, the wait must be longer than the configured maximum. [Microsoft's `krbtgt` reset procedure](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-reset-the-krbtgt-password) · [Event 4768 reference](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4768)

Use the Microsoft procedure to plan a `krbtgt` reset as a domain change. Make sure that the first reset replicates before you do the second reset. If an older DC issues an RC4 TGT, check `krbtgt` and the encryption types in the TGT exchange.

## Find RC4 events

1. Collect **Security** and **System** events from all DCs that handle production authentication. Include branch DCs and read-only domain controllers (RODCs).
2. Enable **Kerberos Authentication Service** audit events as specified in your collection policy.
3. Enable **Kerberos Service Ticket Operations** audit events as specified in your collection policy.
4. Make sure that the collectors can store the volume of events.
5. Select a time range that includes scheduled jobs, batch jobs, and recovery tests.

| Event | What to check |
| --- | --- |
| Security **4769** | Check the service, its security identifier (SID), the requester, the client IP address, and the status. Check the ticket encryption type and the session key encryption type separately. For issued RC4 tickets, start with successful events with `TicketEncryptionType=0x17`. Include `0x18` if your network can still issue export RC4 tickets. |
| Security **4768** | Check the encryption types for the TGT, session key, and pre-authentication. Use the account fields to identify the requester. Use the service fields to check `krbtgt`. Older event versions omit some fields. |
| System **201–209** from `Kdcsvc` | Event 205 shows an explicit KDC default that permits weak encryption. Event 208 shows an RC4-only client request under an AES-only setting. Event 209 shows missing AES keys on the target service under AES-only enforcement. The range also includes events from the earlier audit phase. |

The `Available Keys` field shows the keys that the DC has. The ticket and session key fields show the encryption that Kerberos used. On Windows Server 2022 and earlier, the event can show a processed supported-types value that differs from the AD attribute. An empty set of `Kdcsvc` warnings can still occur if an application rejects an AES ticket after the KDC issues it. [Microsoft Learn event fields](https://learn.microsoft.com/en-us/windows-server/security/kerberos/detect-remediate-rc4-kerberos#event-log-fields-for-rc4-usage) · [Event 4769 reference](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4769) · [Microsoft Support audit events](https://support.microsoft.com/en-us/topic/how-to-manage-kerberos-kdc-usage-of-rc4-for-service-account-ticket-issuance-changes-related-to-cve-2026-20833-1ebcda33-720a-4da8-93c1-b0496e1910dc)

### Tools for checks on a DC or client

- For one DC, open the logs in Event Viewer. You can also use `Get-WinEvent` with filters for log name, time, and event ID. Read the named XML `EventData` fields. These names let you read the same fields when the display language or field order changes.
- Use Microsoft's `Get-KerbEncryptionUsage.ps1` to find the encryption types in event logs. Use `List-AccountKeys.ps1` to find the available keys reported in those logs.
- Use Windows Event Forwarding to collect both logs in one location. Microsoft Sentinel or another security information and event management (SIEM) system can compare the same fields.
- On a test client, open a new connection to the service. Use `klist` to check the ticket. Confirm that the application used Kerberos. NTLM fallback can let the connection succeed when Kerberos fails. [Microsoft Kerberos-Crypto scripts](https://github.com/microsoft/Kerberos-Crypto) · [Microsoft AskDS on event collection](https://techcommunity.microsoft.com/blog/askds/so-you-think-you%E2%80%99re-ready-for-enforcing-aes-for-kerberos/4080124)

### Splunk search

The search uses XML Security events from DCs. It uses a Splunk Windows add-on that supplies `EventCode`. The example index is `wineventlog`. The `rex` commands read named fields from the XML.

The results group successful events by requester, service, and encryption type. The results also show the DCs that issued the tickets and the client IP addresses.

1. Set the index and source to the values for your Splunk data.
2. If the source also contains events from other hosts, use a DC host lookup to limit the results to DCs.
3. Run the search.

```spl
index=wineventlog source="XmlWinEventLog:Security" EventCode IN (4768, 4769) earliest=-30d
| rex field=_raw "<Data Name=[\"']Status[\"']>(?<kerb_status>[^<]+)</Data>"
| rex field=_raw "<Data Name=[\"']TicketEncryptionType[\"']>(?<ticket_type>[^<]+)</Data>"
| rex field=_raw "<Data Name=[\"']SessionKeyEncryptionType[\"']>(?<session_type>[^<]+)</Data>"
| rex field=_raw "<Data Name=[\"']PreAuthEncryptionType[\"']>(?<preauth_type>[^<]+)</Data>"
| rex field=_raw "<Data Name=[\"']TargetUserName[\"']>(?<requester>[^<]+)</Data>"
| rex field=_raw "<Data Name=[\"']TargetDomainName[\"']>(?<requester_realm>[^<]+)</Data>"
| rex field=_raw "<Data Name=[\"']ServiceName[\"']>(?<service>[^<]+)</Data>"
| rex field=_raw "<Data Name=[\"']ServiceSid[\"']>(?<service_sid>[^<]+)</Data>"
| rex field=_raw "<Data Name=[\"']IpAddress[\"']>(?<client_ip>[^<]+)</Data>"
| rex field=_raw "<Computer>(?<issuing_dc>[^<]+)</Computer>"
| eval ticket_type=lower(coalesce(ticket_type,"unavailable")),
    session_type=lower(coalesce(session_type,"unavailable")),
    preauth_type=lower(coalesce(preauth_type,"unavailable"))
| where match(lower(kerb_status), "^0x0+$")
    AND (in(ticket_type,"0x17","0x18") OR in(session_type,"0x17","0x18") OR in(preauth_type,"0x17","0x18"))
| eval requester=coalesce(requester,"unavailable"), requester_realm=coalesce(requester_realm,"unavailable"),
    service=coalesce(service,"unavailable"), service_sid=coalesce(service_sid,"unavailable"),
    issuing_dc=coalesce(issuing_dc,host)
| stats count as events min(_time) as first_seen max(_time) as last_seen
    values(issuing_dc) as domain_controllers values(client_ip) as clients
    by EventCode requester requester_realm service service_sid ticket_type session_type preauth_type
| convert ctime(first_seen) ctime(last_seen)
| sort 0 - events
```

#### Check the results

1. Find a raw 4769 event with ticket type `0x17` and session key type `0x12`. Make sure that the result shows the two values in separate columns.
2. If your source uses rendered text, use the fields from your source in place of the XML fields.
3. To make a list of services that use RC4, filter for event 4769 and check the ticket type. Match each service SID to an AD object. Find the owner of each SPN. Group the results by service and owner.
4. To check RC4 use in TGTs, session keys, or pre-authentication, use the applicable columns.
5. To find failures, run a separate search for Security status codes and System `Kdcsvc` events. This keeps failed requests out of the count of issued tickets.

Older event versions can show `unavailable` in some columns. [Microsoft 4768 XML schema](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4768) · [Microsoft 4769 XML schema](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4769) · [Splunk Security Content analytic](https://research.splunk.com/endpoint/7d90f334-a482-11ec-908c-acde48001122/)

## Kerberoasting risk

An authenticated domain account can usually request a service ticket for a registered SPN. The KDC encrypts part of the ticket with the service account's long-term key. An attacker can use that part to test password guesses offline. The guesses do not cause failed password attempts against the account.

The RC4 key uses a password hash without a salt or repeated hash calculations. This makes password guesses faster. AES increases the work necessary for each guess. A weak password can still let an attacker recover the credential. [Microsoft Security Blog on Kerberoasting](https://www.microsoft.com/en-us/security/blog/2024/10/11/microsofts-guidance-to-help-mitigate-kerberoasting/) · [Microsoft Learn RC4 guidance](https://learn.microsoft.com/en-us/windows-server/security/kerberos/detect-remediate-rc4-kerberos)

These request patterns can indicate Kerberoasting.

- A requester or client host that usually does not request tickets for the service.
- Many requests for different SPNs in a short time.
- RC4 requests for a service that usually uses AES.
- An unusual pattern of AES requests.

Compare the requests with identity and endpoint logs. Give high priority to a service account with broad access control lists (ACLs) or administrator rights. A person who gets the credential can use the rights of that account.

Network segmentation can limit where the service account can connect. A requester that can contact a shared KDC can still get a ticket without a connection to the service. [Microsoft Security Blog detection guidance](https://www.microsoft.com/en-us/security/blog/2024/10/11/microsofts-guidance-to-help-mitigate-kerberoasting/)

## Service account configuration and management

1. If the workload supports it, use a group managed service account (gMSA). For supported Windows Server 2025 workloads, also check whether you can use a delegated managed service account (dMSA).
2. Limit the hosts that can get the password for a gMSA.
3. Check the account encryption settings when you create the account.
4. Test the service with those settings.

A managed service account gives the workload a strong password that Windows manages automatically. [Microsoft Learn service account types](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-service-accounts) · [Microsoft gMSA management](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-managed-service-accounts/group-managed-service-accounts/getting-started-with-group-managed-service-accounts)

### Set the encryption types on the service account

For a user-based service identity that identity and access management (IAM) controls, set the AD encryption attribute when you create or migrate the identity.

1. Make sure that the account has AES keys.
2. Check the encryption types that the service and its clients support.
3. Check what the other bits in the current value do.
4. For a typical service that supports AES, set `msDS-SupportedEncryptionTypes` to `0x18` (decimal 24).
5. Record the expected value in the account configuration that IAM manages.
6. Set an alert for a change from the expected value.

An explicit AD value records which encryption types the service supports. It also prevents the account from taking a weaker default after a DC registry change. Windows and some appliances manage this attribute on their own computer accounts. Use the policy or vendor procedure for those accounts. [Microsoft Learn remediation scenarios](https://learn.microsoft.com/en-us/windows-server/security/kerberos/detect-remediate-rc4-kerberos#options-to-handle-rc4-usage) · [Microsoft service account governance](https://learn.microsoft.com/en-us/entra/architecture/service-accounts-govern-on-premises)

### Records and access for each service account

1. Record the owner, purpose, SPNs, privileges, permitted hosts, application environments, and location of the secret.
2. Record the password change and recovery procedures.
3. Where possible, use a different identity for each workload and environment.
4. If the service needs a password, use a long, unique password from a random password generator.
5. Store the password in an approved vault.
6. Limit who can get the password.
7. Test password changes across all nodes.
8. Give the account only the logon rights it needs.
9. Keep the account out of administrator groups.
10. Remove SPNs that no service uses.
11. Get the owner's approval before you disable or remove an account.
12. Compare `pwdLastSet` with the available keys and the encryption types in the events.

[Microsoft service account governance](https://learn.microsoft.com/en-us/entra/architecture/service-accounts-govern-on-premises) · [Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/2024/10/11/microsofts-guidance-to-help-mitigate-kerberoasting/)

## Remove RC4 from the domain

Install DC security updates throughout the work. Apply the policy that blocks RC4 on DCs after the services, computers, and shared authentication paths can use AES.

### 1. Users and service accounts

1. Record which accounts and services use RC4.
2. Match SPNs to AD objects and service owners.
3. If a user account has no AES keys, arrange a password change.
4. Test the user sign-in with a fresh TGT.
5. Test AES support in each service.
6. If a service needs new keys, change its password.
7. Update the keytabs or vault entries for that service.
8. Set the encryption types that you tested.
9. Get a fresh AES service ticket.
10. Make sure that the application completes a transaction with that ticket.
11. Test scheduled jobs, service restarts, aliases, failover nodes, and delegation.

### 2. Member computers and appliances

1. Test a Kerberos policy in an organizational unit (OU) with representative Windows servers and workstations.
2. Check the effective policy on those computers.
3. Check the account attributes in AD.
4. Check the machine account credentials.
5. Check the secure channel to the domain.
6. For network-attached storage (NAS), Linux, or other non-Windows members, use the vendor procedure for the device.
7. Test Kerberos when the computer is a client.
8. Test Kerberos when the computer is a server.

Supported Windows computers can write `msDS-SupportedEncryptionTypes` to AD from their own policy. [Microsoft Learn on computer account behavior](https://learn.microsoft.com/en-us/windows-server/security/kerberos/detect-remediate-rc4-kerberos#the-processed-msds-supportedencryptiontypes-value-doesnt-include-the-aes-sha1-bits)

#### NetApp ONTAP

1. List the Server Message Block (SMB) servers and storage virtual machines (SVMs). Include disaster recovery destinations.
2. Check the ONTAP version and current encryption settings.
3. Make sure that you have the AD permissions for the change.
4. Schedule the change to the SVM.
5. If SnapMirror does not preserve the identity, check the settings on the destination.
6. Get a fresh `cifs` service ticket.
7. Test SMB access with the names that clients use.

NetApp enables AES by default starting with ONTAP 9.13.1. ONTAP 9.12.1 and later use `-advertised-enc-types`. Earlier versions use `-is-aes-encryption-enabled`. The SVM changes its machine account password when you change its AES setting. [NetApp ONTAP SMB Kerberos documentation](https://docs.netapp.com/us-en/ontap/smb-admin/enable-disable-aes-encryption-kerberos-task.html)

#### Dell PowerScale / Isilon OneFS

1. List the AD providers and access zones.
2. Find the computer accounts and SPNs for the SmartConnect names and SMB aliases.
3. If you use Network File System (NFS) with Kerberos, list its principals and keytabs.
4. Check AES support for your OneFS version with Dell.
5. Use the Dell procedure to update the credentials.
6. Get a fresh service ticket.
7. Test the access zones, names, client types, and failover paths that you use.

Check the software version, keys, and configuration on each cluster. [Dell OneFS SPN guidance](https://www.dell.com/support/kbdoc/en-us/000026636/onefs-service-principal-names-for-kerberos-authentication?lang=en) · [Dell OneFS Kerberos protocol guidance](https://www.dell.com/en-us/infohub/articles/dell-powerscale-integrating-onefs-with-kerberos-environment-for-protocols)

### 3. Shared authentication paths

1. Check `krbtgt`, DC health, and replication. Include RODCs.
2. Test referrals across domains and external trusts.
3. Test service delegation.
4. Test hybrid sign-in and recovery procedures.
5. Test applications from different AD sites with fresh tickets.
6. Assign an owner to each remaining use of RC4.
7. Record how the owner will remove or isolate that use of RC4.
8. If the workload depends on a batch cycle or recovery exercise, include it in the test.

[Microsoft rollout guide](https://techcommunity.microsoft.com/blog/CoreInfrastructureandSecurityBlog/how-to-manage-rc4-hardening-%E2%80%93-definitive-guide/4515923) · [Microsoft trust troubleshooting](https://learn.microsoft.com/en-us/troubleshoot/windows-server/windows-security/unsupported-etype-error-accessing-trusted-domain)

### 4. Domain controllers

After you remove or isolate the remaining RC4 dependencies, apply the Kerberos policy to the DCs.

1. Prepare a recovery plan for the Group Policy Object (GPO) change.
2. Make sure that administrator access works.
3. In the DC GPO, open **Computer Configuration → Windows Settings → Security Settings → Local Policies → Security Options**.
4. Open **Network security: Configure encryption types allowed for Kerberos**.
5. Select the required AES types.
6. Clear the RC4 option.
7. Check for explicit `DefaultDomainSupportedEncTypes` settings on the DCs.
8. Remove or correct settings that permit RC4.
9. Test the policy on a small group of DCs.
10. Record which DC handles each test.
11. Apply the tested policy to the other DCs in stages.
12. Check the effective policy on all writable DCs and RODCs.
13. Test production workflows with fresh AES tickets.
14. Check for new Kerberos failures during the change.
15. Check for unexpected NTLM use.
16. Make sure that no successful RC4 events occur during a full workload cycle.

The KDC default controls the types for accounts that use the default. The DC policy controls which types the KDC can use, including for accounts with explicit settings. DCs with different policies can give different results for the same test. [Microsoft Learn on limiting or disabling RC4](https://learn.microsoft.com/en-us/windows-server/security/kerberos/detect-remediate-rc4-kerberos#limit-or-disable-rc4-usage) · [Windows Server security baseline discussion](https://www.microsoft.com/en-us/windows-server/blog/2025/12/03/beyond-rc4-for-windows-authentication/)

## Keep services that still require RC4 isolated

A dedicated service account can keep a service available with an account exception. The KDC, client, and service must all support the exception. The KDC default can still permit only AES for the other accounts.

| Account value | What it permits |
| --- | --- |
| `0x24` | RC4 service tickets with AES session keys. Microsoft gives this option for affected services that can use AES session keys. |
| `0x1C` | RC4, AES128, and AES256. Microsoft gives this option for services that need RC4 for some clients. |

An RC4 default on the DCs permits RC4 for accounts that use that default. This increases exposure to CVE-2026-20833. [Microsoft Support KB5073381](https://support.microsoft.com/en-us/topic/how-to-manage-kerberos-kdc-usage-of-rc4-for-service-account-ticket-issuance-changes-related-to-cve-2026-20833-1ebcda33-720a-4da8-93c1-b0496e1910dc) · [Microsoft rollout guide](https://techcommunity.microsoft.com/blog/CoreInfrastructureandSecurityBlog/how-to-manage-rc4-hardening-%E2%80%93-definitive-guide/4515923)

1. Test the ticket encryption type with the actual client.
2. Test the session key encryption type with the actual client.
3. Give each exception an owner and a review or expiration date.
4. Record the plan and funding to replace the dependency.

### Network and AD isolation

1. Isolate the legacy service and the clients that need it.
2. Permit only the network connections that the service requires.
3. Use a restricted administrator access path.
4. If the application supports a gateway, use a modern connection for clients.
5. Use separate service identities for the isolated backend.

A service that needs a legacy KDC or a broad RC4 default can use a separate AD forest with no trust to production. That forest needs separate administration. A domain in the production forest shares its security boundary. Subnets and OUs can limit access and policy scope. Production accounts that can reach the same KDC can still request tickets. [Microsoft AD DS forest design models](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/forest-design-models) · [Microsoft Security Blog on Kerberoasting](https://www.microsoft.com/en-us/security/blog/2024/10/11/microsofts-guidance-to-help-mitigate-kerberoasting/)

### Account protections and monitoring

1. Use a long password from a random password generator.
2. Change the password as often as the platform permits.
3. Remove unnecessary privileges and delegation.
4. Keep production administrator credentials out of the isolated environment.
5. Set an alert for RC4 tickets from unexpected requesters or client hosts.
6. Set an alert for unexpected changes to the encryption attribute.
7. Set an alert for use of the service account on other hosts.

A successful file share connection or batch job shows that the service is available. The credential remains at risk while the KDC can issue an RC4 ticket for that account.

## Reports from Reddit

- One administrator reported a failure with the AWS Private CA connector and AES. The connector needed the same uppercase and lowercase letters as the account name in AD. The July discussion also included organizations that resolved their problems in April. [r/activedirectory July rollout thread](https://www.reddit.com/r/activedirectory/comments/1uz3bvg/rc4_change_anyone_get_stung/)
- One team found RC4 settings in application configuration files, including files for SAP BusinessObjects. Kerberos library settings and double-hop connections are possible sources of RC4 use. [r/activedirectory April rollout thread](https://www.reddit.com/r/activedirectory/comments/1rd1gq2/kerberos_encryption_changes_coming_in_april_aes/)
- Several administrators saw AES keys in their inventory and RC4 tickets in event 4769. Some saw RC4 tickets without any new System events. An SPN inventory can include user accounts, computer accounts, and managed service accounts. The service data in the ticket events helps identify these accounts. [RC4 with AES keys present](https://www.reddit.com/r/activedirectory/comments/1qchr51/rc4_vs_aes_in_kerberos_listaccountkeysps1_shows/) · [Missing System audit events](https://www.reddit.com/r/sysadmin/comments/1qwh1d4/kerberos_event_ids_201209_not_appearing_in_system/) · [SPN inventory discussion](https://www.reddit.com/r/activedirectory/comments/1rwgqt2/how_to_avoid_impact_of_kerberos_aes_hardening/)
- Microsoft Entra Seamless SSO uses the `AZUREADSSOACC$` account. If this account uses RC4, follow the Microsoft key rollover procedure before you change the account to AES. This sequence prevents interruption to Seamless SSO. [r/sysadmin remediation order discussion](https://www.reddit.com/r/sysadmin/comments/1w8utmu/rc4_remediation_which_order/) · [Microsoft Entra Seamless SSO encryption guidance](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-sso-how-it-works)

## Further reading

**Microsoft Learn, Support, and Security Response Center**

- [Detect and remediate RC4 usage in Kerberos](https://learn.microsoft.com/en-us/windows-server/security/kerberos/detect-remediate-rc4-kerberos)
- [KB5073381 rollout phases, audit events, and exception behavior](https://support.microsoft.com/en-us/topic/how-to-manage-kerberos-kdc-usage-of-rc4-for-service-account-ticket-issuance-changes-related-to-cve-2026-20833-1ebcda33-720a-4da8-93c1-b0496e1910dc) · [CVE-2026-20833](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-20833) · [Windows release health announcements](https://learn.microsoft.com/en-us/windows/release-health/windows-message-center)
- [KB5021131 on the November 2022 Kerberos changes](https://support.microsoft.com/en-us/topic/kb5021131-how-to-manage-the-kerberos-protocol-changes-related-to-cve-2022-37966-fd837ac3-cdec-4e76-a6ec-86e67501407d) · [Kerberos and KDC registry settings](https://learn.microsoft.com/en-us/troubleshoot/windows-server/windows-security/kerberos-protocol-registry-kdc-configuration-keys) · [Kerberos encryption types policy](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/network-security-configure-encryption-types-allowed-for-kerberos)
- [Event 4768](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4768) · [Event 4769](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4769) · [Audit Kerberos Service Ticket Operations](https://learn.microsoft.com/windows/security/threat-protection/auditing/audit-kerberos-service-ticket-operations)
- [Kerberos stored key format](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-samr/08cb3ca7-954b-45e3-902e-77512fe3ba8e) · [Resetting `krbtgt` in forest recovery](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-reset-the-krbtgt-password)
- [Windows Server service accounts](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-service-accounts) · [Manage gMSAs](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-managed-service-accounts/group-managed-service-accounts/getting-started-with-group-managed-service-accounts) · [Govern on-premises service accounts](https://learn.microsoft.com/en-us/entra/architecture/service-accounts-govern-on-premises)
- [Troubleshoot Linux accounts that cannot get AES tickets](https://learn.microsoft.com/en-us/troubleshoot/windows-server/identity/linux-accounts-cannot-get-aes-tickets) · [Troubleshoot unsupported encryption types across trusts](https://learn.microsoft.com/en-us/troubleshoot/windows-server/windows-security/unsupported-etype-error-accessing-trusted-domain) · [AD DS forest design models](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/forest-design-models) · [Microsoft Entra Seamless SSO encryption guidance](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-sso-how-it-works) · [Seamless SSO key rollover procedure](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-sso-faq)

**Microsoft blogs and tooling**

- [Windows Server Blog on moving beyond RC4](https://www.microsoft.com/en-us/windows-server/blog/2025/12/03/beyond-rc4-for-windows-authentication/) · [Microsoft Security Blog on mitigating Kerberoasting](https://www.microsoft.com/en-us/security/blog/2024/10/11/microsofts-guidance-to-help-mitigate-kerberoasting/)
- [What changed with the January update](https://techcommunity.microsoft.com/blog/CoreInfrastructureandSecurityBlog/what-changed-in-rc4-with-the-january-2026-windows-update-and-why-it-is-important/4504732) · [How to manage RC4 hardening](https://techcommunity.microsoft.com/blog/CoreInfrastructureandSecurityBlog/how-to-manage-rc4-hardening-%E2%80%93-definitive-guide/4515923) · [Decrypting the selection of supported Kerberos encryption types](https://techcommunity.microsoft.com/blog/coreinfrastructureandsecurityblog/decrypting-the-selection-of-supported-kerberos-encryption-types/1628797)
- [AskDS on getting ready to enforce AES](https://techcommunity.microsoft.com/blog/askds/so-you-think-you%E2%80%99re-ready-for-enforcing-aes-for-kerberos/4080124) · [Microsoft Kerberos-Crypto PowerShell tools](https://github.com/microsoft/Kerberos-Crypto)

**Vendor documentation and community reading**

- [NetApp ONTAP SMB Kerberos AES configuration](https://docs.netapp.com/us-en/ontap/smb-admin/enable-disable-aes-encryption-kerberos-task.html) · [Dell OneFS Kerberos and SPNs](https://www.dell.com/support/kbdoc/en-us/000026636/onefs-service-principal-names-for-kerberos-authentication?lang=en) · [Dell OneFS Kerberos protocol guidance](https://www.dell.com/en-us/infohub/articles/dell-powerscale-integrating-onefs-with-kerberos-environment-for-protocols) · [Splunk's 4769 RC4 analytic](https://research.splunk.com/endpoint/7d90f334-a482-11ec-908c-acde48001122/) · [Splunk's rex command reference](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/10.2/search-commands/rex)
- [Boyd Gerber on the April and July rollout phases, on LinkedIn](https://www.linkedin.com/posts/boydgerberdns_rc4-rivest-cipher-4-is-on-the-way-out-activity-7473089141379887104-raAu) · [Michael Roberts on auditing and documenting RC4, on LinkedIn](https://www.linkedin.com/posts/michaelroberts69288319_how-to-manage-kerberos-kdc-usage-of-rc4-for-activity-7482804842285907968-ZkQL) · [David Alonso Dominguez sharing the Windows Server Blog, on LinkedIn](https://www.linkedin.com/posts/david-alonso-dominguez_beyond-rc4-for-windows-authentication-microsoft-activity-7421828102940516352-X2pR)
- [July rollout experiences](https://www.reddit.com/r/activedirectory/comments/1uz3bvg/rc4_change_anyone_get_stung/) · [April rollout experiences](https://www.reddit.com/r/activedirectory/comments/1rd1gq2/kerberos_encryption_changes_coming_in_april_aes/) · [Remediation order and vendor dependencies](https://www.reddit.com/r/sysadmin/comments/1w8utmu/rc4_remediation_which_order/) · [RC4 with AES keys present](https://www.reddit.com/r/activedirectory/comments/1qchr51/rc4_vs_aes_in_kerberos_listaccountkeysps1_shows/) · [Missing System audit events](https://www.reddit.com/r/sysadmin/comments/1qwh1d4/kerberos_event_ids_201209_not_appearing_in_system/) · [SPN inventory discussion](https://www.reddit.com/r/activedirectory/comments/1rwgqt2/how_to_avoid_impact_of_kerberos_aes_hardening/)
