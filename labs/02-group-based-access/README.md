
# Lab 02 - Group-Based Access

## Project Overview

Building on the identity provisioning work I completed in Lab 1, I worked through a scenario involving group-based access management within Microsoft Entra ID.

The focus of this lab was to establish a more manageable approach to access administration by organizing users into security groups rather than managing access individually.

## Lab Environment

- **Identity Platform:** Microsoft Entra ID
- **Licensing Tier:** Entra ID Free
- **Identity Type:** Cloud-only
- **Status:** Complete

## Business Requirements

Westbridge Identity Services needed a centralized way to manage access to resources intended for employees within its Security department.

Following James Carter's department change from IT to Security in Lab 1, the organization needed a way to incorporate his identity into its group-based access management structure.

## Project Goals

- Establish a security group for the Security department.
- Implement assigned group membership.
- Reduce reliance on individual access assignments.
- Verify group membership from both the group and user perspectives.
- Understand the relationship between group membership and resource authorization.

## Engineering Decisions

I chose to use a security group rather than a Microsoft 365 group because the business requirement was centered around access management, not collaboration.

I also chose assigned membership, which allowed me to explicitly control who was added to the group. There may be a preference to leverage dynamic membership, but that wasn't available under the Entra ID Free licensing tier used during this lab.

Managing access through security groups makes more sense to me from an administrative standpoint, particularly as an organization grows. Rather than managing resource permissions separately for every employee, administrators can assign permissions to a group and manage access through its membership.

## Technical Implementation

### Security Group Configuration

I created a security group within Microsoft Entra ID using the following configuration:

| Attribute | Configuration |
| --- | --- |
| Group Name | SG-WIS-Security |
| Group Type | Security |
| Membership Type | Assigned |
| Source | Cloud |
| Description | Security group for managing access to approved Westbridge Identity Services security resources. |

![Security group overview](screenshots/01-group-overview.png)

*Figure 1 - Security group configuration following successful creation.*

### Group Membership Assignment

Using the identity I provisioned in Lab 1, I added James Carter as a direct member of SG-WIS-Security.

This established his membership within the Security department's access management group without requiring changes to his existing identity.

![Security group members](screenshots/02-group-members.png)

*Figure 2 - James Carter listed as a direct member of SG-WIS-Security.*

## Validation and Testing

After adding James to the security group, I verified the membership from two locations within Microsoft Entra ID:

- The security group's Members page.
- James Carter's individual Groups page.

I wanted to confirm that the membership was reflected on both sides rather than relying solely on the initial assignment.

![User group membership verification](screenshots/03-user-membership-verification.png)

*Figure 3 - Group membership verified from James Carter's user profile.*

## Troubleshooting and Remediation

One of the scenarios I worked through involved a user who was successfully added to a security group but was still unable to access an intended application.

Rather than immediately removing and re-adding the user, I considered whether the group itself had been granted access to the application.

I reviewed the application assignments associated with SG-WIS-Security and confirmed that no applications had been assigned to the group.

![Group application assignments](screenshots/04-application-assignments.png)

*Figure 4 - No application assignments associated with SG-WIS-Security.*

This reinforced an important distinction: being a member of a security group does not automatically grant access to a resource. The group must also have the appropriate permissions or application assignments.

Although I verified the group's application assignment state, the application access issue itself was a hypothetical troubleshooting scenario.

## Testing Limitations

- No enterprise applications were assigned to the security group during this lab.
- Application-level access was not functionally tested.
- Dynamic group membership was not implemented under the existing licensing tier.
- Group-based Azure resource authorization was explored separately in Lab 4.

## Successes and Achievements

- Successfully created a cloud-based security group.
- Added an existing employee identity as a direct group member.
- Verified membership from both the group and user perspectives.
- Confirmed the group's application assignment state.
- Established a security group that could be used for future access assignments.

## Lessons Learned

- Group membership and resource authorization are two separate configurations.
- Security groups provide a more scalable approach to access management than individual permission assignments.
- When troubleshooting access issues, verifying group membership is only one part of the process. The permissions associated with the group also need to be reviewed.
- Accurate employee attributes become increasingly important when transitioning from assigned to dynamic group membership.

## Recommendations for Improvement

- Explore dynamic group membership based on employee attributes after upgrading the Entra ID licensing tier.
- Implement group-based access to enterprise applications.
- Establish group ownership and periodic membership reviews.
- Explore automated group membership management using Microsoft Graph and PowerShell.
