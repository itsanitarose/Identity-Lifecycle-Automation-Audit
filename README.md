# Identity Lifecycle Automation Audit

**Outcome:** Reviewed six identity lifecycle cases, identified five rule failures and proposed fixes. Prioritised urgent access risks during the change freeze and rewrote the rules to prevent repeat failures. <BR><BR>
**IAM skills demonstrated:** joiner, mover and leaver automation: finding where the rules break, which failures are security problems, and rewriting the rules.

<br>

## 🎫 The Ticket



>We automated account creation from the HR system in the summer, and everyone assumed it was working. This week's spot check turned up six odd cases. Tell me what went wrong in each, what's actually dangerous, and rewrite the rules so they stop happening. Nothing gets changed in the freeze unless it's urgent, so tell me what's urgent."


<BR>

**Supporting information:** [Scenario Brief and Data](Scenario%20Brief%20and%20Data.md)

<BR><BR>

<table>
<tr>
<td>

**🛡️ Decision** <BR><BR>
Treat the five failing cases as possible security incidents requiring investigation and urgent access correction. Maria’s leave arrangement follows approved policy and needs no corrective action. Address current exposures through the approved urgent-response process, with manual controls until permanent automation changes are approved.
</tr>
</table>

<BR><BR>


## 01. JML Automation Review: six cases

**Summary:** Dan Price, Omar Haddad, Priya Shah and c.nguyen-ext require urgent action. Omar and c.nguyen-ext are possible security incidents requiring immediate escalation. Leah Morgan needs action this week, before the freeze. Maria Silva’s case is working as designed.

| Person | What went wrong | Risk | Reason | Remediation |
| --- | --- | --- | --- | --- |
| Leah Morgan, Billing | **Identity matching failed.** Matching on email treated a name change as a new joiner, creating a duplicate account while leaving the original enabled. | High | Two live accounts exist for one person. The old account retains Billing access and may be missed during future leaver processing. Both signed in this week, and the activity needs to be tied to Leah. | Confirm both sign-ins with Leah and check IPs, devices and timestamps. Transfer required mailbox access and data to l.ortiz, then disable l.morgan and revoke its sessions. Escalate unexplained activity to Security. |
| Dan Price, IT | **Privileged access was assigned as birthright access.** A stale job code on rehire triggered automatic Server-Admins membership, without approval or validation against his current role. This violated least privilege. | High | Server administrator privileges exceed his password-reset duties, exposing servers to misuse or accidental changes. | Remove Server-Admins membership and revoke active sessions. Grant password-reset permissions only and have HR correct his job code. Review privileged activity and escalate unexplained use to Security. |
| Omar Haddad, Billing | **The leaver rule ignored the time of exit.** It used only the termination date, so a 15:00 immediate dismissal triggered account disablement at 23:59. | High | A 2.1 GB download occurred through his account after dismissal, when access should already have been revoked. This requires immediate investigation as suspected data theft. | Treat it as an incident. Confirm account disablement, revoke sessions and tokens, and reset credentials. Preserve the logs and escalate immediately to  Security Incident Response and my manager. Ask Security to investigate the 2.1 GB download and review email, VPN, cloud sync and available USB activity logs to establish what data was accessed and where it went.|
| Priya Shah, Finance | **The mover rule failed to remove previous access.** It added Finance groups while retaining Billing groups,  resulting in privilege creep and a Segregation of Duties (SoD) violation. | High | She can create invoices and approve payments, allowing her to complete conflicting financial actions without independent oversight and creates fraud risk. | Remove retained Billing groups and verify she can no longer create invoices. Retain approved Finance access. Notify the Finance owner and review transactions since 23 November for invoices she both created and approved. Escalate suspicious activity to Security. |
| c.nguyen-ext, Contractor | **Contractor expiry controls failed.** Manual provisioning allowed an account without an end date, leaving access active after the contract ended on 30 November. | High | The account signed in on 5 December, after the confirmed contract end date, indicating possible unauthorised access. | Disable the account and revoke sessions and tokens. Preserve sign-in and activity logs. Notify Procurement and the contract owner, then escalate to Security to verify who signed in and what they accessed after expiry. |
| c.nguyen-ext, Contractor | **Contractor offboarding failed.** Contractors are excluded from HR automation. The account was created manually without a mandatory expiry date, so nothing disabled it when the contract ended on 30 November. | High | A possible unauthorised sign-in occurred five days after the contract ended. It could have been the contractor or someone else using the credentials. | Disable the account and revoke sessions and tokens. Preserve sign-in and activity logs. Notify Procurement and the contract owner, then escalate to Security to verify who signed in and what they accessed after expiry. |
| Maria Silva, HR | **No failure identified.** The automation disabled her account during parental leave and retained group memberships, as required by HR policy. | Low | The account is disabled, retained memberships follow policy and no unusual activity was reported. | No immediate remediation required. Keep the account disabled during leave and review access against her current role before reactivation. |

