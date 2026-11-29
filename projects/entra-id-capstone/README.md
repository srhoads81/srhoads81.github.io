# Microsoft Entra ID Zero Trust Capstone

**Steven Rhoads · Western Governors University · C769 IT Capstone · July–August 2026**

I built and tested an identity security baseline in a nonproduction Microsoft 365 tenant for Blue Ridge Logistics, a fictional trucking company with approximately 75 employees across headquarters and two freight terminals. I used 12 representative workforce accounts and one emergency-access account to validate named identities, multifactor authentication (MFA), job-based access, least-privilege administration, and identity monitoring. All 10 critical tests passed after I corrected a stale group membership.

## The problem

The scenario modeled a mobile workforce that depended on Microsoft 365 for dispatch, operations, and collaboration. Shared logins made it harder to attribute activity to individual users. Inconsistent MFA, informal permission assignments, and excessive administrative access increased the risk from stolen or reused passwords. The organization also lacked consistent procedures for granting, changing, and removing access.

## What I implemented

| Control | Implementation |
| --- | --- |
| Named accounts | Created individual identities for 12 representative users across dispatch, drivers, terminal operations, finance, management, and IT. |
| Baseline MFA | Enabled Microsoft Entra security defaults and verified that all 13 in-scope accounts met the lab's MFA requirement. |
| Group-based access | Defined approved access in a role-to-access matrix and assigned workforce access through job-function security groups. |
| Least privilege | Reviewed administrative assignments, removed privileges without documented justification, and documented a separate emergency-access account for recovery. |
| Monitoring | Verified that authentication activity appeared in Entra sign-in logs and that directory changes appeared in audit logs. |
| Identity lifecycle | Documented onboarding, role changes, offboarding, and quarterly access reviews, along with monitoring and emergency-access procedures. |

I defined the access matrix and test criteria before configuring the tenant. The implementation used baseline Entra controls without premium licensing. Conditional Access, Intune device compliance, and Privileged Identity Management were future phases.

## The issue testing uncovered

The role-mapping test found that a finance test user still belonged to the dispatch security group from an earlier configuration step. I compared the assignment with the approved matrix, removed the stale membership, and reran the authorization test. It passed on retest. I also adjusted the evidence collection steps to give sign-in and audit events time to populate before checking the results.

## Results

![Before-and-after comparison of five capstone measures](figures/results.png)

The chart shows percentage-based measures. Unjustified privilege assignments are shown as counts in the table.

| Measure | Modeled baseline | Final lab result |
| --- | ---: | ---: |
| Unique named workforce identities | 8 of 12 | 12 of 12 |
| In-scope accounts covered by the MFA requirement | 2 of 13 | 13 of 13 |
| Workforce accounts using approved group-based access | 3 of 12 | 12 of 12 |
| Privileged assignments without documented justification | 3 | 0 |
| Required lifecycle and access-review procedures completed | 0 of 4 | 4 of 4 |
| Critical security tests passed | 4 of 10 | 10 of 10 after remediation |

The baseline numbers describe the fictional starting environment. The final results apply to the representative lab accounts. The test matrix covered identity attribution, MFA, dispatch access, finance isolation, group mapping, administrative privilege, offboarding, sign-in visibility, audit visibility, and procedure completeness.

## Implementation timeline

The lab work ran from July 11 to August 7, 2026. The actual timeline shifted one day from the rebaselined plan.

![Gantt chart comparing planned and actual implementation dates](figures/timeline.png)

