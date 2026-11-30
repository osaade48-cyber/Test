# 03 – Google Ads

Starter $499/mo (ad spend under $1,500/mo), Standard $799/mo; setup $499; ad spend paid to Google (min $30/day). Lessons from Avera: block machine-hire and DIY searches from day one, get reviews before scaling, judge by **jobs won**, not the conversion count.

## Before launch (don't spend until these are done)
- [ ] Website live with matching service pages, `/thanks` page, Google tag on every page
- [ ] CRM catching leads (Website Quote Form → Workflow 1) and missed-call text-back working
- [ ] One advertised phone number everywhere (website, profile, ads)
- [ ] Ideally 3–5 Google reviews (conversion rate is much lower with 0 reviews)

## Account
- [ ] Client's own Google Ads account, linked to the TradeBooked manager account; client's card for billing; AUD; Sydney/their time zone
- [ ] Conversions (Goals → Conversions):
  - **Quote form**: page view of `/thanks` (primary)
  - **Calls from website**: click on `tel:` links (primary). Script on the site: on `a[href^="tel:"]` click → `gtag('event','conversion',{send_to:'AW-…/…'})`
  - **Calls from ads**: call asset calls ≥ 60 sec (primary)
- [ ] Admin → Account settings → Call reporting ON (Google forwarding numbers), auto-apply OFF
- [ ] Auto-tagging ON

## Campaign build (Search only)
- [ ] One Search campaign, Search Network only (untick Display and Search partners)
- [ ] Locations: their suburbs/radius; **Location options → Presence** (people in or regularly in the area)
- [ ] Ad schedule: their working hours + evenings (people search at night); exclude nothing at first
- [ ] Bidding: Maximise clicks with a max CPC cap for the first 2–4 weeks → switch to Maximise conversions once 15+ conversions/month
- [ ] Budget: Starter ~$30–50/day
- [ ] Ad groups = services (e.g. Excavation, Drainage & Trenching, Site Prep & Footings, Backyard Levelling, Demolition)
- [ ] Keywords: phrase + exact, high intent, service + suburb/"near me" (e.g. "narrow access excavation", "trench digging hills district"). Avoid one-word broad terms
- [ ] Each ad group → its matching service page (Final URL), display path with service/area
- [ ] Responsive search ads: 10+ headlines (service, suburb, "Free site visit", "Quote within 24h", the specialty, phone), 4 descriptions; pin nothing
- [ ] Assets: sitelinks (4+ service pages), callouts, structured snippet (Services), call asset (advertised number), location (link the Business Profile), business name + logo

## Negative keywords (campaign level, from day one)
`hire, rent, rental, for sale, buy, used, second hand, price list, bunnings, kubota, rippa, jobs, job, career, salary, course, training, licence, how to, diy, free, cheap, youtube, pdf` + trade-specific (e.g. excavation: `trencher, top dressing, lawn care, mowing`). Exact-match block for vague one-word searches, e.g. `[excavator]`.

## Weekly (first month), then fortnightly
- [ ] Search terms report: block irrelevant terms, add good ones as keywords
- [ ] Check conversions by action (form vs calls); listen to a couple of recorded calls
- [ ] Budget pacing and CPC

## Monthly report to client
- [ ] Spend, clicks, leads (form + calls), cost per lead, and **jobs won + job value** (from GHL Won cards)
- [ ] What we changed and what's next (reviews, new keywords, budget)

## Benchmarks (Sydney trades)
Click-through 4–8%; click → lead 6–10% once set up; cost per lead $60–150. A first-month campaign with 0 reviews will sit lower; fix reviews and targeting before raising budget.
