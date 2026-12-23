---
title: Windows - ETW - Users and security groups operations
summary: 'For user account and security group operations, such as user object creation or modification, and security group membership updates.\n\nMain events:\n\nChannel: Security.\nEvent ID 4720: "A user account was created".\nEvent ID 4724: "An attempt was made to reset an account''s password".\nEvent ID 4738: "A user account was changed".\nEvent ID 4732: "A member was added to a security-enabled local group".'
keywords: ''
tags:
  - windows_etw
  - windows_system_information
  - windows_local_persistence
location: 'Channel: Security.\nEvents: 4720, 4722, 4723, 4724, 4728, 4729, 4731, 4732, 4733, 4738, 4756, 4757.'
last_updated: 2024-01-21
sidebar: sidebar
permalink: windows_etw_users_and_groups.html
folder: windows
---

### User operations Windows events

| Channel | Conditions | Events |
|---------|------------|--------|
| `Security` | Default configuration. | Event `4720: A user account was created`. <br><br> Logged whenever a user account is created (local accounts, as well as domain accounts on domain controllers). <br><br> Information of interest: <br> - Domain, username, and `Logon ID` of the account that created the user. <br> - Domain, `SamAccountName`, `SID`, `UserPrincipalName`, `PrimaryGroupId`, and other user object properties of the created user. <br><br> Legacy: <br> Event `624: User Account Created`. |
| `Security` | Default configuration. | Event `4722: A user account was enabled`. <br><br> Always logged after an event `4720`. <br><br> Information of interest: <br> - Domain, username, and `Logon ID` of the account that enabled the user. <br> - Domain, username, and `SID` of the enabled user. <br><br> Legacy: <br> Event `626: User Account Enabled`. |
| `Security` | Default configuration for success. <br><br> Failures logged only if `Audit User Account Management` is set to `(Success), Failure`. | Event `4723: An attempt was made to change an account's password`. <br><br> Logged as a success (`Audit Success`) if the user successfully changed the target user's password (which requires entering the target user's current password). <br><br> Otherwise reported as a failure (`Audit Failure`) if failures are logged and an error occurred (wrong current password given, new password fails to meet the password policy, etc.). <br><br> Information of interest: <br> - Domain, username, and `Logon ID` of the user that performed the password change. <br> - Domain, username, and `SID` of the target user whose password was changed. <br><br> Legacy: <br> Event `627: Change Password Attempt`. |
| `Security` | Default configuration for success. <br><br> Failures logged only if `Audit User Account Management` is set to `(Success), Failure`. | Event `4724: An attempt was made to reset an account's password`. <br><br> Logged as a success (`Audit Success`) if the user successfully reset the target user's password (which requires elevated rights for local accounts). <br><br> Otherwise reported as a failure (`Audit Failure`) if failures are logged and the new password failed to meet the password policy. A failure event is NOT generated if the user gets an `Access Denied` error while attempting the password reset. <br><br> Information of interest: <br> - Domain, username, and `Logon ID` of the user that performed the password reset. <br> - Domain, username, and `SID` of the target user whose password was reset. <br><br> Legacy: <br> Event `628: User Account password set`. |
| `Security` | Default configuration. | Event `4738: A user account was changed`. <br><br> Logged whenever a user object attribute is modified. For each change, a separate `4738` event will be generated. <br><br> Only a subset of attributes is displayed/logged in the event. If a change is made to an attribute that is not listed in the event, an event `4738` will be generated with all listed fields set to `-`. <br><br> The `security descriptor`, and thus the `Discretionary Access Control List` (`DACL`), of a user is not listed in the `4738` event. An update to an account's `DACL` will thus generate an event `4738` with all listed attributes set to `-`, making it impossible to detect the `DACL` update through this event alone. <br><br> In case of a password change, the timestamp update of the `PasswordLastSet` field will be logged in the event. <br><br> Information of interest: <br> - Domain, username, and `Logon ID` of the user that performed the property change. <br> - Domain, username, and `SID` of the target user whose attribute was updated. <br><br> Legacy: <br> Event `642: User Account Changed`. |

### Security group operations Windows events

