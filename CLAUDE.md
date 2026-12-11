# Reputation Resolutions — KPI Dashboard

Single static `index.html` (dark theme) that reports KPIs for Reputation Resolutions, an
online reputation-management company. Data is pulled live from **HubSpot CRM (portal
21116307)** and **monday.com**, then hand-written into the HTML. Deployed via GitHub Pages
from `main`. There is no build step — edit `index.html` directly.

## Operating rules (HubSpot) — do not break these
- **Never bulk-enroll existing records into a workflow without asking first.**
- **Turn workflows OFF, never delete them.**
- **Relabel property options, never delete them.**
- When closing a deal, a **Closed Lost Reason is required** (conditional-logic rule on the
  Closed Lost stage in the Sales, Outreach, and Cold Leads pipelines).

## Closed Lost → Cold Leads system (set up 1 Nov 2026)
**Auto-close of unreached inbound leads** — three contact workflows, same logic: wait 14
days, then a "reached, booked or won" check (meeting booked known, OR Recent Deal Close Date
known, OR an associated call outcome = Connected / Meeting booked). If nothing matched, set
the deal to Closed Lost with a reason.
- `1885443849` Hot & Warm – close if never reached → **Unresponsive**
- `1880158781` Stalled – task then email cadence → **Unresponsive**
- `1882115139` Cold – email then close:
  - Lead Status = Unqualified (set by website wizard) → closes immediately, reason **"Not a
    service we offer"** (internal value `Missing key feature`), no email.
  - Other Cold → sequence or nothing, then 14 days → reason **Low Quality Lead**.
- "Price too high" is **no longer** set automatically.

**Recycling** — `1914938041` "Closed Lost 90 days → Cold Leads (Identified)" (deal-based, ON):
- Trigger: stage = Closed Lost (Sales or Outreach) AND reason in {Unresponsive, Not the right
  time, Price too high, Lost to competitor}.
- Waits 90 days; skips if reopened or contact Lead Tier = Do Not Book; else moves deal to
  **Cold Leads Pipeline → Identified (stage 62397017)**.
- Never recycles: Low Quality Lead, Not a service we offer, Other, or no reason.
- 99 existing matching deals were hand-enrolled 1 Nov 2026; they move ~30 Jan 2027.
- Stale Outreach deals (90 days no activity) also land in Cold Leads → Identified via
  `1712878950`.

**Inside Cold Leads**
- `1914938496` "meeting booked → Call Scheduled" (deal-based, ON): a deal in Cold Leads
  Identified/Outreach/Nurturing with an associated meeting starting after yesterday moves
  (that deal only) to **Cold Leads → Call Scheduled (62397018)**. Works with any meeting link.
- Old `369521483` is OFF (fired on two retired links, moved every deal on the contact).
- Cold Leads deals that reach Closed Lost do **not** recycle again — final.
- Rep path: Identified → Outreach (when work starts) → Nurturing / Call Scheduled (auto) /
  Closed Lost with a reason.

## HubSpot query notes (`query_crm_data`)
- The tool parameter is **`sql`** (not `query`). Missing it returns "[sql] Missing required field".
- Unsupported: `DISTINCT`, `AS` aliases, `CASE WHEN`, string funcs, `COALESCE`, `HAVING`,
  `JOIN`/subqueries, `associations.OBJECT` in SELECT. One object type per query.
- Use `COUNT(*)` (not `COUNT(hs_object_id)` — that sums the IDs). For money use
  `amount_in_home_currency`.
- Only one `DATE_TRUNC` per query; for multiple date filters use range comparisons
  (`>= '2026-10-01' AND < '2026-11-01'`).
- Stage-entry dates: `hs_v2_date_entered_<stageid>`.

### "Calls Booked" metric — use this, nothing else
- **Definition:** a deal with the **`call_outcome`** property set (Showed / No Show / Cancelled /
  Rescheduled), bucketed by **`createdate`** month. This is the team-maintained source and it
  reproduces the historical dashboard exactly (Mar = 166, Apr = 128).
  `SELECT DATE_TRUNC(createdate,'MONTH'), call_outcome, COUNT(*) FROM DEAL WHERE call_outcome IS NOT NULL AND createdate >= '<m-start>' AND createdate < '<m-end>' GROUP BY DATE_TRUNC(createdate,'MONTH'), call_outcome`
- Show rate = Showed &divide; (Showed + No Show). Report Calls Booked + Showed/No-Show/Canceled.
- **Do NOT** count "deals entered the Call Scheduled stage" (`hs_v2_date_entered_9550124` etc.) —
  that undercounts ~6&times; (it gave the bogus "8" for Nov, "48" for Oct). And do NOT use the raw
  MEETING object (counts every meeting incl. service/internal; ~2&times; too high).
