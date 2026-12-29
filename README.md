# Jira Service Desk Ticket Lab

Hands-on practice managing a simulated support request in Jira Service Management, followed by an Active Directory password reset and audit-log verification.

## Current result

- Completed ticket intake, assignment, triage, customer communication, and internal documentation.
- Created a dedicated test account and reset its password in Active Directory.
- Verified a successful reset through Security Event 4724 for MYDOMAIN\jlee.
- Workstation sign-in and the required password change remain untested.
- Ticket IT-1 remains In Progress; restored user access has not been confirmed.

## Tools and environment

| Tool | Use |
|---|---|
| Jira Service Management | Request intake, ticket workflow, public replies, and internal notes |
| Chromebook / Chrome | Jira administration and documentation |
| Oracle VM VirtualBox | Hosted the DC2 lab virtual machine |
| Windows Server 2019 | Active Directory lab server |
| Active Directory Administrative Center | Test-account creation and password reset |
| Event Viewer | Security audit-log verification |

Jira and Active Directory were used separately. No automated integration was configured.

## Simulated support scenario

**Ticket:** IT-1  
**Title:** [LAB] Windows sign-in assistance — forgotten password  
**Fictional requester:** Jordan Lee  
**Scenario workstation:** LAB-PC01, Windows 11  
**Reported impact:** One user unable to sign in; other users unaffected.

The requester and reported sign-in error were role-played for training. LAB-PC01 was a scenario label, not an available test workstation.

## Ticket workflow

1. Submitted a Get IT help request through the customer portal.
2. Assigned the ticket to myself and retained Medium priority for the training scenario.
3. Moved the ticket from Waiting for support to In Progress.
4. Added an internal assessment and requested clarification through a public customer reply.
5. Moved the ticket to Pending with the reason More info required.
6. Posted a clearly labeled simulated requester response describing an incorrect-username-or-password message.
7. Returned the ticket to In Progress and documented a troubleshooting plan.
8. Added the verified Active Directory reset result and outstanding testing limitations.

The reported error alone was not treated as proof of the underlying cause.

## Active Directory exercise

A search found an existing Jordan Mensah account, which was left unchanged. A search for Lee returned no matches, so I created a separate Jordan Lee account for this exercise.

**Test account:** jlee@mydomain.com  
**Domain logon:** MYDOMAIN\jlee  
**Server:** DC2.mydomain.com

I performed an administrative password reset with User must change password at next log on selected. I left Unlock account unchecked.

This was a reset exercise on a newly created test account. It was not a verified recovery of an existing user's workstation access. No real requester identity verification was performed.

## Verification evidence

In Event Viewer, I opened Windows Logs > Security and filtered for Event ID 4724. The selected event showed:

| Field | Recorded value |
|---|---|
| Event ID | 4724 |
| Keywords | Audit Success |
| Target account | MYDOMAIN\jlee |
| Computer | DC2.mydomain.com |
| Logged | December 27, 2026, 1:26:05 PM — server-displayed time |

The audit event verifies the administrative password reset. It does not establish successful workstation sign-in or completion of the required password change.

## Limitations and next steps

The physical laptop had 4 GB of RAM and showed 85% memory usage while DC2 was running. A second Windows client VM was not added.

Remaining work:

- Provide a domain-joined Windows client.
- Test sign-in using the reset credentials.
- Complete the required password change and verify subsequent sign-in.
- Document the actual results in Jira before resolving the request.

## Evidence screenshots

Screenshots will be added to this repository to document:

- Jira request creation, assignment, and triage
- Customer clarification and workflow changes
- Jordan Lee test-account creation and settings
- Masked password-reset dialog
- Security Event 4724 showing Audit Success for jlee
- Saved Jira note recording verification and remaining limitations

Passwords are excluded from the documentation.
