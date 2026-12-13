# Operation Cloud Access

![Operation Cloud Access: Microsoft Entra ID lab](./operation-cloud-access-thumbnail.png)

**Microsoft Entra ID | Application access control | IAM portfolio lab**

I built this lab to answer a question an IAM team has to answer during an access review: **Can the right person sign in, is everyone else blocked, and can I prove the change took effect when access is removed?**

I registered a single-tenant OpenID Connect test app, hosted it locally, and set its Entra enterprise application to require assignment. I used two fictional users in an isolated Entra Free test directory. Alex Morgan received the app's **Default Access** assignment. Casey Reed was the comparison user and received no assignment.

## Test and evidence

| Time (CST, Dec 13, 2026) | Action | Observed result |
| --- | --- | --- |
| 09:08:08 | Alex signed in with a direct assignment. | Interactive sign-in succeeded; the local app showed a signed-in state. |
| 09:11:19 | Casey tried to sign in without an assignment. | Interactive sign-in failed; the browser displayed `AADSTS50105`. |
| 09:13:21 | I removed Alex's direct assignment, leaving the account enabled. | Entra recorded a successful app role assignment removal in its audit log. |
| 09:13:44 | Alex attempted a fresh sign-in after removal. | Interactive sign-in failed; the browser displayed the same assignment error. |

The audit log displayed local time. The interactive sign-in log displayed UTC. I normalized both clocks to Houston time before comparing the events. Earlier interrupted and failed sign-ins during setup are not counted as the three outcome tests.

1. [Assignment required](01-assignment-required.png): app sign-in stays enabled, but requires assignment.

   ![Assignment required](01-assignment-required.png)

2. [Alex assigned](02-alex-assigned.png): one directly assigned test user.

   ![Alex assigned](02-alex-assigned.png)

3. [Alex signed in](03-alex-signed-in.png): the app showed the signed-in state; identity claims are omitted.

   ![Alex signed in](03-alex-signed-in.png)

4. [Casey denied](04-casey-denied.png): unassigned comparison user, error `AADSTS50105`.

   ![Casey denied](04-casey-denied.png)

5. [Assignment removal audit](05-removal-audit.png): successful change, recorded at 09:13:21 local.

   ![Assignment removal audit](05-removal-audit.png)

6. [Alex denied after removal](06-alex-denied-after-removal.png): fresh sign-in failed for lack of assignment.

   ![Alex denied after removal](06-alex-denied-after-removal.png)

7. [Interactive sign-in evidence](07-interactive-sign-ins.png): selected rows from the app's filtered view. UPNs and other identifiers are masked; see the table above for the mapped outcomes.

   ![Interactive sign-in evidence](07-interactive-sign-ins.png)


## Design decisions

- **Least privilege:** I assigned access to one app and removed only that assignment. Disabling Alex's entire account would not have isolated the app-level control.
- **Separate the controls:** Application registration configured the sign-in flow; the enterprise application enforced user assignment. Consent for the app's identity scopes was separate from granting either test user access. The final configuration used delegated OpenID Connect scopes (`openid`, `profile`, `email`, `offline_access`) instead of the sample's Graph `User.Read` permission.
- **Troubleshoot one layer at a time:** I corrected the tenant configuration first, then consent, then the SPA redirect URI. The reply URL needed to match the application's request, including the `/redirect` path. Once sign-in worked, the assignment errors were meaningful.
- **Use both logs:** The audit log showed that an administrative change succeeded. The interactive sign-in log and browser error showed what the users actually experienced.
- **Keep the claim narrow:** The test verified fresh sign-in denial after access removal. It did not test whether a previously issued token or existing session was invalidated. Conditional Access and group-based assignments were outside scope.

## Repository scope

This is an evidence-based case study, not a deployable application. No app source, real directory configuration, environment files, identity claims, raw logs, or credentials are included. The evidence images were cropped or permanently masked before packaging. The two user names are fictional.

Microsoft references: [JavaScript SPA sign-in sample](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-single-page-app-sign-in) · [Govern and monitor applications](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/tutorial-govern-monitor).
