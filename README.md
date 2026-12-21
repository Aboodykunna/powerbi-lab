# Pre-Launch Waitlist Analysis (Power BI)

**Business question:** Is the pre-launch WhatsApp waitlist big enough, clean enough, and who do we message first at launch?

**Data:** 253 waitlist signups (241 unique leads) for a KSA DTC beverage brand, May 27 to Jun 25, 2026. De-identified: no names, phones or emails. Raw data is not included in this repo.

![Report](screenshots/report.png)

## Model
Star schema built in Power BI (web):

```
        Date            Source
          │ 1             │ 1
          ▼ *             ▼ *
          └──── Leads ────┘
```

- `Date`: calculated table (`CALENDARAUTO`), 1 row per day
- `Source`: channel dimension (Instagram / Facebook = Paid Social, Direct = Unattributed)
- `Leads`: fact table, 1 row per unique lead
- Active relationship on `SignupDate`, inactive on `LatestSignupDate` (used with `USERELATIONSHIP`)

![Model](screenshots/model.png)

## Measures
All DAX is in [`measures.dax`](measures.dax). Highlights:

| Measure | What it answers | CALCULATE pattern |
|---|---|---|
| Lead Share % | What part of the whole list each channel brings | Remove Source filters in the denominator |
| Send-Ready Rate | % of leads ready for WhatsApp, within any slice | Filter the numerator only |
| Leads by Latest Signup | When leads last showed intent | Switch to the inactive date relationship |
| IG Leads | Pinned reference that ignores channel selections | Override one filter, remove another |

## Findings
1. **241 unique leads from 253 signups.** 12 people signed up twice: the highest-intent group, messaged first.
2. **Signup pace doubled.** The 7-day average rose from about 5.5/day in early June to about 10.9/day by Jun 23. Demand was still accelerating when the list closed.
3. **Instagram 45.2%, Facebook 35.3%, Direct 19.5%.** About 1 in 5 leads has no source. That is an attribution gap (missing UTMs on bio links and shares), not organic demand.
4. **96.3% send-ready** (232 of 241). 8 need phone recovery, 1 is junk. Every wave is 95%+ clean.
5. **Don't segment GCC leads by IP.** IP geo says 23 leads (9.5%) are outside KSA; every phone number is a Saudi +9665 mobile. IP here is VPN noise, so the phone prefix is the reliable geo signal.

## Data quality notes
- 1 lead has no signup date (Cohort "Unknown"). It is counted in totals but drops out of date-filtered views.
- Built in Power BI service (web). The Date table is not explicitly marked as a date table (not available in web modeling); the relationship uses a Date-type column, so time intelligence works.

## What I'd do next
Join Meta Ads daily spend to the same Date and Source dimensions to calculate CPL by channel, and compare share of leads vs share of spend.

**Tools:** Power BI (web), Power Query, DAX, star schema modeling