- `call_outcome` is logged thoroughly on Sales-pipeline deals but **sparsely on Outreach**, so a
  per-pipeline split of booked calls is unreliable — keep headline counts monthly, not by pipeline.
- 2026 monthly series (Calls Booked): Jan 145, Feb 142, Mar 166, Apr 128, May 135, Jun 88,
  Jul 68, Aug 163, Sep 126, Oct 157, Nov 140. YTD 1,463 (direct query) · 82.7% show rate.

### Pipelines & key stage IDs
- Sales (default): Call Scheduled `9550124`, Contract Sent `decisionmakerboughtin`,
  Qualified `appointmentscheduled`, closed won `closedwon`, closed lost `closedlost`.
- Outreach (`91135766`): Call Scheduled `168535628`, Closed Won `168535631`.
- Cold Leads (`27377755`): Identified `62397017`, Call Scheduled `62397018`.
- Contact lead-source property: `outreach_lead_source` (label "RR Lead Source").
  Buckets: Inbound = Inbound Website + Phone Call - Inbound Website; Outreach = Trustpilot /
  Google Review / Glassdoor / Referral; Sub-Brand = RemoveNews.ai + Courtrecordremoval.com.
  "Unassigned" = untagged, exclude from lead mix.

## monday.com key boards
- **02 Invoices** `18421436500` (ChargeOver ledger): Amount `numeric_mm547fr4`, Paid-to-Date
  `numeric_mm7ejn7v`, Status `color_mm54y56c`, Paid Date `date_mm548kcs`, Invoice Date
  `date_mm546txw`, Billing Type `color_mm57y0vd`, HubSpot Deal ID `text_mm54yyeb`,
  Payment History `text_mm7e6p54`. Cash rule: Voided/Refunded = 0; else use Oct Paid Date +
  Paid status → Paid-to-Date (if filled) else Amount.
- **Reviews / removals** `9996609606`: Overall Status `color_mkwjdnxc`, Platform
  `color_mkwj79a7`, Final Decision `date_mkxw79tz`. Success% = Successful ÷ (Successful+Denied).
- Pulls are large; use `items_page(limit:500)` + `next_items_page(cursor)`; aggregate in a
  subagent and return compact numbers.

## Dashboard structure
- Overview scorecard (default landing) + a Month dropdown + quarter tabs + deep-dive tabs
  (Retention, Service Delivery, Recurring Revenue, Sales Funnel, Collections/AR, Pipeline).
- Components: `.kpi-row`/`.kpi-card`, `.card`/`.card-title`/`.dot`, `.split-bar`/
  `.split-segment`/`.split-legend`, inline SVG charts, `.ov-card` (clickable).
- **Before committing**, validate div balance:
  `python3 -c "s=open('index.html').read(); print(s.count('<div')-s.count('</div>'))"` → 0.
- Revenue headline uses **revenue-producing deals** (amount > 0), split by pipeline; $0 and
  test ("ZZ TEST") deals are excluded from the headline and noted separately.
- **Always label which revenue a figure is, using these two terms consistently:**
  **Deal Amount** = closed-won contract value (`amount_in_home_currency`, by close date) vs
  **Realized Amount** = cash actually received (`realized_value_via_monday`, which lags).
  Never show a bare "revenue" number without saying which. Most dashboard headlines are
  Deal Amount; Realized Amount always lags and must be labelled as such.

## Service Economics / CAC by service (tab id `tab-margins`, nav label "Service Economics")
- Deals carry a structured service field: **`service`** (granular, 30+ values e.g. "Google Review
  Removal", "Reddit De-indexing") and **`core_service`** (4 buckets: Review Removal / Content Removal
  & Link De-Indexing / Search Result Enhancement & Protection / Review Management). BOTH are
  MULTI-SELECT, so grouped counts can exceed the deduped deal total — use the true total for the
  "All" row, and treat per-service CAC as "cost to acquire a customer who bought this service" (overlap OK).
- **CAC by service** = each service's acquisition channel mix weighted by channel CAC
  (Inbound ~$0 · Outreach ~$233 · Paid ~$1,257). Channel = Paid (`CONTACT.hs_analytics_source =
  'PAID_SEARCH'`), Outreach (`pipeline = '91135766'`), Inbound (= total − outreach − paid). Same
  Jul–Nov rolling window as the Acquisition tab. Acquisition runs ~1% of deal value on every service.