| Channel | Conditions | Events |
|---------|------------|--------|
| `Security` | Default configuration. | Event `4731: A security-enabled local group was created`. <br><br> Logged whenever a new local security group is created. <br><br> Information of interest: <br> - Domain, username, and `Logon ID` of the user that created the group. <br> - Domain, name, `SamAccountName`, and `SID` of the created group. <br><br> Legacy: <br> Event `635: Security Enabled Local Group Created`. |
| `Security` | Default configuration. | Event `4732: A member was added to a security-enabled local group`. <br><br> Logged whenever an account is added to a local/domain local security group. This event is not logged for addition to global/universal security groups in a domain. <br><br> Information of interest: <br> - Domain, username, and `Logon ID` of the user that performed the action. <br> - Target group's name, domain, and `SID`. <br> - `SID` (`MemberSid`) and distinguished name (`MemberName`) of the added member. The `MemberName` field is typically set to `-` for local (non-domain) users. <br><br> Legacy: <br> Event `636: Security Enabled Local Group Member Added`. |
| `Security` | Default configuration. | Event `4733: A member was removed from a security-enabled local group`. <br><br> Logged whenever an account is removed from a local/domain local security group. This event is not logged for removal from global/universal security groups in a domain. <br><br> Information of interest: <br> - Domain, username, and `Logon ID` of the user that performed the action. <br> - Target group's name, domain, and `SID`.<br> - `SID` (`MemberSid`) and distinguished name (`MemberName`) of the removed member. The `MemberName` field is typically set to `-` for local (non-domain) users. <br><br> Legacy: <br> Event `637: Security Enabled Local Group Member Removed`. |
| `Security` | Default configuration. <br><br> Logged only on domain controllers, as global/universal groups are domain objects (except for the local `None` global group). <br><br> Same audit configuration as the event `4732` (`Audit Security Group Management` subcategory), enabled by default. | Event `4728: A member was added to a security-enabled global group`. <br> Event `4756: A member was added to a security-enabled universal group`. <br><br> Logged whenever an account is added to a global or universal security group. Same fields as the event `4732`. <br><br> Information of interest: <br> - Domain, username, and `Logon ID` of the user that performed the action. <br> - Target group's name, domain, and `SID`. <br> - Distinguished name (`MemberName`) and `SID` (`MemberSid`) of the added member. <br><br> The event `4728` is also logged on non domain controllers systems (workstations and servers) upon the creation of a local account, as the account is added to the local `None` global group (`<COMPUTERNAME>\None`, `SID` `<MACHINE_SID>-513`). <br><br> Legacy: <br> Event `632: Security Enabled Global Group Member Added`. <br> Event `660: Security Enabled Universal Group Member Added`. |
| `Security` | Default configuration. <br><br> Logged only on domain controllers, as global/universal groups are domain objects. <br><br> Same audit configuration as the event `4733` (`Audit Security Group Management` subcategory), enabled by | Event `4729: A member was removed from a security-enabled global group`. <br> Event `4757: A member was removed from a security-enabled universal group`. <br><br> Logged whenever an account is removed from a global or universal security group. Same fields as the event `4733`. <br><br> Information of interest: <br> - Domain, username, and `Logon ID` of the user that performed the action. <br> - Target group's name, domain, and `SID`. <br> - Distinguished name (`MemberName`) and `SID` (`MemberSid`) of the removed member. <br><br> Legacy: <br> Event `633: Security Enabled Global Group Member Removed`. <br> Event `661: Security Enabled Universal Group Member Removed`. |

### References

  - [4720(S): A user account was created](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4720)

  - [4722(S): A user account was enabled](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4722)

  - [4723(S, F): An attempt was made to change an account's password](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4723)

  - [4724(S, F): An attempt was made to reset an account's password](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4724)

  - [4738(S): A user account was changed](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4738)

  - [4731(S): A security-enabled local group was created](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4731)

  - [4732(S): A member was added to a security-enabled local group](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4732)

  - [4733(S): A member was removed from a security-enabled local group](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4733)

  - [Audit Security Group Management](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/audit-security-group-management)

  - [Microsoft - Appendix L: Events to Monitor](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/appendix-l--events-to-monitor)