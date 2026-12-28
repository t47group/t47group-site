---
title: Lock down the admin accounts before someone else does
description: Security basics for a group of small companies: MFA everywhere, separate admin accounts, same-day offboarding, tested backups and payment controls.
date: 2027-01-07
kicker: Operations
tags: Operations, Cybersecurity, Technology, Controls
---

Small companies tend to assume they are too small to be a target. The numbers say otherwise.

The FBI's Internet Crime Complaint Center received 1,008,597 complaints in 2025, with reported losses of nearly $21 billion, according to its [2025 Internet Crime Report](https://www.ic3.gov/AnnualReport/Reports/2025_IC3Report.pdf). Business email compromise alone accounted for 24,768 complaints and more than $3 billion in reported losses. Those are only the incidents people reported.

Most of what protects a small company is not expensive software. It is a handful of basic controls, applied consistently, across every company you run. Here is the list we work from.

## Turn on MFA for email, banking and payroll first

Multifactor authentication means a password alone is not enough to log in. You also need a code from an app, a security key, or another second factor.

The Cybersecurity and Infrastructure Security Agency's [Secure Our World guidance](https://www.cisa.gov/secure-our-world/turn-mfa) recommends turning on MFA for every account that offers it, starting with email and banking. Email comes first for a reason: whoever controls your email can usually reset the passwords to everything else.

For a business, the priority list looks like this:

1. **Email**, for every user, with no exceptions for the owner.
2. **Banking and treasury**, including every person who can initiate or approve payments.
3. **Payroll**, because payroll systems hold bank account and tax information for every employee.
4. **Accounting, the domain registrar, the website host, and any system that stores customer data.**

Where you can, use stronger methods such as an authenticator app or a hardware security key rather than codes sent by text message. CISA's [MFA resources](https://www.cisa.gov/MFA) cover phishing-resistant options in more depth.

## Separate admin accounts from everyday accounts

The person who manages your email system or your cloud tools should not do it from the same account they use to read email and browse the web.

Give administrators a separate account used only for administration, with its own strong MFA. Their daily account should have ordinary user permissions. If the everyday account gets phished, the attacker does not automatically get the keys to the whole system.

Also count your admins. In many small companies, more people have administrator access than anyone realizes, often because it was easier to grant it than to figure out the right permission. Review the list for each company and cut it to the people who truly need it. Make sure at least two trusted people have admin access, so you are not locked out if one of them leaves.

## Offboard access the same day someone leaves

When someone leaves, their access should end the same day. Not at the end of the week.

That means a checklist, and an owner for it. For each person, the list should cover:

- Email and file storage accounts, disabled or transferred.
- Banking and payment permissions, removed.
- Payroll, accounting and CRM logins, disabled.
- Shared passwords they knew, changed.
- Company phones and laptops, returned and wiped.
- Forwarding rules or connected apps, reviewed. Attackers and departing employees both use mail forwarding to keep seeing what comes in.

The same goes for contractors and vendors. If an outside firm had access to a system for a project, remove it when the project ends.

In a portfolio, offboarding is a good candidate for a shared process. One checklist, used the same way at every company, is far more reliable than each company inventing its own.

## Back up, then prove the backup works

Everyone says they have backups. Fewer people have ever restored one.

Ransomware, accidental deletion, and a vendor going out of business all end the same way: you need your data back. A backup you have never tested is a hope, not a plan.

For each company, list the systems that hold critical data, such as accounting records, customer files, contracts and email. For each one, know where the backup lives, how often it runs, and who can restore it. Then pick one system each quarter and actually restore something. A file, a folder, or a whole mailbox. Write down how long it took.

Keep at least one copy that cannot be changed or deleted from your normal accounts. If an attacker gets into the main system, they should not be able to reach the backup too.

## Put controls on wires and payroll changes

Business email compromise usually does not involve breaking into anything complicated. It involves a convincing email.

A vendor "updates" its bank details. An employee "asks" payroll to change their direct deposit. The CEO "needs" a wire sent before end of day. Sometimes the message comes from a lookalike domain. Sometimes it comes from a real, compromised account, which is much harder to spot.

The defense is a process that does not depend on spotting the fake:

- **Verify every bank detail change by calling a known number.** Use the number already on file, not one in the email requesting the change.
- **Require two people for wires above a set amount.** One initiates, one approves.
- **Confirm direct deposit changes in person or through the payroll system**, never by email alone.
- **Slow down urgent requests.** Pressure to act quickly is one of the most common signs of fraud.

If a fraudulent transfer does happen, the IC3 report stresses that time matters. Contact your bank immediately to request a recall, and file a complaint at [ic3.gov](https://www.ic3.gov).

## Make it a portfolio standard

Each of these controls is simple on its own. The challenge in a group of companies is consistency. One company with strong controls and one with none means the weaker one is your real level of security, especially if they share vendors, bank relationships or people.

We treat these as baseline standards for every company, reviewed at the same time each year. Our technology work, including software development through [Xsatori Labs](https://xsatorilabs.net), is built around the same principle: security is a set of habits, not a product you buy once.

## Start this week

If you do nothing else this month, do three things. Turn on MFA for email and banking for every user. Write down who has admin access to each system. And set the rule that no bank detail changes without a phone call.

Those three steps close the doors most attackers try first.

---

**Sources:** [FBI IC3 2025 Internet Crime Report](https://www.ic3.gov/AnnualReport/Reports/2025_IC3Report.pdf) · [FBI press release on the 2025 IC3 report](https://www.fbi.gov/news/press-releases/cryptocurrency-and-ai-scams-bilk-americans-of-billions) · [CISA Secure Our World: Turn on MFA](https://www.cisa.gov/secure-our-world/turn-mfa) · [CISA, More than a Password](https://www.cisa.gov/MFA)