- **Service Catalog & Pricing** board (monday `18441233854`, Leadership workspace) is the live source
  of truth for per-service pricing/cost: List `numeric_mm9cgc4m`, Sales Floor `numeric_mm9crx1m`,
  Avg Sold `numeric_mm9cmr0q`, Avg Cost per Removal `numeric_mm9cb1ch` (BLENDED delivery cost:
  partner removals at avg partner price, in-house at $0), Avg Success `numeric_mm9c3r8r`, Service
  Bucket `color_mm9c7d4r`, Stage `color_mm9cq1p7`, HubSpot Service map `dropdown_mm9cn22e`.
- The delivery tables on this tab are now sourced from the **live board** (avg sold − blended Avg
  Cost per Removal = profit/removal), not the old Feb sheet. Yelp is NOT a flat loss (~$86 blended
  cost, mostly in-house, +$864/removal). Re-pull per-service price/cost from board `18441233854`
  on each refresh; delivery cost = `numeric_mm9cb1ch` (blended), sold = `numeric_mm9cmr0q`.

## Paid Ads (Google Ads)
- There is a SEPARATE "Google Ads Tracker" artifact (owned by Tatijana, shared with org):
  `https://claude.ai/artifact/8WTwkKMjQESrxVGYmPqCfi`. It owns ALL ad detail — campaigns,
  clicks, impressions/CTR, CPC, conversions, and a "Trend" tab (monthly + week-1-vs-week-4
  click rate and its correlation with sales). That artifact has Google Ads access; THIS
  session does not (no Google Ads connector) — get ad-platform numbers from the user or that
  artifact, don't try to query Google Ads here.
- The KPI board carries ONLY a one-line **"Paid Ads (2026)"** Overview card (exec rollup)
  that links to the ads dashboard's **canonical URL (no `?sk=` share key — this page is
  public)**. Do NOT duplicate ad detail (weekly click rate, correlation, campaigns) on the
  KPI board — that stays on the ads dashboard. Split: exec rollup here, detail there.
- Attribution: ad-sourced = CONTACT `hs_analytics_source = 'PAID_SEARCH'`. The RR Lead Source
  option "Facebook Ad - Calendly" (`outreach_lead_source`) is EMPTY/unused — don't use it.
  Ad-sourced closed-won: `DEAL WHERE CONTACT.hs_analytics_source = 'PAID_SEARCH' AND
  hs_is_closed_won = true`, by `closedate`.
- 2026 card figures (from the Ads Tracker, pulled 23 Nov 2026): **$14,992 spent -> $133,047
  signed (contract value), 12 deals = 8.9x**. Lifetime 2021-2026: $87,183 spent -> $523,663
  signed (8.7x). "Signed" = contract value by close date (THIS YEAR = 2026 closedate); cash
  actually collected lags (~$23,767 on 2026 ad deals via `realized_value_via_monday`, filled
  on 7 of 12). Sync the Overview Ads card to the Tracker on each refresh (read the artifact).

## AM Capacity & Hiring (tab id `tab-capacity`, nav "AM Capacity & Hiring")
Answers "is there capacity to assign?" and "if/when do we hire an AM?" — built for the
leadership capacity/hiring question (Maria + Hector action item, 12/7 call).
- **Source board: monday `18431331574` "🧭 AM Service Eligibility"** (Review Removal Pipeline
  workspace, Maria owns, one row per AM, refreshed **nightly**). Key columns: Account Manager
  `multiple_person_mm7853yv`, 📈 Active clients `numeric_mm78kynw` (distinct clients w/ ≥1 open
  review — removal-side), 📈 Open reviews `numeric_mm78de3p`, ⚖️ Load score `numeric_mm78267y`
  (weighted review-equivalents, 1.0 = one std Google removal; THE load figure), ⏱️ Weekly hours
  `numeric_mm8rs21x` (blank = 40), 🙋 Capacity check-in `color_mm8y3g13` (Has room / Manageable /
  At capacity / Overloaded — self-reported), ⏸️ Paused `boolean_mm78nw0s`, 🎯 Services Trained
  `dropdown_mm78hd2q`.
- **Capacity model (hours-weighted — this is the point):** each AM's ceiling = weekly hours ×
  target load-per-hour. **Headroom = ceiling − load score; zeroed for AMs who self-report At
  capacity/Overloaded or are Paused.** Compare AMs on **load ÷ hour**, never raw client counts
  (Alison carries 82 clients but is near full on 30 hrs; Narcisa is maxed at 29 on 15 hrs).
  Team headroom = Σ usable headroom → runway before the next hire.
