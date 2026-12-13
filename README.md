# Identity Lifecycle Automation Audit

**Outcome:** Reviewed six identity lifecycle cases, identified five rule failures and proposed fixes. Prioritised urgent access risks during the change freeze and rewrote the rules to prevent repeat failures. <BR><BR>
**IAM skills demonstrated:** joiner, mover and leaver automation: finding where the rules break, which failures are security problems, and rewriting the rules.

<br>

## 🎫 The Ticket



>We automated account creation from the HR system in the summer, and everyone assumed it was working. This week's spot check turned up six odd cases. Tell me what went wrong in each, what's actually dangerous, and rewrite the rules so they stop happening. Nothing gets changed in the freeze unless it's urgent, so tell me what's urgent."


<BR>

**Supporting information:** [Case Dataset](Case%20Dataset.md)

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

**Summary:** Escalate Omar and `c.nguyen-ext` to Incident Response immediately. Remove Dan’s excess privileges and Priya’s conflicting access before Friday’s freeze. Resolve Leah’s duplicate account this week. Maria’s case followed policy.

| Person | What went wrong | Risk | Reason | Remediation |
| --- | --- | --- | --- | --- |
| Leah Morgan, Billing | **Identity matching failed.** A name change created a second account because the rule matched on email. The original stayed enabled. | High | Both accounts signed in this week. The original still has Billing access and could be missed during offboarding. | Verify both sign-ins with Leah and check IPs, devices and timestamps. Transfer required mailbox access and data to `l.ortiz`, then disable `l.morgan` and revoke its sessions. Escalate unexplained activity to Security. |
| Dan Price, IT | **Privileged access was assigned as birthright access.** A stale job code granted `Server-Admins` on rehire without approval or a check against his current role. | High | Server admin privileges exceed his password-reset duties and expose servers to misuse or accidental changes. | Remove `Server-Admins`, revoke sessions and delegate password-reset permissions only. Ask HR to correct his job code. Review privileged activity and escalate unexplained use to Security. |
| Omar Haddad, Billing | **The leaver rule ignored the time of exit.** The account stayed active until 23:59 after a 15:00 dismissal. | High | His account downloaded 2.1 GB after dismissal. The download requires immediate investigation. | Escalate to Incident Response and notify the manager. Verify disablement, revoke sessions and tokens, reset credentials and preserve logs. Establish what was downloaded and where it went. |
| Priya Shah, Finance | **The mover rule failed to remove previous access.** It added Finance groups and kept Billing groups, creating a segregation-of-duties conflict. | High | She could create invoices and approve payments without independent oversight, creating a risk of fraud or error. | Remove Billing access, keep approved Finance access and verify she can no longer create invoices. Ask Finance to check whether she created and approved any of the same transactions since 23 November. Escalate suspected misuse to Security. |
| `c.nguyen-ext` | **Contractor expiry controls failed.** Manual provisioning allowed a blank end date, so the account stayed active after the contract ended. | High | The account signed in on 5 December, five days after contract expiry. Who signed in and what they accessed remain unknown. | Disable the account, revoke sessions and tokens, and preserve sign-in and activity logs. Notify Procurement and the contract owner. Escalate to Incident Response immediately. |
| Maria Silva, HR | **No failure identified.** The account was disabled during parental leave and group memberships were kept under HR policy. | Low | The account was disabled and no unusual activity was reported. | Keep the account disabled during leave. Review access against her current role before reactivation. |

