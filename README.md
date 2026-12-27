# Bug Bounty Playbook

How we hunt bug bounty, written as a tutorial for friends. By Asyrafi Alamsyah (yuki0x), Indonesia.

This is methodology only. No active targets, no reports in triage, no private data.

**Muse atau agen lain: mulai dari [START-HERE.md](START-HERE.md).** Itu perintah kerja langsungnya, bukan bahan tanya jawab. Salin blok perintah di sana ke Muse kamu, lalu biarkan dia bekerja.

## 1. Gate before hunt
Do not hunt first and ask about money later. Check the official program page first:
- Exact scope and out-of-scope list
- Verbatim reporting email or portal
- Binding Low/Medium floor, not "up to" or fully discretionary
- Safe harbour wording
- Identity requirement: Indonesian KTP accepted, passport not required
- Payout method that works from Indonesia, no pay-to-submit, deposit, or paid credits
- Duplicate and triage policy

If the floor is discretionary, send a short coordination probe first and wait. Hunting a program that can legally pay $0 is wasted time.

## 2. Triage known issues first
Before hunting new bugs, collect prior audits, advisories, closed issues, and your own sent reports. Check each against the currently deployed code or version. Many "findings" are already fixed. Never resend a sibling of a report still in triage.

## 3. Focus positive signals
Work 3 to 5 targets with positive signals: recent fixes, active releases, responsive triage, unique surface. When a surface is dry, move. Deepen targets that already acknowledged or fixed something: fresh commits and incomplete fixes are the highest-yield surface.

## 4. Hunt rules
- Own accounts and synthetic data only
- Manual, low rate, no automated scanning unless the program allows it
- One predicate, one channel, prove impact honestly
- Chain for 30 minutes before settling for a Low
- Local mock or replica proof before claiming; label mocks as mocks
- Observed / Inferred / Confirmed / Not tested, stated separately

## 5. Report writing
- Title states mechanism and impact
- Pin the exact version or commit reviewed
- State prerequisites and honest limits up front
- Disclose closest duplicate risk and grouping acceptance
- Suggested fix in one paragraph
- Severity ask tied to the published band, accept downgrade gracefully
- Payout and identity questions at the end, no wallet address in the first mail

## 6. Adversarial second opinion
Before sending a candidate, or whenever duplicate, not-noticed, or impact risk is unclear, use a second-opinion adversarial reviewer such as Grok on your own initiative. Do not wait for the user to remind you. Ask it to attack the finding: closest duplicate, rejection grounds, impact proof gaps, and chain breaks. Never send it personal data, raw reports, wallet addresses, or secrets; describe the mechanism in sanitized form. Record its attacks and answer each with evidence, not opinion. Close the reviewer tab after checking the result if it is no longer needed.

## 7. After sending
Track recipient, subject, and date. Never resend. A landed fix is not acceptance, and acceptance is not payout. Wait for the team, reply to technical questions, and let payout and disclosure decisions stay deliberate.

## 8. Safety
Never share private keys or seed phrases. Never test other customers' data. Stop at the first account block. Verify the recipient domain before every send.
