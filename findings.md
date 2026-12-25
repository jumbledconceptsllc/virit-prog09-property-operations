# Program 9 — Property Operations / Leasing / Maintenance — findings

Dec 24, 2026. Fake data only. Property-management buyer end of the spectrum.
Tony send HELD until all 12 programs exist — nothing sent.

## Status: BUILT and journey-tested Dec 24, 2026

Stack prog-09-property-operations (stk_m8p9avpib7h5): 22 components,
9 tables, search index po-listings, 12 flows. Journey tag pogdngf.
Frontend site files ready with `__CLIENT_KEY__` placeholder; publish awaits
client key + repo + Pages, same as programs 1–8.

Components (catalog-verified Dec 24, no substitutions): access-control,
auth-tokens, password-hasher, one-time-codes, calendar-files, dates, money,
pdf-builder, templates, qr-generator, code-scanner, file-storage,
search-engine, cache, flagsmith-flags, input-validation, geo, cron-schedule,
ids, python-slugify, humanize, push-notifications. Bundles touched: auth-kit,
document-kit, notifications-kit, validation-kit, scanning-suite territory.

Design: 9 tables (po_units, po_tenants, po_applications, po_leases,
po_charges, po_maintenance, po_vendors, po_audit, po_notifications),
12 flows (poSetupUnit demo setup, poApply, poDecideApplication, poSignLease
sign+move-in, poChargeRent, poPayRent, poMaintenanceSubmit,
poMaintenanceAssign, poMaintenanceComplete, poMoveOut, poVerifyAccess,
poPublicSearch). State machines: unit listed→occupied→listed, application
submitted→approved/denied, lease active→ended, ticket
open→assigned→completed. Casbin: PM-1 manager (decide, sign, charge,
assign, moveout); tenant/vendor rights are actor==row-field checks.
Public index po-listings holds unit name/address only — tenant
name/email/phone are never indexed. Resident access is a cache key
(tenant_code → lease code), deleted at move-out.

What works: setup+listing indexed 2,397ms; public search found listing
658ms, private tenant token found 0 (487ms); unknown unit 404; apply
1,260ms; duplicate application 409 unique; second applicant applies 824ms;
self-approve 403; sign before approval 409; manager approves both
683/803ms; re-decide 409; tenant signs 403; sign lease agreement PDF+QR
stored, listing removed from public search, 1,773ms; **second lease on
same unit (overlap) 409** 423ms; apply to occupied unit 409; public search
after signing found 0; stranger verify 403; resident verify valid 459ms;
tenant charges rent 403; charge $1,450+$50=$1,500 525ms; duplicate charge
409; other tenant pays 403; overpay 400 ($gt guard works); pay $1,000
543ms; move-out with balance due 409; non-resident maintenance 403;
ticket submit 723ms; complete-before-assign 409; tenant assigns 403;
unknown vendor 404; assign 575ms; re-assign 409; wrong vendor 403;
vendor completes 645ms; re-complete 409; pay remaining $500 1,782ms;
tenant move-out 403; move-out 847ms (unit re-listed, tenant former, cache
deleted); re-move-out 409; **former-resident verify 409 "resident access
ended"** 457ms; cache get after move-out returns {}; former-resident
maintenance 409; former-resident payment 409; public search listing back
328ms, private token still found 0. Consistency: ledger rows charges
150,000¢ − payments 150,000¢ = 0 = lease balance_cents; agreement text,
lease row, and unit rent all $1,450.00 / 145,000¢. Warm steps mostly
328–847ms.

## Defects

### VIR-PO-001 S1 — Flagsmith cold start 503 after 75.4s (known recheck)
flagsmith-flags.getFlag {name:"po-auto-renew"} first call → 503
component_unavailable after 75,433ms, retryable, "still starting… up to
4 minutes". Same class as prog02/04/06/07/08.

### VIR-PO-002 S2 — no date-interval logic: backdated lease signs, future lease blunt-blocked
Overlap prevention is unit-status only. A lease for 2026-01-01→2026-12-31
(entirely in the past) signed successfully in 778ms once the unit was
re-listed — no start<end, start-not-in-past, or interval-overlap check is
expressible in-flow (no date comparison). The flip side: a legitimate
future lease starting after the current term cannot be signed while the
unit is occupied, because "listed" is a blunt lock, not a calendar.

### VIR-PO-003 S2 — dates.isValidDate still accepts Feb 30 (known recheck)
{"date":"2027-02-30"} → valid:true (1,322ms first call, 396ms warm).
A lease startOn of Feb 30 would pass the sign guard.

### VIR-PO-004 S2 — search auto-index absent (known recheck)
Direct data.insert unit "directonlypogdngf" → poPublicSearch found 0.
Only flow-indexed listings are discoverable; a unit created outside the
setup flow is invisible to the public.

### VIR-PO-005 S2 — no flow arithmetic: ledger totals caller-computed
Charge total (rent+fee) and every new balance are caller-supplied inputs;
the flow cannot compute rent+fee or balance−payment, so a caller bug
silently desyncs po_charges from po_leases.balance_cents. The overpay
guard ($gt) and balance-due move-out guard do work in-flow.

### VIR-PO-006 S3 — first-call latency spread, incl. a 19.6s refusal
Sign-before-approval refusal took 19,593ms cold (guard path only, no PDF
rendered) vs 423–778ms warm sign attempts; setup 2,397ms; geo distance
first call 2,606ms; cron nextRun 1,333ms. Warm journey steps 328–847ms.

### VIR-PO-007 S3 — schema discovery by trial and error (known class)
catalog.search takes {search}, not {query} (400 schema error taught it);
removeDocumentsAbout requires {index, field, value}, learned from the
schema error. Errors are clear, shapes unguessable.

ntfy publish = server storage only, no device proof (known unproven).
Note: journey's boolean printouts for search checks echo the query string,
so "leaks True" lines in the raw log are test-script artifacts — the
actual search results were hits:[] / found:0 in every private-token and
direct-insert check.
