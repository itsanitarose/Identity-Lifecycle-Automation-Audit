# Supporting Information

 The Christmas change freeze starts on Friday. Urgent issues must be identified before the freeze.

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

| # | Person | What HR shows | What the automation did | What you found |
| --- | --- | --- | --- | --- |
| 1 | Leah Morgan, Billing | Name changed to Leah Ortiz on 30 Nov, with a new email address | Created a new account, `l.ortiz`, with Billing groups | The old account `l.morgan` is still enabled, with all its groups. Both accounts signed in this week |
| 2 | Dan Price, IT | Rehired on 1 Dec as a junior IT support technician. His job code is still 𝐼𝑇-𝑆𝑌𝑆𝐴𝐷𝑀𝐼𝑁 from his old role | Created `d.price` and added Server-Admins | Nobody approved admin rights. His new manager says he only needs to reset passwords |
| 3 | Omar Haddad, Billing | Dismissed on 𝐅𝐫𝐢 𝟒 𝐃𝐞𝐜 𝐚𝐭 𝟏𝟓:𝟎𝟎, effective immediately. Termination date: 4 Dec | Disabled the account at 23:59 on 4 Dec | File logs show `o.haddad` 𝐝𝐨𝐰𝐧𝐥𝐨𝐚𝐝𝐞𝐝 𝟐.𝟏 𝐆𝐁 𝐟𝐫𝐨𝐦 𝐭𝐡𝐞 𝐁𝐢𝐥𝐥𝐢𝐧𝐠 𝐬𝐡𝐚𝐫𝐞 𝐚𝐭 𝟏𝟔:𝟏𝟎 that day |
| 4 | Priya Shah | Moved from Billing to Finance on 23 Nov | Added Finance groups | She still has Billing groups. She can now 𝐜𝐫𝐞𝐚𝐭𝐞 𝐢𝐧𝐯𝐨𝐢𝐜𝐞𝐬 𝐚𝐧𝐝 𝐚𝐩𝐩𝐫𝐨𝐯𝐞 𝐩𝐚𝐲𝐦𝐞𝐧𝐭𝐬 |
| 5 | `c.nguyen-ext` | Not in HR (contractor) | n/a, created by hand on 2 Oct with no end date | Procurement says the contract ended on 30 Nov. The account 𝐬𝐢𝐠𝐧𝐞𝐝 𝐢𝐧 𝐨𝐧 𝐒𝐚𝐭 𝟓 𝐃𝐞𝐜 |
| 6 | Maria Silva, HR | On parental leave from 1 Nov | Disabled the account, kept the groups | Nothing unusual |


