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
**Escalate Omar’s post-dismissal download and the contractor’s post-expiry sign-in to Incident Response now.** Before Friday’s freeze, remove Dan’s unapproved server admin access and Priya’s conflicting Billing access, and resolve Leah’s duplicate account. Maria’s account followed the approved leave policy.

If urgent access work is still open when the freeze starts, request an exception. Put permanent automation changes through normal approval.
</tr>
</table>

<BR><BR>


## 01. JML Automation Review: six cases

**Summary:** Escalate Omar and `c.nguyen-ext` to Incident Response immediately. Remove Dan’s excess privileges and Priya’s conflicting access before Friday’s freeze. Resolve Leah’s duplicate account this week. Maria’s case followed policy.

| Person | What went wrong | Risk | Reason | Remediation |
| --- | --- | --- | --- | --- |
| Leah Morgan, Billing | **Identity matching failed.** A name change created a second account because the rule matched on email. The original stayed enabled. | High pending sign-in verification; Medium if both are confirmed as legitimate. | Both accounts signed in this week. Until those sign-ins are verified, possible misuse needs investigation. Even if legitimate, the duplicate retains Billing access and could be missed during offboarding. | Verify both sign-ins with Leah and check IPs, devices and timestamps. If legitimate, transfer required mailbox access and data to `l.ortiz`, then disable `l.morgan` and revoke its sessions. Escalate unexplained activity to Security. |
| Dan Price, IT | **Privileged access was assigned as birthright access.** A stale job code granted `Server-Admins` on rehire without approval or a check against his current role. | High | Server admin privileges exceed his password-reset duties and expose servers to misuse or accidental changes. | Remove `Server-Admins`, revoke sessions and delegate password-reset permissions only. Ask HR to correct his job code. Review privileged activity and escalate unexplained use to Security. |
| Omar Haddad, Billing | **The leaver rule ignored the time of exit.** The account stayed active until 23:59 after a 15:00 dismissal. | High | His account downloaded 2.1 GB after dismissal. The download requires immediate investigation. | Escalate to Incident Response and notify the manager. Verify disablement, revoke sessions and tokens, reset credentials and preserve logs. Establish what was downloaded and where it went. |
| Priya Shah, Finance | **The mover rule failed to remove previous access.** It added Finance groups and kept Billing groups, creating a segregation-of-duties conflict. | High | She could create invoices and approve payments without independent oversight, creating a risk of fraud or error. | Remove Billing access, keep approved Finance access and verify she can no longer create invoices. Ask Finance to check whether she created and approved any of the same transactions since 23 November. Escalate suspected misuse to Security. |
| `c.nguyen-ext` | **Contractor expiry controls failed.** Manual provisioning allowed a blank end date, so the account stayed active after the contract ended. | High | The account signed in on 5 December, five days after contract expiry. Who signed in and what they accessed remain unknown. | Disable the account, revoke sessions and tokens, and preserve sign-in and activity logs. Notify Procurement and the contract owner. Ask the agency whether its contractor made the 5 December sign-in, then check the answer against the logs to help distinguish continued contractor use from a potentially stolen account. Escalate to Incident Response immediately; do not wait for the agency’s reply. |
| Maria Silva, HR | **No failure identified.** The account was disabled during parental leave and group memberships were kept under HR policy. | Low | The account was disabled and no unusual activity was reported. | Keep the account disabled during leave. Review access against her current role before reactivation. |