| Milestone | Duration | Rebaselined start | Rebaselined end | Actual start | Actual end |
| --- | --- | --- | --- | --- | --- |
| Project initiation, requirements, and current-state assessment | 3 days | July 10, 2026 | July 12, 2026 | July 11, 2026 | July 13, 2026 |
| Architecture, role matrix, risk register, and test-plan design | 4 days | July 13, 2026 | July 16, 2026 | July 14, 2026 | July 17, 2026 |
| Tenant preparation and administrative account configuration | 3 days | July 17, 2026 | July 19, 2026 | July 18, 2026 | July 20, 2026 |
| User, group, and role-based access implementation | 4 days | July 20, 2026 | July 23, 2026 | July 21, 2026 | July 24, 2026 |
| MFA, security defaults, privileged access, and logging configuration | 4 days | July 24, 2026 | July 27, 2026 | July 25, 2026 | July 28, 2026 |
| Lifecycle procedures and monitoring documentation | 3 days | July 28, 2026 | July 30, 2026 | July 29, 2026 | July 31, 2026 |
| Functional and security testing | 3 days | July 31, 2026 | August 2, 2026 | August 1, 2026 | August 3, 2026 |
| Remediation, retesting, metrics analysis, and final evidence package | 4 days | August 3, 2026 | August 6, 2026 | August 4, 2026 | August 7, 2026 |


## Role-to-access matrix

| Business Role | Count | Primary Group | Approved Access | Administrative Role |
| --- | --- | --- | --- | --- |
| Dispatchers | 3 | BRL-Dispatch | Dispatch collaboration resources | None |
| Drivers | 3 | BRL-Drivers | Driver communications and shared operational resources | None |
| Terminal Supervisors | 2 | BRL-TerminalOps | Terminal operations resources; limited dispatch visibility | None |
| Finance | 2 | BRL-Finance | Finance-only shared resources | None |
| Management | 1 | BRL-Management | Management reporting resources; read access where applicable | None |
| IT Administrator | 1 | BRL-IT | Identity administration resources | User Administrator |
| Monitoring function | 1 admin identity | BRL-IT-Monitoring | Sign-in and audit review | Reports Reader |
| Emergency access | 1 recovery identity | Not used for routine access | Tenant recovery only | Emergency privileged role per procedure |


## Test results

| Test ID | Control | Expected Result | Observed/Final Result | Status |
| --- | --- | --- | --- | --- |
| T01 | Unique identity | Each workforce persona uses a named account | All 12 workforce identities individually attributable | Pass |
| T02 | MFA coverage | In-scope accounts subject to MFA registration/verification | 13 of 13 accounts covered | Pass |
| T03 | Dispatch authorization | Dispatch users access dispatch resources | Expected access granted | Pass |
| T04 | Finance isolation | Non-finance users cannot access finance resources | Unauthorized access denied | Pass |
| T05 | Role mapping | Group memberships match approved matrix | One stale membership found, removed, retested | Pass after remediation |
| T06 | Least privilege | Routine admin does not retain unnecessary broad role | Role inventory matched approved design | Pass |
| T07 | Offboarding | Disabled user cannot continue modeled access | Access disabled as expected | Pass |
| T08 | Sign-in visibility | Authentication event can be located in sign-in logs | Event located and attributable | Pass |
| T09 | Audit visibility | User/group change can be located in audit logs | Change record located | Pass |
| T10 | Procedure completeness | Onboarding, role-change, offboarding, and review procedures exist | 4 of 4 procedures completed | Pass |


## Identity lifecycle and access-review checklist

| Process | Required Actions | Owner | Frequency/Trigger |
| --- | --- | --- | --- |
| Onboarding | Create unique named account; assign job-function group; verify manager-approved access; complete MFA registration; record completion | IT administrator | At account creation |
| Role change | Remove obsolete groups; add newly approved groups; confirm no direct exceptions remain; review admin role need; record effective date | IT administrator + manager approval | When job function changes |
| Offboarding | Disable account; revoke active access as appropriate; remove group memberships; remove administrative roles; document completion | IT administrator | At separation time |
| Quarterly access review | Review group membership; review privileged-role inventory; verify emergency-access documentation; examine relevant sign-in/audit findings; document corrections | IT administrator / reviewer | Quarterly |

*Source: WGU C769 revised post-implementation report. Charts were recreated from the report’s tables.*
