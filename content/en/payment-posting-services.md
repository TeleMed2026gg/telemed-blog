---
title: "Payment Posting Services: Why Clean Posting Drives Clean A/R"
description: "Payment posting services turn ERAs and EOBs into accurate ledgers. Learn what good posting includes, the errors that distort A/R, and when to outsource it."
slug: payment-posting-services
lang: en
date: 2026-11-25
keyword: payment posting services
category: Revenue Cycle
author: rod
status: published
faq:
  - q: "What do payment posting services include?"
    a: "Posting insurance payments from ERAs and paper EOBs, posting patient payments, recording contractual adjustments and denials with their reason codes, reconciling deposits against the bank, and flagging underpayments and denials for follow-up."
  - q: "Should payment posting be automated?"
    a: "Auto-posting of clean 835 files saves time, but someone still has to work exceptions: zero-pay lines, takebacks, unmatched payments, paper EOBs and deposits that don't reconcile. Those exceptions are where most errors hide."
  - q: "How quickly should payments be posted?"
    a: "Most practices aim to post within one to two business days of receiving the remittance. Slow posting delays denial follow-up and patient statements, and makes A/R reports unreliable."
  - q: "When should a practice keep payment posting in-house?"
    a: "When volume is low, most payments auto-post cleanly and one person can reconcile daily without falling behind. Outsourcing pays off when exceptions pile up or posting depends on a single employee."
---

Payment posting services record every insurance and patient payment, adjustment and denial against the right claim line, then reconcile those entries to the bank deposit. Done well, posting is what makes your A/R report trustworthy. Done badly, it hides denials, overstates what patients owe and sends your follow-up team after the wrong claims.

## What payment posting actually involves

Posting looks like data entry. It isn't. Every remittance carries decisions about what to write off, what to bill the patient and what to appeal.

Medicare explains that a remittance advice "provides finalized claim details and includes explanatory claim processing message codes," according to [Noridian's remittance advice guide](https://med.noridianmedicare.com/web/jeb/topics/ra). Those codes come in three layers:

- **Group codes** such as CO (contractual obligation), PR (patient responsibility) and OA (other adjustment). Noridian notes that CO amounts may not be billed to the patient.
- **Claim Adjustment Reason Codes (CARCs)**, which explain why a line was paid less than billed.
- **Remittance Advice Remark Codes (RARCs)**, which add detail about how the claim was adjudicated.

[CAQH CORE's rule on CARCs and RARCs](https://www.caqh.org/sites/default/files/core/Payment-Remittance-CARCs-RARCs-Rule.pdf) exists because payers use these codes in many different combinations, and providers have to interpret them. X12 also updates the code lists three times a year, so a posting team can't rely on memory.

A complete posting workflow covers:

1. Receiving 835 ERAs and scanning paper EOBs and patient checks.
2. Auto-posting clean lines and routing exceptions to a person.
3. Posting contractual adjustments with the correct group and reason codes.
4. Recording denials as denials, not as zero-dollar payments or write-offs.
5. Moving patient responsibility to the patient balance so statements go out.
6. Reconciling the day's posted total to the bank deposit.
7. Sending denials and underpayments to the follow-up queue the same day.

## Electronic remittance helps, but it doesn't post itself

Most medical payers now send electronic remittances. The [2025 CAQH Index](https://index.caqh.org/hubfs/Index/CAQH_IndexReport_2025_Executive%20Report_v6.pdf) reports that 87% of medical remittance advice transactions were fully electronic, a slight drop from the prior year, and 78% of claim payments moved electronically. The same report puts the remaining medical industry savings opportunity from further automation at $18.7 billion.

That still leaves a share of payments arriving on paper, and it doesn't solve the harder problem. Auto-posting rules handle predictable lines well. They struggle with:

- Recoupments and takebacks that offset a payment on an unrelated claim.
- Provider-level adjustments (PLB segments) that don't tie to a single patient.
- Secondary payments that need the primary EOB attached.
- Lump-sum deposits that don't match a single ERA.
- Bundled or partially denied lines that the rules post as paid.

Each of those needs someone who reads the remittance and decides what it means.

## The posting errors that distort A/R

When posting goes wrong, the A/R report still balances. That's what makes these errors expensive: nobody notices until a claim ages past the appeal window.

| Posting error | What it looks like in A/R | Real consequence |
|---|---|---|
| Denial posted as a contractual write-off | Claim shows as closed | Appealable revenue is gone and the denial never gets worked |
| Zero-pay line left open with no note | Claim looks unpaid and pending | Follow-up team calls the payer for a claim that was already denied |
| Patient responsibility not transferred | Patient balance stays at zero | No statement goes out and collectible money ages |
| Underpayment posted as paid in full | Claim closes at a lower amount | Contract variance is never identified or disputed |
| Takeback posted to the wrong claim | Two claims show wrong balances | Reconciliation fails and credit balances build up |
| Deposits not reconciled daily | Bank and system don't match | Missing payments go unnoticed for weeks |

Clean posting is also what makes denial work possible. You can't fix denial patterns you never recorded. If your denial reports look suspiciously quiet, check how denials are being posted before you celebrate. We cover the follow-up side in our guide to [denial management services](/blog/denial-management-services/).

## How to check whether your posting is healthy

You don't need a full audit to find out. Pull these five checks for the last 30 days:

1. **Posting lag.** Days between remittance date and posting date. More than two or three business days is a warning sign.
2. **Unapplied cash.** Payments sitting in suspense or unapplied accounts. Any meaningful balance means someone is behind.
3. **Deposit reconciliation.** Did every day's posted total match the bank? List every day it didn't.
4. **Denial codes on write-offs.** Run adjustments by reason code. Denial-type CARCs posted as contractual adjustments are lost revenue.
5. **Credit balances.** A growing list usually means takebacks or duplicate payments are being posted wrong.

Credit balances deserve attention on their own. Overpayments from government payers carry repayment obligations, so they need a documented process, not a backlog.

## When to outsource payment posting

Outsourcing posting makes sense when:

- Posting depends on one person, and vacations or turnover create backlogs.
- Exceptions pile up because the biller also does coding, follow-up and phones.
- Unapplied cash or credit balances keep growing.
- You already outsource follow-up and want the same team to see the remittance data.

It may not make sense when your volume is small, nearly all payments auto-post cleanly, and someone in the office reconciles every day without falling behind. In that case, a monthly review of the five checks above may be enough. If you're weighing the bigger picture, our guide to [RCM for small practices](/blog/rcm-for-small-practices/) covers when outsourcing pays off and when it doesn't.

## What to ask a payment posting vendor

- Do you post in our practice management system, or in a separate tool?
- How do you handle paper EOBs, lockbox files and patient checks?
- What is your posting turnaround, and how is it measured?
- How do you post denials, and where do they go next?
- Who reconciles to the bank, and how often?
- How are credit balances and overpayments reported to us?
- Do the people who post also work follow-up, or is there a handoff?

On the security side, ask what system access the team needs and how PHI exposure is limited. We sign a Business Associate Agreement (BAA) with healthcare clients and design access so each person sees only what the task requires. You can see how we approach this on our [services page](https://telemed.com.co/us/#services).

## Key takeaways

- Payment posting decides whether your A/R report reflects reality. Errors don't show up as imbalances; they show up as lost revenue.
- Remittances are mostly electronic, but exceptions such as takebacks, PLB adjustments and secondary payments still need a person.
- Denials posted as write-offs are the most expensive posting error because nobody works them.
- Check posting lag, unapplied cash, daily reconciliation, denial codes on write-offs and credit balances every month.
- Outsource posting when exceptions outgrow your team, not just to cut payroll.
