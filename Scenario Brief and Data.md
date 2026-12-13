# Supporting Information

## Northwind Health scenario

Northwind Health is a fictional 120-person US healthcare SaaS company that stores patient data (ePHI) for around 400 clinics. The Christmas change freeze starts on Friday. Urgent issues must be identified before the freeze.

The scenario date is Monday 7 December 2026.

An HR automation spot check has found six cases. The manager has requested an assessment of what went wrong, what is dangerous and how the rules should change.

## How the automation works today

- It reads the HR system every night at 23:00 and matches each person to an account by their email address.
- For joiners, it creates an account and adds groups based on department and job code. The job code `IT-SYSADMIN` automatically adds the `Server-Admins` group.
- For movers, it adds the new department's groups when the department changes.
- For leavers, an HR status of `Terminated` triggers account disabling at 23:59 on the termination date. Groups are removed after 30 days and the account is deleted after 90 days.
- For leave of absence, the account is disabled and groups are kept. HR has confirmed this is the policy.
- Contractors are outside HR. Their accounts are created manually from a ticket, and the end date is optional.

## The six cases

| Person | HR information or contract status | Automation or account action | What the spot check found |
| --- | --- | --- | --- |
| Leah Morgan, Billing | Name changed to Leah Ortiz on 30 November, with a new email address. | Created `l.ortiz` with Billing groups. | The old account `l.morgan` is still enabled with all its groups. Both accounts signed in this week. |
| Dan Price, IT | Rehired on 1 December as a junior IT support technician. His job code is still `IT-SYSADMIN` from his old role. | Created `d.price` and added `Server-Admins`. | Nobody approved administrator rights. His new manager says he only needs to reset passwords. |
| Omar Haddad, Billing | Dismissed on Friday 4 December at 15:00, effective immediately. Termination date recorded as 4 December. | Disabled the account at 23:59 on 4 December. | File logs show `o.haddad` downloaded 2.1 GB from the Billing share at 16:10 that day. |
| Priya Shah | Moved from Billing to Finance on 23 November. | Added Finance groups. | She still has Billing groups. She can now create invoices and approve payments. |
| `c.nguyen-ext`, contractor | Not in HR. Procurement says the contract ended on 30 November. | Account created manually on 2 October with no end date. | The account signed in on Saturday 5 December. |
| Maria Silva, HR | On parental leave from 1 November. | Disabled the account and kept the groups. | Nothing unusual. |

## Required deliverables

1. For each case, explain what went wrong or whether nothing went wrong, assign High, Medium or Low risk with one line explaining why, and state the immediate fix.
2. Identify possible security incidents, who should be told and why these cannot wait until January despite the freeze.
3. Identify at least four flaws in the automation rules that caused these cases.
4. Rewrite the joiner, mover, leaver and contractor rules in plain English, including immediate dismissal.
5. Write a message to HR of no more than 100 words, asking for the one change to their work that would help most.

**Bonus**

Explain why HR employee ID should link a person to their account instead of email address. Identify two problems in the table that this would have prevented.

## Source

Adapted from Marius Poskus's Week 10 challenge, “Northwind, the Last Week Before the Freeze”, IAM exercise “The Automation That Got It Wrong”, supplied in the challenge screenshots.

All people and organisations in this scenario are fictional. This document records the exercise information. Findings and recommendations belong in the audit README.
