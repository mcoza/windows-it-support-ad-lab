# 07 — Employee Offboarding and Access Revocation

**Status: Planned — exercises and evidence not yet completed.**

## Scenario
The fictional employee onboarded in Lab 03 leaves the organization. A simulated authorized request specifies the account, effective time and data retention requirements.

## Assignments
1. Review the employee's account, group memberships, assigned device and departmental data access. Record the authorized scope.
2. Disable the AD account and remove approved-to-revoke memberships. Preserve the account and business data unless the scenario explicitly authorizes deletion.
3. Address active access as appropriate: sign out the test session and verify a fresh authentication attempt and new share connection are denied. Note that disabling an AD account does not necessarily terminate every existing session immediately.
4. Update the asset record and document return/reassignment of the simulated workstation. Do not wipe real data.
5. Record any unresolved access or retention concerns and escalate them to the appropriate simulated owner.

## Evidence to capture
- Sanitized offboarding request, before/after account and membership state.
- Failed fresh sign-in/access verification and updated asset record.
- Ticket closure with retention and escalation notes.

## Completion criteria
The former employee cannot obtain new authorized access, assigned resources are accounted for, and required business data is preserved. Explain the limitations of the verification. No enterprise identity governance platform is needed.
