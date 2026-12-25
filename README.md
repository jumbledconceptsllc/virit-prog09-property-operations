# ViRit Program 9 — Property Operations / Leasing / Maintenance

Live demo frontend for a ViRit backend stack (`prog-09-property-operations`,
`stk_m8p9avpib7h5`). Fake data only.

Journey: unit listing (public search, no tenant PII) → two applications →
manager approval (self-approve refused) → lease signing with agreement
PDF+QR and listing removal → second lease on the same unit refused
(overlap) → rent charge/payment ledger → maintenance ticket
tenant → manager → vendor → move-out → former-resident access fails,
unit re-listed.

Backend: 22 components, 9 tables, 12 guarded flows, search index
`po-listings`. The page calls ViRit with a scoped client key limited to
the `po*` flows. Fresh unit/tenant/vendor codes per page load.
Findings: [findings.md](findings.md).
