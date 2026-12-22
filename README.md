# MedPulse RCM — Automated Reporting & Performance Digest

**Campaign ID:** `MP-2027-Q1-PA` (Live 30-Minute Webinar on Cutting Prior-Auth Denials)  
**Data Notice:** All files in `fixtures/` are **synthetic sample data** created to demonstrate automated reporting, anomaly detection, and digest generation.

## What This Tool Does
Ingests four weekly campaign exports (`email_sends.csv`, `linkedin_ads.csv`, `webinar_events.csv`, and `sales_followup.csv`), runs deterministic math checks to catch problems, and produces a clean one-page executive digest with bounded AI recommendations.

## Deterministic Anomaly Rules (Zero AI)
1. **Email Bounce Spike:** Flag any email list where `bounces / delivered > 2.0%`.
2. **Zero-Conversion Ad Spend:** Flag any LinkedIn ad where `spend_usd > $500` and `signups == 0`.
3. **Missing Source Tracking:** Flag any webinar registrant row where `source` is blank.
4. **Sales Follow-Up SLA Breach:** Flag any `Tier 1` hospital attendee where `status == "Untouched"` and `days_to_first_touch > 2.0`.

## Planned AI Guardrail
- AI only reads the **pre-computed metrics and triggered flags** (never raw CSV rows).
- Generates a 3-sentence executive summary and 2–3 concrete next-step recommendations.
- Includes a template fallback if rate-limited (`429`) so the digest still renders completely.
