# 03 — Employee Onboarding and Access

**Status: Planned — exercises and evidence not yet completed.**

## Scenario
A new employee joins a department and needs to sign in to CLIENT1 and access a departmental share on MBR-SRV01. Use fictional identities and the existing domain. A simulated manager approves access; the technician must not grant administrative rights by default.

## Assignments
1. Create or reuse a fictional employee in the appropriate OU. Set an initial password and require change at first sign-in.
2. Create a departmental security group, provision an SMB share on the member server, and grant the group appropriate share and NTFS access. Do not expose the share outside the lab.
3. Assign the employee to the approved group. Test sign-in and the ability to read/write an allowed file as the employee.
4. Test a second account without membership to confirm unauthorized access is denied. Record an access request and its approval, assignment and verification.

## Evidence to capture
- Sanitized request and approval, user/group details, share and NTFS settings.
- Actual successful and denied access tests; note the account used and relevant effective permissions.
- Short ticket closure with outcome and any remaining limitations.

## Completion criteria
A standard user can perform approved work but cannot access the restricted resource without authorization. Explain why group membership, share permissions and NTFS permissions matter. No complex RBAC design or privileged access architecture is required.

## Role boundary
IT support: provision approved access and verify it. Junior sysadmin: create and maintain a simple share and group configuration under an established policy.