<br>
<p><strong>Assessment basis:</strong> Decisions follow the <a href="https://csrc.nist.gov/glossary/term/incident">NIST incident definition</a>. “Yes” flags a possible incident requiring investigation. The Incident Response Lead confirms the classification based on the evidence.</p>
<br>

## 02. What's urgent this week

| Person | Possible security incident? | Who to tell | Why it can't wait until January |
| --- | --- | --- | --- |
| Leah Morgan / Ortiz | **Yes.** Both accounts signed in, but the activity has not yet been verified as hers. | • **Leah** to verify sign-ins.<br>• **Billing Manager** to confirm required access.<br>• **HR** to validate her name change and employee record.<br>• **IAM administrators** to reconcile the accounts.<br>• **SOC analysts** to investigate unexplained sign-ins. | Leaving both accounts active would retain duplicate Billing access throughout the freeze, with sign-ins still unverified. Resolve this before Friday. If unresolved, request an urgent exception to retire the duplicate safely. |
| Dan Price | **Yes.** Unapproved privileged access warrants assessment, although no misuse has been identified. | • **IT Support Manager** to coordinate correction to his password-reset duties.<br>• **IAM and server administrators** to remove Server-Admins membership and apply delegated permissions.<br>• **HR** to correct his job code.<br>• **SOC analysts** to review privileged activity since 1 December. | Waiting would leave unapproved server administrator privileges available throughout the freeze. Removing them warrants an urgent exception because misuse or account compromise could affect servers, data and services. |
| Omar Haddad | **Yes.** His account downloaded data after dismissal. Suspected data theft requires investigation. | • **Security Incident Response Lead immediately** to coordinate the investigation.<br>• **IAM administrators** to verify disablement and revoke remaining sessions and tokens.<br>• **HR and Billing Manager** to confirm dismissal timing.<br>• **Billing data owner** to identify the downloaded files and their sensitivity.<br>• **Privacy and Legal leads, through IR**, to assess breach obligations if relevant. | His account downloaded 2.1 GB after dismissal. Waiting would delay identifying affected data and containing any ongoing exposure. Investigation must begin immediately, with an urgent exception for any remaining access revocation. |
| Priya Shah | **Yes.** Conflicting financial permissions warrant assessment, although no misuse has been identified. | • **Finance Manager and Finance Controller** to coordinate access correction and transaction review.<br>• **Billing and Finance application owners with IAM administrators** to remove conflicting permissions.<br>• **Security Incident Response Lead** if Finance identifies suspected misuse.<br>• **Internal Audit** if transactions bypassed independent approval. | Waiting would allow her to create invoices and approve payments throughout the freeze, enabling fraud or errors without independent oversight. Removing the conflicting permissions warrants an urgent exception. |
| c.nguyen-ext | **Yes.** The account was used after contract expiry. Who used it and what they accessed remain unknown. | • **Security Incident Response Lead immediately** to investigate.<br>• **IAM administrators** to disable the account and revoke sessions and tokens.<br>• **Procurement and the Internal Contract Sponsor** to verify contract expiry and any documented extension.<br>• **Relevant system owners** to preserve activity logs. | Waiting would leave an account already used after contract expiry available for further access. Immediate disablement and session revocation warrant an urgent exception. |
| Maria Silva | **No.** The automation followed the confirmed HR leave policy. | **No escalation required.** Record the compliant result in the review. | No remediation or freeze exception is needed. Her account is disabled and group memberships are retained under the confirmed HR policy. |

The scenario date is Monday 7 December, before Friday's freeze. Complete urgent corrections now. If any remain outstanding during the freeze, use its urgent-change exception rather than defer them until January.

<br>


## 03. Root causes

