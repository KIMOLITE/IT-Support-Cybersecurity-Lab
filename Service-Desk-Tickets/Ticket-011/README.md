# Alert 011 — ALI-6312 | Suspicious Inbox Forwarding Rule

**Environment:** Security Simulator (simulated training; not production security work).  
**Affected user:** Justin Liu  
**Affected asset:** Simulated workstation SD1075  
**Severity:** High  
**Close code:** Escalated  
**Score:** 14 points; 16 points deducted for two unnecessary actions.

## Summary

A new mailbox inbox rule forwarded messages from an internal sender to an external address. The rule was investigated through Mailbox Audit, message trace, Identity & Access and Alert Console event correlation.

## Correct simulator response

- Reviewed the rule, message trace and identity events.
- Deleted the suspicious forwarding rule.
- Notified HR to verify whether the user authorized it.
- Closed the alert as **Escalated**.

The simulator's instructions required leaving the account, endpoint and mail provider unchanged after those actions.

## Over-response feedback

A password/MFA reset and session revocation were also performed. The simulator marked these as unnecessary for this scenario and deducted 16 points. This feedback is recorded honestly; the actions were not part of the intended playbook because no successful unauthorized sign-in was shown and HR verification was still required.

## Lessons

- Follow the exercise-specific response playbook when it is available.
- Failed sign-ins are evidence, not proof of successful compromise.
- Use HR/business-owner verification when authorization is uncertain.
- Select **Escalated** when the incident is real and an outside team must confirm authorization.

## Evidence

Detailed screenshots are preserved in the cumulative portfolio archive and embedded in the linked Notion case study. Sensitive email addresses, IP addresses and mailbox evidence are intentionally omitted from this public GitHub copy.

[Notion case study — Alert 011](https://app.notion.com/p/443e77dae5e081c2b89ef1a2817f70c1)

[Master Notion portfolio](https://app.notion.com/p/428e77dae5e0814eb930c1e1b47752d7)
