
# Lab 02 — Group-Based Access

## Project Overview

Building on the identity provisioning work completed in Lab 1, I wanted to explore how access could be managed through security groups rather than assigning permissions to individual users.

For this lab, I focused on establishing a security group within Microsoft Entra ID that could be used to manage access to approved security resources at Westbridge Identity Services.

## Lab Environment

- **Identity Platform:** Microsoft Entra ID
- **Licensing Tier:** Entra ID Free
- **Membership Type:** Assigned
- **Status:** Complete

## Business Requirements

Westbridge Identity Services needed a centralized way to manage access to security-related resources.

Rather than managing access individually for each employee, the organization needed an approach that would make granting, reviewing, and removing access more manageable as the organization grows.

## Project Goals

- Implement group-based access management within Microsoft Entra ID.
- Determine the appropriate group type and membership method.
- Configure and verify security group membership.
- Understand the relationship between group membership and resource access.
- Investigate potential causes of group-based access issues.

## Engineering Decisions

I chose to use a security group rather than a Microsoft 365 group because the business requirement was centered around access management, not collaboration.

I also chose assigned membership because access to security resources should be based on approved access requirements rather than automatically granted based on an employee's department or job title.

This approach allows administrators to control who is added to the group and manage future resource assignments at the group level rather than individually.

## Technical Implementation

I created a security group within Microsoft Entra ID using the following configuration:

| Attribute | Configuration |
| --- | --- |
| Group Name | SG-WIS-Security |
| Group Type | Security |
| Membership Type | Assigned |
| Description | Security group for managing access to approved Westbridge Identity Services security resources. |
| Member | James Carter |

I added James Carter, the identity provisioned in Lab 1, to the security group.

The group was established as a means of managing future access assignments. No enterprise applications or resource permissions were assigned to the group during this lab.

## Troubleshooting and Remediation

While reviewing the relationship between group membership and application access, I explored the enterprise applications associated with the group.

One important distinction I made during this lab was that adding a user to a security group does not automatically grant access to a resource. The group itself must be assigned the appropriate permissions or application access.

If a user is unable to access a resource despite being a member of the appropriate security group, I would verify both the user's membership and the group's access assignments before making any changes to the user's individual permissions.

## Validation and Testing

I verified the group membership from two different perspectives within Microsoft Entra ID:

- Reviewed the security group's membership and confirmed that James Carter was listed as a member.
- Reviewed James Carter's group memberships and confirmed that SG-WIS-Security was listed.

This confirmed that the group membership was successfully configured.

## Testing Limitations

Although the security group and its membership were successfully configured, no enterprise application was assigned to the group during this lab.

As a result, application-level access was not tested. The scope of this implementation was limited to security group configuration and membership verification.

## Successes and Achievements

- Successfully created a security group for managing access to security resources.
- Configured assigned group membership.
- Verified group membership from both the user and group perspectives.
- Established a security group that could be used for future access assignments.

## Lessons Learned

- Security groups and Microsoft 365 groups serve different purposes.
- Group membership alone does not grant access to a resource.
- Group-based access management reduces the need to manage individual permission assignments.
- Troubleshooting access issues requires reviewing both group membership and the permissions assigned to the group.

## Recommendations for Improvement

- Explore dynamic group membership and attribute-based access assignments.
- Implement group-based access to enterprise applications.
- Incorporate periodic access reviews to ensure group membership remains appropriate.
- Explore automated group membership management using Microsoft Graph and PowerShell.
