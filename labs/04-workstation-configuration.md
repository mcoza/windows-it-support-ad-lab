# 04 — Workstation Provisioning and Configuration

**Status: Planned — exercises and evidence not yet completed.**

## Scenario
CLIENT1 is domain-joined but needs to be ready for routine employee use. Use the existing workstation; do not rebuild the domain. The Windows 10 VM is a legacy lab endpoint, not a recommendation for unsupported production use.

## Assignments
1. Record a simple asset entry: hostname, OS version, assigned fictional user, relevant network settings and update status.
2. Install an ordinary approved application from a trusted source; verify it launches under a standard account.
3. Configure one scoped workstation policy and one scoped user policy in Group Policy. Use harmless settings; test with a lab OU rather than applying changes domain-wide.
4. Verify application and scope using appropriate Windows tools (for example, gpresult). Test what happens for a user or computer outside the intended scope.
5. Establish an authorized remote administration or assistance session in the isolated lab, verify connectivity, then close the session. Do not expose RDP to the internet.

## Evidence to capture
- Asset entry, application verification, policy scope and actual resultant-policy output.
- Remote session verification and a concise deployment/service-request record.
- A short description of any changes made and how to reverse them.

## Completion criteria
A standard user has a functional workstation with an approved application and expected policies. Demonstrate intended scope and identify when policy changes require escalation.

## Role boundary
IT support: prepare the device, install approved software and check policies. Junior sysadmin: implement simple approved policy changes. No imaging server, fleet-wide automation or MDM infrastructure is necessary.