| Root cause | Technical failure | Case |
| --- | --- | --- |
| **Email used as the identity matching key** | Email is a **mutable attribute**, meaning it can change. The automation failed to match Leah’s updated HR record to her existing account and created another one, leaving the old account active. Matching did not use a stable identifier, such as HR employee ID. | **Leah Morgan / Ortiz** |
| **Privileged access assigned from an unchecked job code** | On rehire, the provisioning rule mapped Dan’s stale `IT-SYSADMIN` job code directly to `Server-Admins`. It did not validate the code against his new role or require approval for privileged access. | **Dan Price** |
| **Nightly processing with no immediate dismissal path** | The automation reads HR only at **23:00** and schedules leaver disablement for **23:59 on the termination date**. There is no immediate dismissal path to bypass this schedule. Omar’s account remained usable for almost nine hours after his 15:00 dismissal. The download occurred during that gap. | **Omar Haddad** |
| **Additive-only mover logic** | The automation added new department groups without reviewing existing memberships against the new role. This caused **privilege creep**. No **segregation of duties check** prevented Priya from holding the conflicting permissions to create invoices and approve payments. | **Priya Shah** |
| **Contractor accounts outside the HR-driven lifecycle, with optional end dates** | Manual account creation allowed a missing end date. The rules did not require a recorded expiry or ensure disablement when the contract ended. The account remained active after 30 November and signed in on 5 December. | **`c.nguyen-ext`** |

**Maria Silva:** No rule failure identified. Her account was disabled and group memberships were retained in line with the HR-approved parental leave policy.

**Additional design concern:** Leavers retain group memberships for 30 days after disablement. If an account is mistakenly re-enabled during that period, those permissions remain available. This did not cause Omar’s download, which happened before disablement.

**Control assurance checks:** The automation went live in the summer and was assumed to be working, yet this week’s spot check identified five problem cases. We should check whether reconciliation and alerting were in place, what they covered, and whether any alerts were generated or acted on.

<br>


## 04. Rewritten lifecycle rules

| Lifecycle | Revised rule |
| --- | --- |
| **Joiner and rehire** | Match people using a permanent HR employee ID, never email. Update existing accounts for name changes. Before creating or reactivating an account, confirm the current role and review previous access. Grant only what the role needs. `Server-Admins` and other privileged access require manager and system-owner approval. |
| **Mover** | At the transfer time confirmed by HR and the manager, remove access no longer needed and add approved access for the new role. Check for conflicting duties, such as creating invoices and approving the same payments. Temporary old access needs approval, an expiry date and the same conflict check. |
| **Leaver** | Disable access at the confirmed leaving date and time. Revoke active sessions, remove groups and roles, and verify completion. Keep the disabled account for 90 days unless approved retention or preservation requirements say otherwise. |
| **Immediate dismissal** | HR must urgently coordinate with IT or IAM so access is removed when the dismissal takes effect. Bypass the nightly schedule. Use manual removal if needed, confirm completion and escalate failures immediately. |
| **Contractor** | Require a named sponsor, approved access and a contract end date and time before activation. Disable access and revoke sessions at expiry. Extensions need Procurement confirmation and sponsor approval before the deadline. Procurement must notify IAM of early endings or extensions. |
| **Leave of absence** | Disable the account and revoke sessions, retaining groups under HR policy. Confirm the return with HR and review permissions before restoring access. |

<BR>


## 05. Message to HR

Subject: Urgent: Immediate notification for dismissed employee accounts

Hi [HR Lead],

A recent review found that one dismissed employee's account remained active for nearly nine hours, because access removal waited for the scheduled cutoff. This leaves a security risk, as the person could still reach company systems after leaving.

Could HR please notify the IAM team directly for all immediate dismissals? Please send the employee ID and effective time, beforehand where possible or immediately otherwise. We will confirm once access is removed.

Please confirm by Friday 18 December whether HR can do this.

Thank you,
Anita Rose

<BR>

## 06. Why use HR employee ID instead of email?

An email address is a **mutable attribute**, meaning it can change. A permanent, unique HR employee ID provides a stable link to the same person through name changes, moves and rehires, provided it is retained and never reassigned.

It would have prevented two problems in **Leah’s case**:

1. **A duplicate account being created:** Her updated HR record would have matched her existing account instead of creating `l.ortiz`.
2. **The original account remaining active alongside the new one:** The automation would have updated the existing account rather than leaving `l.morgan` active with its groups alongside a second account.

For **Dan**, the ID would help link his employment records, but preventing inappropriate admin access also requires checking his current role and approving privileged permissions.