**Assessment basis:** Decisions follow the [NIST incident definition](https://csrc.nist.gov/glossary/term/incident). A possible incident warrants investigation. The Incident Response Lead confirms the classification based on the evidence.

## 02. What's urgent this week

| Person | Possible incident? | Who to tell | Why it can't wait until January |
|---|---|---|---|
| Leah Morgan / Ortiz | Yes. Both accounts signed in, and the activity isn't yet verified as hers. | •&nbsp;Leah&nbsp;·&nbsp;Verify&nbsp;sign&#8209;ins<br>•&nbsp;HR&nbsp;and&nbsp;Billing&nbsp;·&nbsp;Confirm&nbsp;identity&nbsp;and&nbsp;access<br>•&nbsp;IAM&nbsp;·&nbsp;Reconcile&nbsp;accounts<br>•&nbsp;SOC&nbsp;·&nbsp;Check&nbsp;unexplained&nbsp;sign&#8209;ins | Both accounts would retain Billing access through the freeze, and their sign-ins are unverified. Resolve before Friday. |
| Dan Price | **No signs of misuse so far. Urgent access correction is still needed.** Escalate to Incident Response if the activity review identifies suspected misuse. | •&nbsp;IT&nbsp;Support&nbsp;Manager&nbsp;·&nbsp;Confirm&nbsp;duties<br>•&nbsp;IAM&nbsp;and&nbsp;server&nbsp;admins&nbsp;·&nbsp;Correct&nbsp;access<br>•&nbsp;HR&nbsp;·&nbsp;Fix&nbsp;job&nbsp;code<br>•&nbsp;SOC&nbsp;·&nbsp;Review&nbsp;admin&nbsp;activity&nbsp;from&nbsp;1&nbsp;Dec | Unapproved server admin access would remain available through the freeze. Misuse or compromise could affect servers, data and services. Remove the access before Friday. |
| Omar Haddad | Yes. His account downloaded data after dismissal, which requires investigation as suspected data theft. | •&nbsp;Incident&nbsp;Response&nbsp;Lead&nbsp;·&nbsp;Escalate&nbsp;now<br>•&nbsp;IAM&nbsp;·&nbsp;Verify&nbsp;disablement<br>•&nbsp;IAM&nbsp;·&nbsp;Revoke&nbsp;sessions&nbsp;and&nbsp;tokens<br>•&nbsp;HR&nbsp;·&nbsp;Confirm&nbsp;dismissal&nbsp;time<br>•&nbsp;Billing&nbsp;·&nbsp;Identify&nbsp;affected&nbsp;data<br>•&nbsp;IR&nbsp;·&nbsp;Involve&nbsp;Privacy&nbsp;and&nbsp;Legal&nbsp;if&nbsp;needed | The account downloaded 2.1 GB after dismissal. Waiting delays identification of the affected data and containment of any ongoing exposure. Start the investigation now. |
| Priya Shah | **No signs of misuse so far. Urgent access correction is still needed.** Escalate to Incident Response if the transaction review identifies suspected misuse. | •&nbsp;Finance&nbsp;Manager&nbsp;and&nbsp;Controller&nbsp;·&nbsp;Review&nbsp;payments<br>•&nbsp;IAM&nbsp;and&nbsp;app&nbsp;owners&nbsp;·&nbsp;Remove&nbsp;conflict<br>•&nbsp;Incident&nbsp;Response&nbsp;·&nbsp;If&nbsp;misuse&nbsp;is&nbsp;suspected<br>•&nbsp;Internal&nbsp;Audit&nbsp;·&nbsp;If&nbsp;approvals&nbsp;were&nbsp;bypassed | She could create invoices and approve payments throughout the freeze without independent oversight. Remove the conflicting access before Friday. |
| `c.nguyen-ext` | Yes. The account was used after contract expiry. Who used it and what they accessed remain unknown. | •&nbsp;Incident&nbsp;Response&nbsp;Lead&nbsp;·&nbsp;Escalate&nbsp;now<br>•&nbsp;IAM&nbsp;·&nbsp;Disable&nbsp;account&nbsp;and&nbsp;revoke&nbsp;sessions<br>•&nbsp;Procurement&nbsp;and&nbsp;sponsor&nbsp;·&nbsp;Check&nbsp;expiry&nbsp;or&nbsp;extension<br>•&nbsp;Agency&nbsp;·&nbsp;Confirm&nbsp;whether&nbsp;its&nbsp;contractor&nbsp;made&nbsp;the&nbsp;5&nbsp;December&nbsp;sign&#8209;in<br>•&nbsp;System&nbsp;owners&nbsp;·&nbsp;Preserve&nbsp;logs | The account was already used after expiry and remains available for further access. Disable it and revoke sessions now. |
| Maria Silva | No. The automation followed the confirmed HR leave policy. | •&nbsp;No&nbsp;escalation&nbsp;·&nbsp;Record&nbsp;the&nbsp;result | No exception needed. Her account is disabled and her groups are retained under the confirmed HR policy. |

The review takes place on **Monday 7 December**, before Friday’s freeze. Complete urgent access corrections before the freeze. If any are still open when it starts, request an urgent exception so they can be resolved before January.

## 03. Root causes

| Root cause | Technical failure | Case |
| --- | --- | --- |
| **Email used as the identity matching key** | Email can change. The automation treated Leah’s new address as a new identity and left her original account active. A stable HR employee ID would have matched both records. | **Leah Morgan / Ortiz** |
| **Privileged access assigned from an unchecked job code** | On rehire, a stale `IT-SYSADMIN` code granted `Server-Admins` without checking Dan’s current duties or requiring approval. | **Dan Price** |
| **Nightly processing with no immediate dismissal path** | The job reads HR records at **23:00** and disables leavers at **23:59**. With no immediate dismissal path, the account stayed active for nearly nine hours after Omar’s **15:00** dismissal. | **Omar Haddad** |
| **Additive-only mover logic** | The rule added Finance groups without removing old Billing access. It had no segregation-of-duties check to catch the invoice creation and payment approval conflict. | **Priya Shah** |
| **Contractor accounts outside the HR-driven lifecycle, with optional end dates** | Manual provisioning allowed a blank end date, leaving no expiry to trigger account disablement. | **`c.nguyen-ext`** |

**Maria Silva** · The account was disabled and group memberships were retained under the approved parental leave policy.

**Additional design concern** · Leavers keep their group memberships for 30 days after disablement. If an account is re-enabled by mistake, its old access could return. Omar’s download happened before disablement.

**Control assurance checks** · Check whether reconciliation and alerts were in place, what failures they covered, and whether anyone acted on the alerts.

## 04. Rewritten lifecycle rules

| Lifecycle | Revised rule |
| --- | --- |
| **Joiner and rehire** | Match accounts by permanent HR employee ID. Update the existing account after a name change. Before creating or reactivating an account, verify the current role, review previous access and grant only what the role needs. Privileged access requires manager and system-owner approval. |
| **Mover** | At the transfer time agreed by HR and the manager, remove access the employee no longer needs and grant approved access for the new role. Check for conflicting duties. Any temporary overlap needs approval, an expiry date and the same conflict check. |
| **Leaver** | At the confirmed exit date and time, disable the account, revoke sessions, remove groups and roles, and verify completion. Retain the disabled account for 90 days unless approved retention or evidence preservation rules require otherwise. |
| **Immediate dismissal** | HR gives IAM the employee ID and effective time. IAM bypasses the nightly job and removes access when the dismissal takes effect. Use manual removal if needed, confirm completion and escalate failures immediately. |
| **Contractor** | Require a named sponsor, approved access and an end date and time before activation. Disable the account and revoke sessions at expiry. Extensions need Procurement confirmation and sponsor approval before the deadline. Procurement notifies IAM of early endings and approved extensions. |
| **Leave of absence** | Disable the account and revoke sessions. Retain group memberships under HR policy. Confirm the return with HR and review access before reactivation. |

## 05. Message to HR

**Subject** · Immediate dismissal notifications

Hi [HR Lead],

Our review found that a dismissed employee’s account stayed active for nearly nine hours and downloaded 2.1 GB after dismissal.

Please call IAM before every immediate dismissal meeting. Provide the employee ID and the exact time the dismissal takes effect so we can coordinate access removal for that moment, without waiting for the nightly job. We will confirm once access has been removed.

Could you confirm by Friday 11 December whether HR agrees to this process and can put it into practice?

Thanks,  
Anita Rose

## 06. Why use HR employee ID instead of email?

Email can change. A unique HR employee ID lets IAM match HR records to the same person through name changes, moves and rehires, provided the ID is retained and never reassigned.

In **Leah’s case**, the ID would have matched her updated HR record to `l.morgan`. IAM could then update the existing account and avoid leaving two active accounts with Billing access.

In **Dan’s case**, the ID would link his rehire to his previous record. IAM would still need to verify his current duties and obtain approval before granting `Server-Admins` access.
