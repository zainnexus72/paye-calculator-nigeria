# PAYE Calculator Nigeria

Single-file static site (inline CSS/JS), black/white theme with dark/light toggle.
Placeholder live URL: https://paye-calculator-nigeria.pages.dev/ (replace everywhere
if Cloudflare assigns a suffixed subdomain).

## Scope
Tax only (delegated decision P1): chargeable income, band-by-band breakdown,
annual PAYE, monthly even-month estimate, effective rate, pay after PAYE only
(labelled before other deductions). Full gross-to-net is the Salary site;
the two cross-link.

## Inputs
- Monthly gross pay (₦)
- Basic / housing / transport per month (pension base)
- Employee pension per month (optional override; default 8% of basic+housing+transport)
- NHF per month, health insurance per month
- Annual rent actually paid (relief = min(20% × rent, ₦500,000))
- Other eligible deductions per year, confirmed exempt income per year

## Formula / rules (2026 rules, checked 30 Dec 2026)
Nigeria Tax Act 2025, in force 1 Jan 2026. Annual chargeable income bands:
first ₦800,000 at 0%, next ₦2,200,000 at 15%, next ₦9,000,000 at 18%,
next ₦13,000,000 at 21%, next ₦25,000,000 at 23%, above ₦50,000,000 at 25%.
No CRA, no 1% minimum tax. Employment income ≤ ₦70,000/month exempt.
Chargeable = annual pay − eligible deductions − rent relief (floor ₦0).
Monthly PAYE = annual PAYE ÷ 12 (even-month estimate, labelled as such).

## Sources
- Nigeria Tax Act 2025 gazette: https://lirs.gov.ng/assets/docs/Gazette%20-%20NIGERIA%20TAX%20ACT,%202025.pdf
- Nigeria Revenue Service: https://www.nrs.gov.ng/page/nigeria-tax-reform-bill
- PwC Nigeria (secondary): https://taxsummaries.pwc.com/nigeria/individual/taxes-on-personal-income
- Full research: ../../research.md (PAYE section, items I1/I2/I16)

## Verification (30 Dec 2026, scripted)
- JS syntax: both inline scripts pass `node --check`.
- T1 ₦300k/mo example: chargeable ₦2,965,800; PAYE ₦324,870/yr, ₦27,072.50/mo — PASS
- T2 ₦5m/mo: chargeable ₦55,660,000; PAYE ₦11,845,000/yr, ₦987,083.33/mo — PASS
- T3 ₦70,000/mo minimum wage: PAYE ₦0 — PASS
- Boundaries: chargeable ≤ ₦800,000 ⇒ ₦0; chargeable ₦3,000,000 ⇒ ₦330,000 — PASS
- Negative/blank/non-numeric inputs clamped, no NaN — PASS
- Duplicate IDs: none (33 IDs). JSON-LD parses. Ad slots: exactly 13
  (728×90 ×4 with 320×50 mobile fallback, 300×250 ×4, 320×50 ×3, 160×600 rails ×2).
- localStorage stores theme only; no financial inputs stored or sent.
- Overflow: no fixed page widths; tables scroll inside wrappers; rails hidden
  below 1420px. Live mobile visual check still required after deploy.

## Enemy-eye flaws found and fixed
- Ad slot count was 12 on first pass → added in-feed 320×50 slot, now 13.
- Pension base could exceed gross silently → on-page warning added.
- Deductions above income could imply negative chargeable income → floored at ₦0 with note.
- "Take-home" wording would overclaim on a tax-only page → renamed
  "Pay after PAYE only" with before-other-deductions note + Salary cross-link.

## TODO before launch
- [ ] Confirm real Cloudflare Pages URL; update canonical/OG/Twitter/JSON-LD/sitemap/robots if suffixed.
- [ ] Add Google site-verification meta tag (HTML comment placeholder in <head>; same tag all 7 sites).
- [ ] Live check at mobile width: theme toggle, calculator, layout, ad slots.
- [ ] Re-verify ₦70,000 minimum wage and bands if rules change; update "checked" date.

- Ads implemented locally 2026-12-30: real Adsterra clean banner units (728x90/300x250/320x50/160x600) in all 13 slots via same-origin `ad-frame.html` (key/size whitelist validation). Pending: push, deploy, live verification. Note: Adsterra has no finance category (Other used) and no gambling blocklist control was found; adult ads OFF. Gambling is not claimed blocked.

- Mobile ad-placement polish 2026-12-30: result amounts nowrap (no mid-number splits), tables fit 390px, sticky-ad footer padding + safe-area, exact-size centred ad slots, 44px tap targets. Pending: push, deploy, live mobile check.
