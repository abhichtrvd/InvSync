# 001 — Project Vision

## What InvSync Is

InvSync is a two-layer inventory/business intelligence system built on top
of ERPNext:

- **ERPNext (execution/compliance layer):** owns GST, accounting, ledgers,
  statutory reports. This is the system of record for compliance.
- **InvSync (control/intelligence layer):** owns inventory truth, pricing,
  discounts, AI decisioning, and the user-facing dashboard/UI. This is the
  system of record for *decisions*.

Flow: `User / App / Dashboard → InvSync → Integration Layer → ERPNext`

## First Vertical: Homeopathic Wholesale

The first real deployment target is DN Homoeo Global — a wholesale
homoeopathic medicine supplier (dilutions, mother tinctures, bio-chemic
salts, patented remedies) serving doctors, pharmacies, and distributors.
The domain model (Potency, Packing Size, Medicine Type, Batch) is designed
around this vertical first, but the architecture is meant to generalize to
other pharma/FMCG/distributor businesses later.

## Why Not Just Use ERPNext As-Is

ERPNext gives correct, compliant records. It doesn't give real-time
decision support at the moment a purchase or sale is happening — supplier
switching, target-proximity nudges, gap prediction, anomaly detection. That
layer is what InvSync adds, without ever touching ERPNext core.

## Long-Term Vision — "Compounding Advantage Engine" (PSOS)

Four compounding loops the system is meant to build over time:

1. **Data loop** — every transaction improves future predictions.
2. **Network loop** — more dealers on the platform → better price/supply
   intelligence for everyone.
3. **Decision loop** — AI Inspector + Control Tower reduce bad purchase/
   pricing decisions over time.
4. **Trust loop** — compliance-first design keeps DN Homoeo Global and
   distributor partners confident in the numbers.

The long-run goal is to become the intelligence layer behind medicine
movement in the Indian pharmacy/wholesale market, not just an ERP.

## Non-Negotiable Principles

1. **Never modify ERPNext core.** All custom logic lives in a separate
   `InvSync` Frappe app.
2. **Documentation-first.** No feature is implemented without a spec in
   this repo.
3. **Manual → Semi-Auto → Auto.** Every AI-driven feature (pricing,
   reordering, supplier switching) ships with a manual override and a
   staged rollout to full automation — never automation-only from day one.
