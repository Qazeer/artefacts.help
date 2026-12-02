---
title: Windows - ETW - Authentication - Active Directory Domain Services (Domain Controllers)
summary: 'For authentication attempts from a source host to an Active Directory domain-joined destination host (which is not a Domain Controller).\n\nMain events:\n\nEvent ID 4624: "An account was successfully logged on", with LogonType 3 (only for a remote interactive logon on a domain-joined destination host).\n\nEvent ID 4776: "The domain controller attempted to validate the credentials for an account", for NTLM authentication.\n\nEvent 4768: "A Kerberos authentication ticket (TGT) was requested" and 4769: "A Kerberos service ticket was requested", for Kerberos ticket requests and usage.\n\nEvent 4771: "Kerberos pre-authentication failed", for authentication failures over Kerberos.'
keywords: Security, Authentication, Active Directory, Domain Services, Domain Controllers, domain-joined, NTLM, 4776, Kerberos, TGT, TGS, ST, 4768, 4769, 4771, pre-authentication
tags:
  - windows_etw
  - windows_lateral_movement
  - windows_active_directory
location: 'Channel: Security.\nEvents: 4776, 4768, 4769, 4771, 4624, 4625.'
last_updated: 2024-01-02
sidebar: sidebar
permalink: windows_etw_authentication_dc_host.html
folder: windows
---

### Overview

| Channel | Conditions | Events |
|---------|------------|--------|
| `Security` | Default configuration. <br><br> For `NTLM` successful or failed authentication attempts. | Event `4776: The domain controller attempted to validate the credentials for an account`. <br><br> *If the `Error Code` in the `Status` field is not equal to `0x0`, the authentication failed (for instance, `0xC000006A` for a wrong password or `0xC0000064` for a non-existent account). The event is associated with the computer from which the logon attempt originated and does not identify the target service. This event is also logged for non-Domain Controllers, on the target computer, for logon attempts with local `SAM` accounts.* |
| `Security` | Default configuration. <br><br> For `Kerberos` ticket requests and usage. | If the user has not already retrieved a `TGT` during the session opening on the source host: <br><br> Event `4768: A Kerberos authentication ticket (TGT) was requested`. <br><br> *If the `Result Code` field is not equal to `0x0`, the request failed (for instance, `0x6` for a non-existent account or `0x12` for a disabled, expired, or locked out account). However, no `4768` event is logged for failed pre-authentications (such as a wrong password, `0x18`), with `4771` events being logged instead.* <br><br> Event `4769: A Kerberos service ticket was requested`. <br><br> *The `ServiceName` and `ServiceSid` fields indicate the service the `service ticket` is requested for. However, for lateral movement, the service and service `SID` are often set to the destination machine account, with no information on the actual service targeted (`RPC`, `CIFS`, etc.).* |
| `Security` | Default configuration. <br><br> For `Kerberos` failed authentication attempts. | Event `4771: Kerberos pre-authentication failed`. <br><br> *For authentication failures over Kerberos (for instance, in case of password spraying or brute-force attacks over Kerberos).* |
| `Security` | Default configuration. <br><br> As part of an interactive session opening. | Event [`4624: An account was successfully logged on`](./etw_authentication_dst_host.md#security-event-id-4624), with `LogonType` `3` (for the user opening the session on the remote destination). |
| `Security` | Default configuration. | Event `4625: An account failed to log on`. <br><br> *For authentication failures over NTLM.* |

### Domain Controller specifics: authentication versus interactive session opening

**As the Domain Controllers only handle the authentication and do not open a
login session in this scenario, no `4624` or `4625` events will be logged.**

**However, for a remote interactive logon on a domain-joined destination host,
a `4624` event of LogonType `3` (and `4768` + `4769` events) will be logged on
a Domain Controller** (potentially different from the one that processed the
authentication from the source host) originating from the destination host (as
part of the interactive session opening process).
