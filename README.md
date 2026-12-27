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

## 5. Coverage matrix: do not stop at basic IDOR
Basic cross-tenant IDOR, search, and direct-ID swapping are only a fast first screen. On a mature program that lane is usually exhausted, so a clean basic result is not a clean target. Before calling a target clean or moving on, pick deeper lanes from this matrix, only where the written scope allows them:

- Auth and session: login, logout, password reset, MFA, session fixation, token scope and expiry, OAuth redirect and state
- Invite and revocation: invite acceptance by the wrong account, revoked member or token still working, pending invite reuse
- Role escalation: low-privilege role reaching admin actions through UI, API, or bulk operations
- API and MCP: undocumented endpoints, alternate versions, GraphQL fields, MCP tools acting outside the caller's tenant or role
- File, export, and import: export of another tenant's data, import overwriting records, attachment and signed-URL access after revocation
- Webhook and safe SSRF: webhook targets, URL fetchers, and previewers reaching internal or other-tenant resources, tested only against your own canary endpoints
- Sanitized XSS: stored or reflected script execution in your own test records, proven without touching other users
- CSRF: state-changing actions without token or origin checks, on your own accounts
- Race and business logic: double-spend of credits, coupon or limit reuse, check-then-act gaps, workflow steps skipped out of order
- Billing and plan: plan limits bypassed, trial or seat counting errors, downgrade keeping paid features
- Env and secret scope: environment variables, API keys, and secrets visible to the wrong role, scope, or tenant
- Deployment protection: protected previews, password or SSO gates, and bypass links behaving differently per role or tenant
- Sharing links: anyone-with-link versus member-only settings, link revocation, expired or regenerated links still working
- Audit log: sensitive actions missing, forgeable, or visible across tenants
- Notification leak: email, push, or in-app notifications revealing another tenant's names, records, or canary content
- Mobile and deep link: deep links opening records without the web permission check, cached data after logout or account switch
- Dependency and incomplete fix: known CVEs in shipped dependencies, and variants of recently fixed bugs on sibling endpoints

Choose lanes by delta, not by habit: recent releases, fresh commits, incomplete fixes, known issues, and newly added surfaces decide which two or three lanes get real time. Record coverage per target as covered, not covered, or not in scope, with date and version. Never report a target clean when only the basic lane ran; say which lanes ran and which did not.

Kill criterion: park the target when the basic lane and the chosen deep lanes are clean, the remaining lanes are out of scope or need a paid plan, real customer data, or another person's account, or the only findings left are metadata-only or exact duplicates of known issues. Record the kill reason, then move to the next target without re-running the same basic screen.

## 6. Report writing
- Title states mechanism and impact
- Pin the exact version or commit reviewed
- State prerequisites and honest limits up front
- Disclose closest duplicate risk and grouping acceptance
- Suggested fix in one paragraph
- Severity ask tied to the published band, accept downgrade gracefully
- Payout and identity questions at the end, no wallet address in the first mail

## 7. Adversarial second opinion
Before sending a candidate, or whenever duplicate, not-noticed, or impact risk is unclear, use a second-opinion adversarial reviewer such as Grok on your own initiative. Do not wait for the user to remind you. Ask it to attack the finding: closest duplicate, rejection grounds, impact proof gaps, and chain breaks. Never send it personal data, raw reports, wallet addresses, or secrets; describe the mechanism in sanitized form. Record its attacks and answer each with evidence, not opinion. Close the reviewer tab after checking the result if it is no longer needed.

## 8. After sending
Track recipient, subject, and date. Never resend. A landed fix is not acceptance, and acceptance is not payout. Wait for the team, reply to technical questions, and let payout and disclosure decisions stay deliberate.

## 9. Safety
Never share private keys or seed phrases. Never test other customers' data. Stop at the first account block. Verify the recipient domain before every send.
