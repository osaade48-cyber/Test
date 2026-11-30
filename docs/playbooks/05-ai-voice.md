# 05 – AI receptionist & AI lead caller (GHL Voice AI)

Built and tested on Avera Earthworx first. Both agents use the client's GHL number, the **Free site visit** calendar and the custom values. Always disclose it's an AI assistant if asked; never quote prices; never promise dates without the calendar.

## AI receptionist (inbound)
**Routing:** client's phone + app ring first (15 s) → if unanswered, the Voice AI agent answers (instead of voicemail). After-hours: same flow.

**Agent settings**
- Name: "<Business> receptionist", voice: natural Australian (or neutral) voice, speaking speed normal
- Greeting: "Thanks for calling <Business>, this is <Owner>'s assistant. He's on a job right now, how can I help?"
- Goals, in order: 1) understand the job, 2) collect details, 3) book a free site visit in the Free site visit calendar if the caller wants one, 4) otherwise take a message
- Collect: first name, mobile (confirm the number they're calling from), suburb, service needed, short job description, trade-specific question (e.g. access width), timeframe; ask them to text photos to this number
- Actions: create/update contact with those fields; book appointment (Free site visit); send the caller a text with the booking or "<Owner> will call you back"; notify the owner (text + email summary)
- Rules: never quote prices ("<Owner> gives an exact quote after a free site visit"); don't book outside calendar slots; if the caller is a supplier/personal/urgent, take a message and flag it; if asked "are you a robot?" say "I'm <Business>'s AI assistant, I can book you in or pass a message to <Owner>"; keep calls short (aim < 3 min)
- Knowledge base: services, service area, specialty, what a site visit involves, typical timeframes, what the business doesn't do

## AI lead caller (outbound)
**Trigger:** new lead from the website form or Facebook lead form → wait 1 minute → if within Mon–Sat 8am–7pm (client's time zone) call now, else wait until 8am next allowed day → Voice AI outbound call. If no answer: try once more after 2 hours (within hours), then stop (text follow-ups continue). Stop if the lead has replied, booked, or been moved past New lead.

**Agent settings**
- Opening: "Hi <first name>, it's <Business>'s assistant calling about the enquiry you just sent for <service> in <suburb>. Is now a good time for a quick minute?"
- If not a good time: offer the booking link by text and end politely
- Confirm details from the form, ask the missing ones, offer the next free site visit slots, book, confirm by text
- Voicemail: leave a short message + send a text with the booking link
- Same rules as the receptionist (no prices, disclose AI if asked, short calls)

## Compliance (Australia)
- Callers who enquired have asked to be contacted; still call only at reasonable hours (Mon–Sat 8am–7pm) and honour "don't call me" immediately (tag `no-call`, exclude from the workflow)
- Calls may be recorded: the greeting or form consent should mention it ("calls may be recorded for quality")
- Never use the lead caller on cold lists

## Test before going live
- Call the number from another phone and don't answer: AI picks up, books a test slot, summary text/email arrives, contact fields filled
- Submit a test form with your own mobile: AI calls within ~1 min, books, text confirmation
- Listen to both recordings; tighten the prompt; delete test bookings and contacts
