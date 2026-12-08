# 04 – CRM, follow-ups & phone (GoHighLevel)

Full detail lives in the [GHL template build plan](../ghl/tradie-template-build-plan.md) (per-client checklist at the bottom). This is the short version in order.

**Never push or sync a snapshot to a live client account.** Snapshots are only for creating new accounts.

## Day 1
- [ ] Create the sub-account from the latest snapshot (`TradeBooked Tradie Setup v12` or newer), time zone Australia/Sydney (or theirs)
- [ ] **Phone number bundle**: Settings → Phone System → Regulatory Bundles → Address bundle first, then Regulatory bundle (Australia → Business or Individual → Mobile). Docs: proof of name + proof of address (≤ 3 months, exact match). Approval 1–3 business days

## Custom values (all start blank or as placeholders)
- [ ] Business Name, Owner First Name, Owner Mobile (where alerts go), Business Phone (the advertised number), Business Email
- [ ] Website URL, Review Link (`https://<domain>/review`), Booking Link (`https://<domain>/book`)
- [ ] Service Area, Trade, Business Hours, Booking Mode

## Account setup
- [ ] Business Profile: name, phone, email, time zone; user time zones match
- [ ] Add the client as a user (role User: Conversations, Contacts, Opportunities, Calendars)
- [ ] Free site visit calendar: activate, assign to the client's user, 60-min meetings, 60-min interval, weekdays 3:30–5:30pm (slots 3:30 and 4:30), Saturday 7am–1pm if wanted, min notice 3 h, max 6/day, 30 days ahead; connect their Google/Outlook calendar
- [ ] Booking form: one consent checkbox, privacy links → `https://<domain>/privacy`, phone placeholder 0400 000 000, country AU
- [ ] Website Quote Form: replace "Service 1/2/3" with their real services; add their trade-specific question (e.g. access width); privacy links; redirect on submit → `https://<domain>/thanks`; embed on their contact page
- [ ] Check workflow references point to this account's form and calendar (Workflow 1 trigger = Website Quote Form only; Workflow 3 = Free site visit)
- [ ] Email: dedicated sending domain `mail.<domain>` (DNS records in Cloudflare) so emails don't land in spam
- [ ] Reputation: Reviews AI on **Suggestive** (not Auto); connect their Google Business Profile

## Phone (once the bundle is approved)
- [ ] Buy an AU mobile number (SMS + Voice; untick MMS, Local, Toll free); attach the bundle
- [ ] Name it "<Business> Main"; Call forwarding → Team Member = the client with **Phone Number + Mobile App** ticked; External number blank; timeout 15 s; Whisper "<Business> lead"; Call Connect on
- [ ] Voice → voicemail timeout 15 s; Missed Call Text Back ON:
  `Hi, it's <Owner> from <Business>. Sorry I missed your call, I'm on a job. Reply here with what you need, or book a free site visit here: https://<domain>/book`
- [ ] **Advertise the GHL number** (website, Google profile, ads). Don't forward the client's personal mobile into GHL (personal callers would get business texts)
- [ ] Client saves the number in their phone as "<Business> Leads"

## Chatbot (if included)
- [ ] Conversation AI bot: Web Chat only, Auto-pilot; instructions = business info + goals (answer first, ask about the job one question at a time, explain why before asking for name/mobile, offer the site visit, confirm next steps); never quote prices
- [ ] Knowledge base: crawl the client's website (check training finished)
- [ ] Chat widget: brand colour, short greeting, name + phone required, consent notice with `/privacy` link, linked to the bot; embed on every page (see 01)
- [ ] Workflow "Website chat lead": Customer replied (Live chat) → card in New lead (source Website chat) → tag chat-lead → owner email + SMS → wait 1 h → if not booked, text the `/book` link

## Go live and test
- [ ] Publish workflows 1, 3, 4, 5, 6, 7, 8
- [ ] Test as a fake customer (use `yourname+test1@gmail.com`): form → card "Name – Service – Suburb", owner email + text alert, instant reply; reply → card moves to Contacted; call the number and don't answer → voicemail + text-back; book via `/book` → confirmation; move a test card to Job completed → review request. Delete test contacts
- [ ] Import any old leads (CSV) with a tag (e.g. `old-website-lead`), never the `new-lead` tag

## Handover (see build plan, "Client app setup")
- [ ] Send the "TB – App setup" snippet from the TradeBooked sub-account; 5-minute run-through: Conversations, dragging cards (Contacted → Quote sent → Won → Job completed), Calendar, contact photos
- [ ] Explain: their job is to call back, book, and drag cards; everything else is automatic
