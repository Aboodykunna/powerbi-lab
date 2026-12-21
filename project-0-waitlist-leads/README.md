# Pre-Launch Waitlist & Paid Media Analysis (Power BI)

**Business questions:**
1. Is the pre-launch WhatsApp waitlist big enough, clean enough, and who do we message first at launch?
2. What did each real lead cost, and where should the next riyal go?

**Data:** 253 waitlist signups (241 unique leads) for a KSA DTC beverage brand, May 27 to Jun 25, 2026. De-identified: no names, phones or emails. Joined with the Meta Ads daily export for the same window (1 campaign, 542 rows: day × platform × placement × device). SAR values are scaled by a constant factor for confidentiality; percentages and comparisons are unaffected. Raw data is not included in this repo.

### Page 1: Waitlist
![Report](screenshots/report.png)

### Page 2: Paid Media
![Paid Media](screenshots/paid-media.png)

## Model
Star schema built in Power BI (web):

```
                 Date (1)
               ↙          ↘
        Leads (*)        Ads (*)
               ↖          ↗
                Source (1)
```
Two fact tables (`Leads` from the CRM, `Ads` from Meta) share the `Date` and `Source` dimensions, so a measure can divide Meta spend by CRM leads.

- `Date`: calculated table (`CALENDARAUTO`), 1 row per day
- `Source`: channel dimension (Instagram / Facebook / Meta Other = Paid Social, Direct = Unattributed)
- `Ads`: fact table, 1 row per day × platform × placement × device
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
| CPL (CRM) | Real cost per lead: Meta spend ÷ CRM leads | Cross-fact ratio through shared dimensions |
| Attribution Gap | Leads Meta claims minus leads the CRM credits | Compare two sources of truth |
| CTR vs CTR (Wrong) | Ratio of totals vs average of row ratios | Never aggregate a ratio |

## Findings
1. **241 unique leads from 253 signups.** 12 people signed up twice: the highest-intent group, messaged first.
2. **Signup pace doubled.** The 7-day average rose from about 5.5/day in early June to about 10.9/day by Jun 23. Demand was still accelerating when the list closed.
3. **Instagram 45.2%, Facebook 35.3%, Direct 19.5%.** About 1 in 5 leads has no source. That is an attribution gap (missing UTMs on bio links and shares), not organic demand.
4. **96.3% send-ready** (232 of 241). 8 need phone recovery, 1 is junk. Every wave is 95%+ clean.
5. **Don't segment GCC leads by IP.** IP geo says 23 leads (9.5%) are outside KSA; every phone number is a Saudi +9665 mobile. IP here is VPN noise, so the phone prefix is the reliable geo signal.

### Paid media (Part B)
6. **Facebook delivered real leads about 39% cheaper than Instagram** (CRM CPL 7.54 vs 12.35), yet Instagram took **65.9% of spend** for **45.2% of leads**. Meta's own numbers shrink that gap (8.97 vs 7.13), so the platform view alone would hide it.
7. **Meta claims 244 leads; the CRM credits 194 to Meta platforms.** The over-claim (+50, mostly Instagram) almost equals the 47 "Direct" leads, and Meta's total matches the full list (241). Most "Direct" leads were likely paid traffic that lost its UTM tag. The fix is tracking, not budget.
8. **Averaging CTR overstates it by 81%** (4.35% vs 2.40%). Hundreds of tiny placement rows (1 impression, 1 click = 100% CTR) get equal weight. Every ratio here is built as sum ÷ sum.
9. **Audience Network bought clicks, not leads:** 306 link clicks, 1 lead. It inflates click metrics and should be excluded.

## Data quality notes
- Jun 25 is a partial day (list exported that day), so the final dip is not a real drop.
- Meta platforms without a CRM source (Audience Network, Threads, Messenger) are grouped as "Meta Other" (2.7% of spend). Blank clicks and results in the export are treated as 0.
- 1 lead has no signup date (Cohort "Unknown"). It is counted in totals but drops out of date-filtered views.
- Built in Power BI service (web). The Date table is not explicitly marked as a date table (not available in web modeling); the relationship uses a Date-type column, so time intelligence works.

## What I'd do next
- Fix UTM persistence on the landing page (in-app browsers), then re-measure the Direct share.
- Run a budget test shifting spend from Instagram to Facebook feed, with CRM CPL as the success metric.
- Exclude Audience Network from lead campaigns.

**Tools:** Power BI (web), Power Query, DAX, star schema modeling (2 fact tables), Meta Ads Manager