**Assessment basis:** Decisions follow the [NIST incident definition](https://csrc.nist.gov/glossary/term/incident). A possible incident warrants investigation. The Incident Response Lead confirms the classification based on the evidence.

## 02. What's urgent this week

| Person | Possible incident? | Who to tell | Why it can't wait until January |
|---|---|---|---|
| Leah Morgan / Ortiz | Yes. Both accounts signed in, and the activity isn't yet verified as hers. | •&nbsp;Leah&nbsp;·&nbsp;Verify&nbsp;sign&#8209;ins<br>•&nbsp;HR&nbsp;and&nbsp;Billing&nbsp;·&nbsp;Confirm&nbsp;identity&nbsp;and&nbsp;access<br>•&nbsp;IAM&nbsp;·&nbsp;Reconcile&nbsp;accounts<br>•&nbsp;SOC&nbsp;·&nbsp;Check&nbsp;unexplained&nbsp;sign&#8209;ins | Both accounts would retain Billing access through the freeze, and their sign-ins are unverified. Resolve before Friday. |
| Dan Price | Yes. Unapproved privileged access, although no misuse has been identified. | •&nbsp;IT&nbsp;Support&nbsp;Manager&nbsp;·&nbsp;Confirm&nbsp;duties<br>•&nbsp;IAM&nbsp;and&nbsp;server&nbsp;admins&nbsp;·&nbsp;Correct&nbsp;access<br>•&nbsp;HR&nbsp;·&nbsp;Fix&nbsp;job&nbsp;code<br>•&nbsp;SOC&nbsp;·&nbsp;Review&nbsp;admin&nbsp;activity&nbsp;from&nbsp;1&nbsp;Dec | Unapproved server admin access would remain available through the freeze. Misuse or compromise could affect servers, data and services. Remove the access before Friday. |
| Omar Haddad | Yes. His account downloaded data after dismissal, which requires investigation as suspected data theft. | •&nbsp;Incident&nbsp;Response&nbsp;Lead&nbsp;·&nbsp;Escalate&nbsp;now<br>•&nbsp;IAM&nbsp;·&nbsp;Verify&nbsp;disablement<br>•&nbsp;IAM&nbsp;·&nbsp;Revoke&nbsp;sessions&nbsp;and&nbsp;tokens<br>•&nbsp;HR&nbsp;·&nbsp;Confirm&nbsp;dismissal&nbsp;time<br>•&nbsp;Billing&nbsp;·&nbsp;Identify&nbsp;affected&nbsp;data<br>•&nbsp;IR&nbsp;·&nbsp;Involve&nbsp;Privacy&nbsp;and&nbsp;Legal&nbsp;if&nbsp;needed | The account downloaded 2.1 GB after dismissal. Waiting delays identification of the affected data and containment of any ongoing exposure. Start the investigation now. |
| Priya Shah | Yes. Conflicting financial permissions, although no misuse has been identified. | •&nbsp;Finance&nbsp;Manager&nbsp;and&nbsp;Controller&nbsp;·&nbsp;Review&nbsp;payments<br>•&nbsp;IAM&nbsp;and&nbsp;app&nbsp;owners&nbsp;·&nbsp;Remove&nbsp;conflict<br>•&nbsp;Incident&nbsp;Response&nbsp;·&nbsp;If&nbsp;misuse&nbsp;is&nbsp;suspected<br>•&nbsp;Internal&nbsp;Audit&nbsp;·&nbsp;If&nbsp;approvals&nbsp;were&nbsp;bypassed | She could create invoices and approve payments throughout the freeze without independent oversight. Remove the conflicting access before Friday. |
| `c.nguyen-ext` | Yes. The account was used after contract expiry. Who used it and what they accessed remain unknown. | •&nbsp;Incident&nbsp;Response&nbsp;Lead&nbsp;·&nbsp;Escalate&nbsp;now<br>•&nbsp;IAM&nbsp;·&nbsp;Disable&nbsp;account&nbsp;and&nbsp;revoke&nbsp;sessions<br>•&nbsp;Procurement&nbsp;and&nbsp;sponsor&nbsp;·&nbsp;Check&nbsp;expiry&nbsp;or&nbsp;extension<br>•&nbsp;System&nbsp;owners&nbsp;·&nbsp;Preserve&nbsp;logs | The account was already used after expiry and remains available for further access. Disable it and revoke sessions now. |
| Maria Silva | No. The automation followed the confirmed HR leave policy. | •&nbsp;No&nbsp;escalation&nbsp;·&nbsp;Record&nbsp;the&nbsp;result | No exception needed. Her account is disabled and her groups are retained under the confirmed HR policy. |

The review takes place on **Monday 7 December**, before Friday’s freeze. Complete urgent access corrections before the freeze. If any are still open when it starts, request an urgent exception so they can be resolved before January.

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
