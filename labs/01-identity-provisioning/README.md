
# Lab 01 — Identity Provisioning

## Project Overview

For this lab, I worked through an employee onboarding scenario for Westbridge Identity Services. The focus was on provisioning a cloud-based identity in Microsoft Entra ID while ensuring that the employee was not granted unnecessary access during the onboarding process.

## Lab Environment

- **Identity Platform:** Microsoft Entra ID
- **Licensing Tier:** Entra ID Free
- **Identity Type:** Cloud-only
- **Status:** Complete

## Business Requirements

Westbridge Identity Services submitted an onboarding request for four new employees across different departments.

| Employee | Department | Position |
| --- | --- | --- |
| James Carter | IT | Systems Administrator |
| Sarah Mitchell | Finance | Financial Analyst |
| Emily Rodriguez | HR | HR Specialist |
| David Thompson | Security | Security Analyst |

For the hands-on portion of this lab, I focused on provisioning James Carter's identity.

## Project Goals

- Provision an employee identity in Microsoft Entra ID.
- Configure the appropriate employee profile attributes.
- Apply the principle of least privilege during onboarding.
- Verify the identity configuration.
- Address discrepancies in employee profile information.

## Engineering Decisions

Although James was being onboarded as a systems administrator, his job title alone did not justify assigning him administrative privileges within Entra ID.

I chose to provision James as a standard member without assigning any administrative roles. Any elevated access would need to be based on his actual responsibilities and approved access requirements.

I also chose to provision his identity before configuring group memberships or resource access. This allowed me to establish and verify the identity before moving on to access assignments.

## Technical Implementation

I created James as a cloud-only member within Microsoft Entra ID and configured the following attributes based on the onboarding request.

| Attribute | Configuration |
| --- | --- |
| Display Name | James Carter |
| User Type | Member |
| Account Status | Enabled |
| Job Title | System Administrator |
| Company | Westbridge Identity Services |
| Department | IT |
| Employee ID | WIS-1001 |
| Employee Type | Employee |
| Usage Location | United States |
| On-Premises Synchronization | No |
| Administrative Roles | None |
| Group Memberships | None |
| Assigned Licenses | None |

The usage location was configured to support future license assignments if required.

**Initial Identity Configuration**

![James Carter - Initial identity configuration](screenshots/01-user-overview.png)

**Employee Profile Attributes**

![James Carter - Employee profile attributes](screenshots/02-user-properties.png)

## Troubleshooting and Remediation

During the lab, I worked through a scenario in which James's department needed to be corrected from IT to Security.

Rather than recreating the account, I updated the department attribute on his existing identity.

This also highlighted the importance of maintaining accurate employee attributes, particularly in environments where department information may be used to determine dynamic group membership or automated access assignments.

**Department Attribute Correction**

![Updated department attribute](screenshots/03-department-update.png)

The department attribute was updated from IT to Security without recreating the identity.

## Validation and Testing

I reviewed James's identity configuration in Microsoft Entra ID and verified the following:

- The account was created as an enabled, cloud-only member.
- The employee profile attributes were configured.
- The department attribute reflected the updated department.
- No administrative roles were assigned during initial provisioning.
- No group memberships or licenses were assigned during initial provisioning.

## Testing Limitations

The remaining three employees were part of the business scenario but were not provisioned as part of this lab.

Automated provisioning, dynamic group membership, and application access were outside the scope of this implementation.

## Successes and Achievements

- Successfully provisioned a cloud-based employee identity.
- Configured and verified employee profile attributes.
- Corrected an employee attribute without recreating the identity.
- Maintained least privilege throughout the initial provisioning process.

## Lessons Learned

- An employee's job title does not automatically determine their administrative access requirements.
- Accurate identity attributes become increasingly important when access assignments are automated.
- Identity provisioning and access assignment are separate activities, even though they are both part of the employee onboarding process.
- Usage location should be considered during provisioning when future license assignments are anticipated.

## Recommendations for Improvement

- Explore bulk user provisioning using Microsoft Graph and PowerShell.
- Explore automated group membership based on employee attributes.
- Incorporate approval-based access assignments into the onboarding process.
- Expand the onboarding process to include employee transfers and offboarding.