- **Ceiling is a WORKING ASSUMPTION (~17.5 load/hr)** inferred from the check-ins (Narcisa "At
  capacity" at 15.6, Alison still "Manageable" at 17.7). The real cutoff lives in the assignment
  automation (Agreement Builder / AM Load Counter) — confirm it and replace 17.5. ~8.4 load-equiv
  per active client (1,966 ÷ 234) converts headroom↔clients.
- **Signings forecast** = HubSpot removal-side closed-won (`core_service` = Review Removal Service
  OR Content Removal & Link De-Indexing Service), by `closedate` month. Fit the post-summer-trough
  recovery trend (Aug→Nov 2026: 40/50/54/62, ~+7/mo). This is the inflow that fills plates.
- **`am-load-history.csv`** (committed): the daily job appends one row per AM each morning
  (snapshot_date, am, weekly_hours, active_clients, open_reviews, load_score, capacity_status).
  Once a few weeks accrue, measure the **net** load-growth rate from this file instead of
  forecasting it — that turns the hire-by window into a hard date.
- **Coverage Check (card on the tab) — capacity depends on SERVICE.** AMs are trained on
  different platforms (board 18431331574 col `dropdown_mm78hd2q` "Services Trained"), so the flat
  room number overstates real room. Current training: **Rose** = Google/Glassdoor/Indeed/Yelp/
  Trustpilot only; **Theresa** adds legal-court + Healthgrades/RateMD/YouTube/Review Mgmt; **Dina**
  adds News Article/Quora; **Reddit, Facebook, Instagram, TikTok, X, Threads, Autocomplete,
  Mugshot, Image** are trained ONLY on **Alison** (near full) and **Narcisa** (at capacity). The
  constrained bucket = HubSpot closed-won where `service LIKE` any of %Reddit% %Facebook%
  %Instagram% %TikTok% %Twitter% %Threads% %Autocomplete% %Mugshot% %Image% &mdash; running
  **~6&ndash;7 deals/month and rising** (Jul 3, Aug 5, Sep 6, Oct 8, Nov 6), and they can ONLY go
  to the two full AMs. That &mdash; not overall capacity &mdash; is the real hire/cross-train
  trigger (recommended fix: cross-train Theresa or Rose on Reddit + social). The Coverage Check
  table (mainstream ~50/mo green &middot; news-legal ~6 green &middot; Reddit-social-autocomplete
  ~7 red &middot; suppression ~2 separate team) is refreshed **MONTHLY** (slow-moving); the daily
  job does NOT touch it.
- **Removal-side only.** The panel covers the 5 removal AMs. Suppression / search-enhancement is
  a SEPARATE team (Caelyn, Pedro, Lauren full-time; Kim, Maria partial) that is NOT yet
  instrumented for load. A mirror board **`18443829600` "🔭 Suppression Eligibility & Load"** was
  created (same columns: 👤 AM, ⏱️ Weekly hours, 📈 Active clients, ⚖️ Load score, 🙋 Capacity,
  ⏸️ Paused, 🎯 Services Trained, 🗓️ Load updated) with the 5 people pre-seeded, but it is EMPTY
  (no hours/load yet) — Maria/Kim must populate hours + set load weights before it is usable. Do
  NOT read it into the dashboard or compute suppression capacity until it's populated (it would
  produce garbage). The existing suppression boards (Suppression Projects 7989521358 is stale;
  Autocomplete Services Hub 18414427420 is empty) are not reliable load sources.

## Scheduled refreshes (live on the account, not in git)
Two scheduled tasks keep the board current; they are stored server-side (not repo files):
- **Monthly full rebuild** (`trig_01XQS5sLHyLYvMpARTQ2k9AY`, cron `37 18 1 * *`, fires into the
  KPI session): on the 1st, finalize/create the just-closed month's tab and refresh everything —
  Overview, MoM chart, Acquisition/CAC, Service Economics, YTD calls. The heavy monthly job.
- **Daily live-metrics refresh** (`trig_013yDBDNGW9gkw2kt8ve1x4y`, cron
  `CRON_TZ=Europe/Zagreb 41 6 * * *`, fires into the KPI session, runs right after the 6am
  realized-value sync): LIGHT refresh of ONLY the fast-moving tabs — **Collections/AR**,
  **Pipeline**, the **Overview snapshot date**, and **AM Capacity** (pull board `18431331574`,
  append today's per-AM load to `am-load-history.csv`, refresh the per-AM load table + team
  headroom + Overview AM Capacity card; the signings forecast is monthly, not daily). It must
  NOT rebuild the frozen month/quarter/rep tabs or the heavier Service Delivery / Recurring /
  Acquisition / Service Economics tabs — those belong to the monthly job.
- **`.claude/settings.json`** (committed) allow-lists the monday read tools
  (`get_board_info`, `get_board_items_page`, `get_column_type_info`) so the daily run's invoice
  pull doesn't stall on a permission prompt. Keep it; it travels with every clone.

## Git
- Container is ephemeral; re-clone with
  `git clone https://github.com/tatijana-bot/rr-kpi-dashbaord.git`.
- Commit + push each change. End commit messages with the attribution footer the session
  provides.
