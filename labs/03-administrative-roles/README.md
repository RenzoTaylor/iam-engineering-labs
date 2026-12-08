
# Lab 03 - Administrative Roles

## Overview

In this lab, I focused on delegating administrative access within Microsoft Entra ID without granting more permissions than necessary. Building on the identity and security group established in the previous labs, I assigned a built-in administrative role to James Carter and tested what he could and could not do with that role.

## Business Requirement

Westbridge Identity Services needs to delegate routine identity support responsibilities to a member of its Security department. James Carter needs the ability to assist users with password resets without receiving broader administrative permissions that are unrelated to his responsibilities.

The objective was to provide the necessary administrative access while maintaining least privilege and separation of duties.

## Lab Environment

| Component | Configuration |
|---|---|
| Identity Platform | Microsoft Entra ID |
| Licensing | Entra ID Free |
| Test Identity | James Carter |
| Administrative Role | Helpdesk Administrator |
| Assignment Type | Direct |
| Assignment Scope | Directory |
| Test Account | Student 1 |

## Engineering Decision

I selected the built-in Helpdesk Administrator role rather than assigning a broader role such as User Administrator or Global Administrator.

Before assigning the role, I reviewed the available administrative roles, their descriptions, and their underlying permissions. Helpdesk Administrator supported the required password reset functionality without granting full control over user accounts or the directory.

![Administrative role comparison](screenshots/01-administrative-role-comparison.png)

I also reviewed the role's documented restrictions to understand which accounts James would be authorized to perform password resets against.

![Helpdesk Administrator role description](screenshots/02-helpdesk-role-description.png)

Reviewing the underlying permissions was important because a role's name alone does not necessarily provide a complete understanding of what it allows.

![Helpdesk Administrator permissions](screenshots/03-helpdesk-role-permissions.png)

## Implementation

I assigned the Helpdesk Administrator role directly to James Carter at the directory level.

![Helpdesk Administrator role assignment](screenshots/04-helpdesk-role-assignment.png)

After completing the assignment, I verified the configuration from James's assigned directory roles to confirm that the correct built-in role had been applied.

![User role assignment verification](screenshots/05-user-role-verification.png)

## Functional Validation

Rather than relying solely on the role assignment as evidence that the configuration worked, I signed in as James Carter and tested the delegated permissions.

### Password Reset

I selected Student 1 as the test account and confirmed that the account did not have any assigned administrative roles.

![Non-administrative test account](screenshots/06-non-admin-user-verification.png)

While signed in as James, I initiated a password reset for Student 1.

![Password reset initiation](screenshots/07-password-reset-initiation.png)

Microsoft Entra ID confirmed that the password was successfully reset, demonstrating that James could perform the required support function.

![Successful password reset](screenshots/08-password-reset-success.png)

### Administrative Restrictions

I also checked whether James could create new internal user accounts. The Create new user option was disabled, which was consistent with the intended separation of administrative responsibilities.

![User creation restriction](screenshots/09-user-creation-restriction.png)

This demonstrated that James could perform the required password reset function without being granted broader user provisioning capabilities.

## Troubleshooting

### Password Reset for a Privileged Account

To further investigate the boundaries of the Helpdesk Administrator role, I attempted to reset the password of an account assigned the Global Administrator role.

![Global Administrator role verification](screenshots/10-global-admin-role-verification.png)

The password reset could not be performed. However, the message returned by Microsoft Entra ID indicated that the account was managed externally rather than explicitly identifying insufficient administrative permissions as the cause.

![Externally managed account restriction](screenshots/11-external-password-reset-restriction.png)

Instead of assuming that the restriction was caused by James's assigned role, I investigated the target account's identity configuration.

The account was classified as a Member within the directory, but its sign-in identifiers showed a federated identity with MicrosoftAccount as the issuer.

![Federated identity verification](screenshots/12-federated-identity-verification.png)

This helped me identify an important distinction between administrative authorization and authentication authority. An account can hold administrative permissions within Microsoft Entra ID while having its credentials managed by an external identity provider.

### Resolution

I determined that assigning additional administrative permissions to James was not an appropriate solution. The password reset restriction was related to where the target account's credentials were managed.

I retained the existing Helpdesk Administrator assignment. Password recovery for the externally managed account would need to follow the appropriate account recovery process.

## Validation Results

| Validation Activity | Result |
|---|---|
| Helpdesk Administrator role assignment | Verified |
| Direct directory-level assignment | Verified |
| Sign-in as delegated administrator | Successful |
| Password reset for a non-administrator | Successful |
| Internal user creation restriction | Observed |
| External credential management restriction | Confirmed |
| Federated identity issuer | Verified |
| Role-based password reset restriction against a Global Administrator | Not independently validated |

## Testing Limitations

Although the Helpdesk Administrator role documentation identifies restrictions on resetting passwords for privileged accounts, the Global Administrator account used during testing was externally managed.

As a result, the test did not independently validate the role-based restriction against a cloud-managed Global Administrator account.

This lab was completed using Microsoft Entra ID Free, so Privileged Identity Management (PIM), eligible role assignments, and time-based privilege activation were not implemented.

## Lessons Learned

One of my main takeaways from this lab was the importance of understanding the permissions behind an administrative role rather than relying on its name or description alone.

The password reset troubleshooting scenario also reinforced that an unsuccessful administrative action does not automatically indicate a permissions issue. Understanding how an identity authenticates and where its credentials are managed is just as important when determining the cause of an access-related issue.

This lab also introduced the concept of standing administrative privileges through direct role assignments, but as I expand my lab environment to include Microsoft Entra ID P2, I plan to build on this implementation by exploring Privileged Identity Management (PIM), eligible role assignments, and just-in-time administrative access.

## Status

Complete
