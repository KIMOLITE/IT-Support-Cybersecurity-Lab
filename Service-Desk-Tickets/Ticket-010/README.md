# Ticket 010 — INC969901 | Employee Promotion and Management Access

**Environment:** Service Desk Simulator (simulated IT support practical training; not paid employment or production administration).  
**Date documented:** 27 December 2026  
**Requester / affected account:** Ivana Petrova (`ipetrova`), Engineering, remote  
**Priority:** High | **Category:** IAM / access modification (employee promotion)  
**Status:** Closed (technician-reported); directory change and functional access confirmed.

## Business request and impact

Ivana reported an immediate promotion to department head and required access to budget reports, purchase request approvals, and team management tools. Pending purchases and team approvals were blocked because she only had standard department access. The ticket specifically requested membership in `Management` and reported HR confirmation by email and department VP approval.

## Authorization and security assessment

The technician asked Ivana to identify the HR email sender so approval could be independently verified. She stated that she did not have the sender's name handy; the simulator did not support further verification. The requested permissions were implemented within the simulator only. **HR and VP approval were reported, not independently verified.**

In a real organization, do not grant additional access until HR, an authorized manager or an approved IAM workflow independently confirms the promotion, identity, effective date, and exact entitlements through a trusted channel. If verification is unavailable, hold or escalate the request. This helps mitigate impersonation, social engineering, compromised-account requests, unauthorized privilege escalation and excessive access.

## Actions performed

1. Reviewed ticket details and business impact; attempted to identify the HR approver using Company Chat.
2. Opened the simulator's AD-style Directory, searched for Ivana, and inspected her profile. Existing title displayed as Backend Developer and department as Engineering. No profile fields were changed.
3. Opened Groups and reviewed existing memberships. `Management` was missing.
4. Added only the `Management` group, preserving all existing group memberships. The interface showed the default removal setting of Never; the before/after screenshots confirm membership, not an expiry timestamp.
5. Reopened/inspected the Groups view to verify the resulting membership.
6. Asked Ivana to sign out and sign back in to refresh access and confirm all three required capabilities.
7. Ivana replied that she could access budget reports, approve purchase requests and use team management tools.
8. Entered the resolution notes in the ticket and closed it (technician reported).

## Group membership comparison

| Group | Before | After |
|---|---|---|
| Domain Users | Member | Member |
| Engineering | Member | Member |
| CodeRepo-Access | Member | Member |
| VPN-Users | Member | Member |
| Management | Not assigned | Added |

## Resolution and verification

**Confirmed:** Management group was absent initially and present after the change, all four existing memberships were retained, and the employee confirmed the three requested business functions worked. The technician reported that the ticket was closed after entering the resolution note.

**Evidence limits:** No final Closed-status screenshot was supplied. Actual sign-out/sign-in was requested, not separately witnessed. The technician did not independently test the underlying applications or ACLs, verify official HR/VP approval, or review the predecessor's entitlements. No changes to the employee's title, manager, password, MFA or administrator roles were demonstrated. The missing group is the observed access gap; exact underlying resource permissions were not audited.

## Security concepts and lessons learned

- Joiner–Mover–Leaver (JML): role change / promotion (Mover), rather than a new account or department transfer.
- Role-based access control (RBAC): group membership used to grant the requested business role.
- Least privilege: add the specifically requested group rather than cloning the previous manager's full access; preserve existing access in this simulation, but review old entitlements and segregation of duties for the new role in production.
- Independent authorization and identity verification are critical before any elevated entitlement change.
- Compare before/after configuration and obtain user confirmation; document the limitations rather than claiming unperformed tests.

## Tools and CV-relevant skills

Simulator ticketing system, AD-style Directory (profile and security groups), Company Chat, identity lifecycle management, access provisioning, RBAC, least privilege, access validation, social-engineering awareness, audit-ready documentation.

**CV-ready (simulation):** Practiced an IAM mover workflow by reviewing an employee's group memberships, assigning role-aligned Management access, preserving existing memberships, and validating access through end-user confirmation; identified and documented the authorization-verification limitation.

## Full case study and evidence

[Notion case study — Ticket 010 (five embedded screenshots)](https://app.notion.com/p/443e77dae5e0814f9d20d653a4192885)

[Master Notion portfolio](https://app.notion.com/p/428e77dae5e0814eb930c1e1b47752d7)
