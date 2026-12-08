# Fraud Typology Playbook: Nigerian Fintech & Digital Lending

A practical field guide to the fraud patterns that hit Nigerian digital lenders, wallets and payment apps: how each one works, the signals that give it away, how to investigate it, and the controls that stop it.

Written by **Olasubomi Afonja, CFE**, Lead Fraud Analyst. · [Portfolio](https://olasubomiafonja.github.io) · [LinkedIn](https://linkedin.com/in/olasubomi-afonja)

> This playbook is my own write-up from general industry experience. It contains no employer data, systems, rules or thresholds. Examples are illustrative.

---

## Contents

1. [Duplicate and synthetic identities (loan stacking)](#1-duplicate-and-synthetic-identities-loan-stacking)
2. [Account takeover (ATO)](#2-account-takeover-ato)
3. [Mule accounts](#3-mule-accounts)
4. [Authorised push payment (APP) scams](#4-authorised-push-payment-app-scams)
5. [SIM swap and OTP interception](#5-sim-swap-and-otp-interception)
6. [First-party fraud and bust-out](#6-first-party-fraud-and-bust-out)
7. [Insider and agent-assisted fraud](#7-insider-and-agent-assisted-fraud)
8. [Quick reference: signals to controls](#quick-reference-signals-to-controls)
9. [How I use this playbook](#how-i-use-this-playbook)

Each typology follows the same structure: **How it works → Red flags → How to investigate → Controls → Nigerian context.**

---

## 1. Duplicate and synthetic identities (loan stacking)

**How it works**
One person opens several accounts using different names, phone numbers and identity documents, borrows on each, and defaults on all of them. Some identities are stolen, some are bought, and some are synthetic: real fragments, like a valid BVN or NIN, combined with false details.

**Red flags**
- The same face behind accounts with different names or IDs
- One device, or a small cluster of devices, linked to many accounts
- The same disbursement bank account or wallet shared across "different" customers
- Similar selfie backgrounds, lighting or clothing across accounts
- Several applications within days, each taking the first loan and then going quiet

**How to investigate**
1. Build a link chart from the flagged account: face, device, bank account, phone, email, address.
2. Count how many accounts share each link, and how many of those defaulted.
3. Compare selfies side by side. Hair, glasses and backgrounds change easily, but the face doesn't.
4. Check repayment history across the cluster to estimate total exposure.
5. Decide which account (if any) is genuine, and action the rest as duplicates.

**Controls**
- Biometric face search against all existing customers at onboarding, *before* any loan offer
- Device and payout-account linking with limits on accounts per device or bank account
- A human review step for matches, with clear outcomes: duplicate, genuine, or identical uploads
- Lower first-loan limits for new identities with weak links to real-world history

**Nigerian context**
BVN and NIN checks confirm that an identity *exists*, not that the person holding the phone *owns* it. Face matching against the existing customer base closes that gap.

---

## 2. Account takeover (ATO)

**How it works**
A fraudster gets into a genuine customer's account, then moves the balance out or takes a loan in the victim's name. Common entry points: stolen login details, social engineering ("I'm from customer care, read me the code"), a new device login, or a SIM swap.

A pattern worth knowing: the fraudster fails the face check with their own face, then passes minutes later with the real owner's face, from a photo, a video, or a tricked victim. A check that looks at one selfie at a time misses this.

**Red flags**
- Login from a new device, followed quickly by a change of phone, email or PIN
- Two different faces on one account within a short window
- New beneficiary added and paid within minutes of login
- Loan taken immediately after a device change, often at the maximum amount
- Customer contact shortly after, saying "I didn't do this"

**How to investigate**
1. Rebuild the session timeline: last known-good device, new device, every change and transaction after it.
2. Compare every selfie on the account, including rejected ones.
3. Trace where the money went: beneficiary, bank, and whether it moved on again.
4. Speak to the customer through a verified channel (not the new phone number).
5. Start recovery immediately if funds left the platform.

**Controls**
- Restricted "secure mode" on new devices: lower limits until the device is trusted
- Face history check: compare each new selfie with *all* earlier selfies on the account
- Step-up verification before changing phone, email or PIN
- Delay or hold on first payment to a new beneficiary after a device change
- Customer notifications on every sensitive change

**Nigerian context**
Customer-care impersonation and OTP theft are common entry points. Customer education helps, but controls on new devices and new beneficiaries do most of the work.

---

## 3. Mule accounts

**How it works**
Mule accounts receive and pass on stolen money, breaking the trail between victim and fraudster. Some mules are recruited ("earn money by lending your account"), some are opened with stolen identities, and some are genuine accounts that were sold.

**Red flags**
- New account receiving many inbound transfers from unrelated senders
- Money out within minutes of money in (rapid in-and-out)
- Balance always near zero despite high throughput
- Inbound senders who later report fraud to their own banks
- Activity that doesn't fit the customer's profile (age, occupation, history)
- Several accounts sending to the same outbound beneficiary

**How to investigate**
1. Map inbound senders and outbound beneficiaries for the account.
2. Check whether any senders have reported fraud, or whether other banks have sent recall requests.
3. Look for links to other accounts that share devices, beneficiaries or patterns.
4. Assess whether the holder is complicit, recruited or a victim.
5. Place restrictions, support recovery, and file a suspicious transaction report where required.

**Controls**
- Velocity rules: number of distinct senders and the time between money in and money out
- Holds on large outbound transfers from new accounts
- Network detection: flag accounts that share beneficiaries with confirmed mules
- Fast interbank escalation so funds can be stopped before they move again
- Feeding confirmed mules into industry watchlists

**Nigerian context**
Speed decides recovery. Funds often pass through several accounts across banks within the hour, so real-time interbank escalation and NIBSS watchlist participation are essential.

---

## 4. Authorised push payment (APP) scams

**How it works**
The customer is tricked into sending money themselves: fake investments, fake vendors, romance scams, impersonation of a relative, or a "wrong transfer, please send it back" story. Because the customer authorises the payment, account security checks don't stop it.

**Red flags**
- First-ever payment to a beneficiary, for an unusually large amount
- Payment description mentioning investment, refund, upkeep, or urgent help
- Customer draining savings or taking a loan and sending it out immediately
- Beneficiary account receiving payments from many unrelated people (often a mule)
- Customer under time pressure when contacted

**How to investigate**
1. Take the customer's account of events: who contacted them, how and when.
2. Identify the beneficiary and check it against previous reports and watchlists.
3. Escalate to the beneficiary's bank immediately to try to freeze funds.
4. Check for other victims paying the same beneficiary.
5. Document everything for recovery, reporting and the customer's complaint.

**Controls**
- Warnings at the moment of payment for risky patterns (new beneficiary, large amount, keywords)
- Confirmation of payee name before sending
- Cooling-off periods for first large payments to new beneficiaries
- Beneficiary risk scoring using shared intelligence
- A clear APP fraud policy covering how complaints, investigations and refunds are handled

**Nigerian context**
APP scams generate a large share of fraud desk complaints. Many reported "fraud" cases are actually erroneous transfers, so triage between the two early.

---

## 5. SIM swap and OTP interception

**How it works**
The fraudster gets the victim's phone number moved to a new SIM, usually through social engineering or an insider at a telco agent, then receives the victim's OTPs and resets access to their financial accounts.

**Red flags**
- Victim's phone suddenly loses network
- Password or PIN reset by OTP shortly after a recent SIM change
- Login from a new device right after the reset
- Rapid transfers to new beneficiaries

**How to investigate**
1. Confirm the SIM change date with the customer, and with the telco if possible.
2. Rebuild the timeline of the reset, login, changes and transfers.
3. Trace and attempt recovery of funds.
4. Check whether the same beneficiaries appear in other ATO cases.

**Controls**
- Treat a recent SIM change as a risk signal where telco data is available
- Don't rely on SMS OTP alone for high-risk actions; add device binding or biometrics
- Secure mode with lower limits after resets and new-device logins

---

## 6. First-party fraud and bust-out

**How it works**
A real customer, using their own identity, builds a good repayment record on small loans, then takes the largest loan available and never repays. Sometimes they do this across several lenders at the same time.

**Red flags**
- Good history, then a sudden jump to the maximum loan
- Loans taken with several lenders in a short period (visible in credit bureau data)
- Change of payout account just before the large loan
- Contact details going dead soon after disbursement
- Links to known defaulters through devices or payout accounts

**How to investigate**
1. Compare behaviour before and after the large loan.
2. Check bureau data for recent borrowing elsewhere.
3. Look for links to other defaulted accounts.
4. Separate genuine financial hardship from intent not to repay. They need different responses.

**Controls**
- Gradual limit increases, not sudden jumps
- Credit bureau checks for recent multi-lender borrowing
- Extra checks when the payout account changes before a large loan
- Link analysis to catch repeat defaulters returning under new identities (see typology 1)

---

## 7. Insider and agent-assisted fraud

**How it works**
Someone with internal access, such as staff, contractors or field agents, misuses it: approving fraudulent KYC, leaking customer data, reversing restrictions, or helping outsiders take over accounts.

**Red flags**
- One staff member approving an unusually high share of applications that later default or turn out to be fraudulent
- Restrictions lifted without a recorded reason
- Customer data appearing in phishing or scam attempts
- Access to accounts with no related ticket or case

**How to investigate**
1. Review audit logs for the staff member's actions and approvals.
2. Compare their outcomes with peers doing the same work.
3. Check for links between the staff member and affected accounts.
4. Involve HR and legal early, and preserve evidence.

**Controls**
- Least-privilege access and regular access reviews
- Maker-checker approval for sensitive actions (lifting restrictions, large refunds)
- Every action logged and tied to a case or ticket
- Regular QA sampling of approvals
- A confidential whistleblowing channel

---

## Quick reference: signals to controls

| Signal | Typologies it points to | First control to reach for |
|---|---|---|
| Same face, different identity | Duplicate identity, synthetic identity | Face search at onboarding |
| Different faces, same account | Account takeover | Face history check |
| New device + sensitive change | Account takeover, SIM swap | Secure mode, step-up verification |
| Many senders, money out in minutes | Mule accounts | Velocity rules, outbound holds |
| First large payment to a new beneficiary | APP scam, account takeover | Payment warnings, cooling-off period |
| Max loan after good history | First-party bust-out | Gradual limits, bureau checks |
| One device, many accounts | Duplicate identity, mule network | Device linking limits |
| Restriction lifted without a reason | Insider fraud | Maker-checker, audit logs |

---

## How I use this playbook

- **Training:** one typology per weekly session, using a real (anonymised) case and the red flags above.
- **Rule design:** every red flag is a candidate rule. Test it on past data first and measure how many genuine customers it would catch.
- **Investigation:** the "How to investigate" steps double as a checklist, so cases are handled consistently.
- **Reporting:** tag every confirmed case with its typology, so monthly reports show which patterns are growing.

---

*Suggestions and corrections are welcome. Open an issue or reach me on [LinkedIn](https://linkedin.com/in/olasubomi-afonja).*
