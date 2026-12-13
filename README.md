# Identity Lifecycle Automation Audit

**Outcome:** <BR><BR>
**IAM skills demonstrated:** joiner, mover and leaver automation: finding where the rules break, which failures are security problems, and rewriting the rules.

<br>

## 🎫 The Ticket



>We automated account creation from the HR system in the summer, and everyone assumed it was working. This week's spot check turned up six odd cases. Tell me what went wrong in each, what's actually dangerous, and rewrite the rules so they stop happening. Nothing gets changed in the freeze unless it's urgent, so tell me what's urgent."


<BR>

**Supporting information:** [Scenario Brief and Data](Scenario%20Brief%20and%20Data.md)

<BR>

<table>
<tr>
<td>

**🛡️ Decision**

</tr>
</table>
<BR><BR>




<BR>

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
